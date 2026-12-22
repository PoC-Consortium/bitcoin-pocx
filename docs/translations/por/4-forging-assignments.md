[← Anterior: Consenso e Mineração](3-consensus-and-mining.md) | [📘 Índice](index.md) | [Próximo: Sincronização de Tempo →](5-timing-security.md)

---

# Capítulo 4: Sistema de Atribuição de Forja do PoCX

## Resumo Executivo

Este documento descreve o sistema de atribuição de forja do PoCX **implementado** usando uma arquitetura exclusivamente baseada em OP_RETURN. O sistema permite que proprietários de plots deleguem direitos de forja para endereços separados através de transações on-chain, com total segurança contra reorganizações e operações atômicas de banco de dados.

**Status:** ✅ Totalmente Implementado e Operacional

## Filosofia de Design Principal

**Princípio Fundamental:** Atribuições são permissões, não ativos

- Sem UTXOs especiais para rastrear ou gastar
- Estado de atribuição armazenado separadamente do conjunto UTXO
- Propriedade provada pela assinatura da transação, não por gasto de UTXO
- Rastreamento completo de histórico para trilha de auditoria
- Atualizações atômicas de banco de dados através de escritas em lote no LevelDB

## Estrutura de Transação

### Formato de Transação de Atribuição

```
Inputs:
  Pelo menos um input deve gastar uma saída P2WPKH do endereço do plot,
  assinado com SIGHASH_ALL simples (prova propriedade + paga taxas).
  A carteira coloca esse input em primeiro lugar; inputs adicionais podem cobrir taxas.

Outputs:
  [0]: OP_RETURN (marcador POCX + endereço do plot + endereço de forja)
       Formato: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Tamanho: 46 bytes total (1 byte OP_RETURN + 1 byte comprimento + 44 bytes dados)
       Valor: 0 BTC (não gastável, não adicionado ao conjunto UTXO)

  [1]: Troco de volta para usuário (opcional, P2WPKH padrão)
```

**Implementação:** `src/pocx/assignments/opcodes.cpp`

### Formato de Transação de Revogação

```
Inputs:
  Pelo menos um input deve gastar uma saída P2WPKH do endereço do plot,
  assinado com SIGHASH_ALL simples (prova propriedade + paga taxas).
  A carteira coloca esse input em primeiro lugar; inputs adicionais podem cobrir taxas.

Outputs:
  [0]: OP_RETURN (marcador XCOP + endereço do plot)
       Formato: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Tamanho: 26 bytes total (1 byte OP_RETURN + 1 byte comprimento + 24 bytes dados)
       Valor: 0 BTC (não gastável, não adicionado ao conjunto UTXO)

  [1]: Troco de volta para usuário (opcional, P2WPKH padrão)
```

**Implementação:** `src/pocx/assignments/opcodes.cpp`

### Marcadores

- **Marcador de Atribuição:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Marcador de Revogação:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementação:** `src/pocx/assignments/opcodes.cpp`

### Características Principais de Transação

- Transações padrão do Bitcoin (sem mudanças de protocolo)
- Saídas OP_RETURN são comprovadamente não gastáveis (nunca adicionadas ao conjunto UTXO)
- Propriedade do plot provada por uma assinatura SIGHASH_ALL em qualquer input que gaste do endereço do plot
- Baixo custo (~200 bytes, tipicamente <0,0001 BTC de taxa)
- Carteira seleciona automaticamente o maior UTXO do endereço do plot para provar propriedade

## Arquitetura de Banco de Dados

### Estrutura de Armazenamento

Todos os dados de atribuição são armazenados no mesmo banco de dados LevelDB que o conjunto UTXO (`chainstate/`), mas com prefixos de chave separados:

```
chainstate/ LevelDB:
├─ Conjunto UTXO (padrão Bitcoin Core)
│  └─ prefixo 'C': COutPoint → Coin
│
└─ Estado de Atribuição (adições PoCX)
   └─ prefixo 'A': (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Histórico completo: todas as atribuições por plot ao longo do tempo
```

**Implementação:** `src/txdb.cpp`

### Estrutura ForgingAssignment

```cpp
struct ForgingAssignment {
    // Identidade
    std::array<uint8_t, 20> plotAddress;      // Proprietário do plot (hash P2WPKH de 20 bytes)
    std::array<uint8_t, 20> forgingAddress;   // Detentor dos direitos de forja (hash P2WPKH de 20 bytes)

    // Ciclo de vida da atribuição
    uint256 assignment_txid;                   // Transação que criou a atribuição
    int assignment_height;                     // Altura do bloco quando criada
    int assignment_effective_height;           // Quando se torna ativa (altura + atraso)

    // Ciclo de vida da revogação
    bool revoked;                              // Foi revogada?
    uint256 revocation_txid;                   // Transação que revogou
    int revocation_height;                     // Altura do bloco da revogação
    int revocation_effective_height;           // Quando revogação é efetiva (altura + atraso)

    // Métodos de consulta de estado
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementação:** `src/coins.h`

### Estados de Atribuição

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Nenhuma atribuição existe
    ASSIGNING = 1,   // Atribuição criada, aguardando atraso de ativação
    ASSIGNED = 2,    // Atribuição ativa, forja permitida
    REVOKING = 3,    // Revogada, mas ainda ativa durante período de atraso
    REVOKED = 4      // Totalmente revogada, não mais ativa
};
```

**Implementação:** `src/coins.h`

### Chaves de Banco de Dados

```cpp
// Chave de histórico: armazena registro completo de atribuição
// Formato da chave: (prefixo, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Endereço do plot (20 bytes)
    int assignment_height;                // Altura para otimização de ordenação
    uint256 assignment_txid;              // ID da transação
};
```

**Implementação:** `src/txdb.cpp`

### Rastreamento de Histórico

- Cada atribuição armazenada permanentemente (nunca deletada, exceto em reorg)
- Múltiplas atribuições por plot rastreadas ao longo do tempo
- Permite trilha de auditoria completa e consultas de estado histórico
- Atribuições revogadas permanecem no banco de dados com `revoked=true`

## Processamento de Bloco

### Integração com ConnectBlock

OP_RETURNs de atribuição e revogação são processados durante a conexão de bloco em `validation.cpp`:

```cpp
// Localização: Após validação de script, antes de UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Parsear dados do OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Verificar propriedade (tx deve ser assinada pelo proprietário do plot)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Verificar estado do plot (deve ser UNASSIGNED ou REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // No máximo uma atribuição por plot por bloco
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Criar nova atribuição
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Armazenar dados de undo
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Parsear dados do OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Verificar propriedade
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Obter atribuição atual - deve estar no estado ASSIGNED para revogar
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // No máximo uma revogação por plot por bloco, e nenhuma para um
            // plot atribuído no mesmo bloco
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Armazenar estado antigo para undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Marcar como revogada
            ForgingAssignment revoked = *existing;
            revoked.revoked = true;
            revoked.revocation_txid = tx.GetHash();
            revoked.revocation_height = height;
            revoked.revocation_effective_height = height + consensus.nForgingRevocationDelay;

            view.UpdateForgingAssignment(revoked);
        }
    }
}
#endif

// UpdateCoins prossegue normalmente (pula automaticamente saídas OP_RETURN)
```

**Implementação:** `src/validation.cpp:ConnectBlock()`

### Verificação de Propriedade

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Verificar que pelo menos um input é assinado pelo proprietário do plot com SIGHASH_ALL simples
    for (const auto& input : tx.vin) {
        auto coin = view.GetCoin(input.prevout);
        if (!coin.has_value()) continue;

        // Check if P2WPKH witness program matches plot address
        int wit_version;
        std::vector<unsigned char> wit_program;
        if (!coin->out.scriptPubKey.IsWitnessProgram(wit_version, wit_program)) continue;
        if (wit_version != 0 || wit_program.size() != 20) continue;

        if (std::equal(wit_program.begin(), wit_program.end(),
                      plotAddress.begin())) {
            // A witness P2WPKH é <signature> <pubkey>; o último byte da
            // assinatura é o tipo de hash. A validação de script verifica a assinatura em si.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Apenas `SIGHASH_ALL` simples autoriza o marcador: `NONE` e `SINGLE` não se comprometem com a saída OP_RETURN, e `ALL|ANYONECANPAY` é excluído como uma regra deliberadamente mais restritiva.

**Implementação:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Atrasos de Ativação

Atribuições e revogações têm atrasos de ativação configuráveis para prevenir ataques de reorg:

```cpp
// Parâmetros de consenso (configuráveis por rede)
// Valores de mainnet/testnet (tempo de bloco de 2 minutos); regtest usa 4 e 8
consensus.nForgingAssignmentDelay = 30;    // Atraso de ativação de atribuição (~1 hora)
consensus.nForgingRevocationDelay = 720;   // Atraso de ativação de revogação (~1 dia)
```

**Transições de Estado:**
- Atribuição: `UNASSIGNED → ASSIGNING (atraso) → ASSIGNED`
- Revogação: `ASSIGNED → REVOKING (atraso) → REVOKED`

**Implementação:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Validação de Mempool

Transações de atribuição e revogação são validadas na aceitação do mempool para rejeitar transações inválidas antes da propagação na rede.

### Verificações a Nível de Transação (CheckTransaction)

Realizadas em `src/consensus/tx_check.cpp` sem acesso ao estado da cadeia:

1. **Máximo Um OP_RETURN POCX:** Transação não pode conter múltiplos marcadores POCX/XCOP

**Implementação:** `src/consensus/tx_check.cpp`

### Verificações de Aceitação no Mempool (PreChecks)

Realizadas em `src/validation.cpp` com acesso completo ao estado da cadeia e mempool:

#### Validação de Atribuição

1. **Propriedade do Plot:** Transação deve ser assinada pelo proprietário do plot (SIGHASH_ALL simples)
2. **Estado do Plot:** Plot deve estar UNASSIGNED (0) ou REVOKED (4)
3. **Conflitos de Mempool:** Nenhuma outra atribuição para este plot no mempool (`assignment-conflict`), a menos que esta transação a substitua via RBF

#### Validação de Revogação

1. **Propriedade do Plot:** Transação deve ser assinada pelo proprietário do plot (SIGHASH_ALL simples)
2. **Atribuição Ativa:** Plot deve estar apenas em estado ASSIGNED (2)
3. **Conflitos de Mempool:** Nenhuma outra revogação para este plot no mempool (`revocation-conflict`), a menos que esta transação a substitua via RBF

Transações de atribuição e revogação construídas pela carteira sinalizam RBF, de modo que uma transação presa pode ter sua taxa aumentada. Pacotes são verificados da mesma forma: duas transações em um mesmo pacote não podem ter como alvo o mesmo plot (`package-assignment-conflict`).

**Implementação:** `src/validation.cpp:PreChecks()`

### Remoção do Mempool

Depois que um bloco é conectado ou uma reorg é concluída, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` remove do mempool as transações de atribuição e revogação cujo estado do plot não as permite mais na próxima altura (por exemplo, uma segunda atribuição para um plot que acabou de ser atribuído no bloco).

**Implementação:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Fluxo de Validação

```
Broadcast de Transação
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Máximo um OP_RETURN POCX
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Verificar propriedade do plot
  ✓ Verificar estado de atribuição
  ✓ Verificar conflitos de mempool
       ↓
   Válida → Aceitar no Mempool
   Inválida → Rejeitar (não propagar)
       ↓
Mineração de Bloco
       ↓
ConnectBlock() [validation.cpp]
  ✓ Revalidar todas as verificações (defesa em profundidade)
  ✓ Aplicar mudanças de estado
  ✓ Registrar info de undo
```

### Defesa em Profundidade

Todas as verificações de validação do mempool são reexecutadas durante `ConnectBlock()` para proteger contra:
- Ataques de bypass de mempool
- Blocos inválidos de mineradores maliciosos
- Casos especiais durante cenários de reorg

A validação de bloco permanece autoritativa para consenso.

## Atualizações Atômicas de Banco de Dados

### Arquitetura em Três Camadas

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Cache de Memória)    │  ← Mudanças de atribuição rastreadas em memória
│   - Coins: cacheCoins                   │
│   - Atribuições: pendingAssignments     │
│   - Rastreamento dirty: dirtyPlots      │
│   - Deleções: deletedAssignments        │
│   - Rastreamento de memória: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Camada de Banco)        │  ← Escrita atômica única
│   - BatchWrite(): UTXOs + Atribuições   │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Armazenamento em Disco)      │  ← Garantias ACID
│   - Transação atômica                   │
└─────────────────────────────────────────┘
```

### Processo de Flush

Quando `view.Flush()` é chamado durante conexão de bloco:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Coletar os registros de atribuição de todos os plots dirty
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Uma única chamada entrega coins, escritas de atribuição e tombstones à view base
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite lança exceção em caso de falha, então chegar aqui significa que a escrita foi confirmada
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementação:** `src/coins.cpp:Flush()`

### Escrita em Lote no Banco de Dados

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Marcar estado de transição
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Escrever todas as mudanças de coins (flushes grandes são divididos em vários lotes)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Adicionar mudanças de atribuição ao lote final
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Marcar estado consistente
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (lança exceção em caso de falha)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // conjunto de chaves de registro (plot, height, txid)
{
    // Escrever registros de histórico, pulando os que estão prestes a ser apagados
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Apagar registros marcados com tombstone; cada tombstone identifica seu registro físico
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementação:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Garantias de Atomicidade

- Escritas e remoções de atribuições entram no lote final de coins e são confirmadas atomicamente junto com o marcador `DB_BEST_BLOCK`
- Coins e atribuições nunca são escritos em operações separadas
- Se um flush for interrompido, a recuperação de crash via `DB_HEAD_BLOCKS` do Bitcoin Core reprocessa os blocos afetados, reconstruindo tanto coins quanto atribuições a partir dos dados de bloco (`ApplyAssignmentEffectsForReplay` em `src/pocx/assignments/replay.cpp`)

## Tratamento de Reorganização

### Estrutura de Dados de Undo

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Atribuição foi adicionada (deletar no undo)
        MODIFIED = 1,   // Atribuição foi modificada (restaurar no undo)
        REVOKED = 2     // Atribuição foi revogada (des-revogar no undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Estado completo antes da mudança
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // Dados de undo UTXO
    std::vector<ForgingUndo> vforgingundo;  // Dados de undo de atribuição
};
```

**Implementação:** `src/undo.h`

### Processo DisconnectBlock

Quando um bloco é desconectado durante uma reorg:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... desconexão padrão de UTXO ...

    // Ler dados de undo do disco
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Desfazer mudanças de atribuição (processar em ordem reversa)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Atribuição foi adicionada - remover
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Atribuição foi revogada - restaurar estado não revogado
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Atribuição foi modificada - restaurar estado anterior
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementação:** `src/validation.cpp:DisconnectBlock()`

### Gerenciamento de Cache Durante Reorg

```cpp
class CCoinsViewCache {
private:
    // Caches de atribuição
    mutable PendingAssignmentsMap pendingAssignments;      // plot → registros de atribuição pendentes
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Rastrear plots modificados
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstones: registros (plot, height, txid) a apagar no flush
    mutable size_t cachedAssignmentsUsage{0};              // Rastreamento de memória

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Cancelar um tombstone para o mesmo registro físico (tx minerada novamente na mesma altura)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Remover o registro de pendingAssignments, se presente
        // 2. Marcar com tombstone, pela chave física, cada registro já gravado com este txid
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Registrar um aviso no log se a atribuição não foi encontrada em nenhum dos dois lugares
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Substituir no lugar um registro pendente existente para este txid (mantém um
        // registro por plot e txid); acrescentar apenas se não houver nenhum
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementação:** `src/coins.cpp`

## Interface RPC

### Comandos de Nó (Sem Carteira Necessária)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Retorna o status de atribuição confirmado para um endereço de plot, no tip atual ou na `height` opcional:
```json
{
  "plot_address": "pocx1qplot...",
  "height": 130,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 100,
  "activation_height": 130,
  "revoked": false
}
```

- Uma atribuição revogada informa adicionalmente `revocation_txid`, `revocation_height` e `revocation_effective_height`
- Um plot sem atribuição retorna `has_assignment: false`, `state: "UNASSIGNED"` e um `forging_address` vazio
- Quando `height` é omitido e o mempool contém uma atribuição ou revogação não confirmada para o plot, um objeto `pending` é adicionado: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` apenas para atribuições). Todos os demais campos continuam refletindo a visão confirmada.

**Implementação:** `src/pocx/rpc/assignments.cpp`

### Comandos de Carteira (Carteira Necessária)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Cria uma transação de atribuição:
- Seleciona automaticamente o maior UTXO do endereço do plot para provar propriedade
- Constrói transação com OP_RETURN + saída de troco (o troco é omitido se for dust)
- Assina com chave do proprietário do plot
- Transmite para a rede

Retorna `txid`, `hex`, `plot_address` e `forging_address`. O `fee_rate` opcional é em BTCX/kvB.

**Implementação:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Cria uma transação de revogação:
- Seleciona automaticamente o maior UTXO do endereço do plot para provar propriedade
- Constrói transação com OP_RETURN + saída de troco (o troco é omitido se for dust)
- Assina com chave do proprietário do plot
- Transmite para a rede

Retorna `txid`, `hex` e `plot_address`.

**Implementação:** `src/pocx/rpc/assignments_wallet.cpp`

#### Transações Rejeitadas

Se o mempool local não aceitar a transação (por exemplo `plot-not-available-for-assignment`, `cannot-revoke-inactive` ou um conflito de mempool), ambos os comandos falham com `RPC_TRANSACTION_REJECTED` e a carteira abandona a transação, de modo que seus inputs voltam a ser gastáveis e ela não é reenviada posteriormente. Com `-walletbroadcast=0`, a transação é apenas registrada na carteira e nenhuma verificação é feita.

### Criação de Transação de Carteira

O processo de criação de transação de carteira:

```cpp
1. Parsear e validar endereços (devem ser P2WPKH bech32)
2. Construir a saída OP_RETURN
3. Determinar a taxa (fee rate); apenas coins confirmados são usados
4. Começar com o maior UTXO do endereço do plot (prova propriedade)
5. Adicionar mais inputs do plot, depois outros inputs da carteira, até que a taxa esteja coberta
6. Adicionar uma saída de troco, ou ficar sem troco se o troco for dust
7. Assinar uma única vez com SIGHASH_ALL
8. O RPC faz o commit e transmite a transação
```

**Insight chave:** A carteira deve gastar do endereço do plot para provar propriedade, então ela automaticamente força a seleção de coins daquele endereço.

**Implementação:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Estrutura de Arquivos

### Arquivos de Implementação Core

```
src/
├── coins.h                        # struct ForgingAssignment, métodos CCoinsViewCache [710 linhas]
├── coins.cpp                      # Gerenciamento de cache, escritas em lote [603 linhas]
│
├── txdb.h                         # Métodos de atribuição CCoinsViewDB [90 linhas]
├── txdb.cpp                       # Leitura/escrita de banco de dados [349 linhas]
│
├── undo.h                         # Estrutura ForgingUndo para reorgs
│
├── validation.cpp                 # Integração ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Formato OP_RETURN, parsing, verificação
    │   ├── opcodes.cpp            # [259 linhas] Definições de marcadores, ops OP_RETURN, verificação de propriedade
    │   ├── assignment_state.h     # Helpers GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Funções de consulta de estado de atribuição
    │   ├── replay.h               # Reorg/replay de efeitos de atribuição
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (caminho de reorg)
    │   ├── transactions.h         # API de criação de transação de carteira
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Comandos RPC de nó (sem carteira)
    │   ├── assignments.cpp        # RPCs get_assignment, list_assignments
    │   ├── assignments_wallet.h   # Comandos RPC de carteira
    │   └── assignments_wallet.cpp # RPCs create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genesis base target, cronograma de compressão
```

> **Nota:** As constantes de atraso de atribuição `nForgingAssignmentDelay` / `nForgingRevocationDelay` ficam em `Consensus::Params` do Bitcoin Core (`src/consensus/params.h`) e são definidas por rede em `src/kernel/chainparams.cpp` — não em `pocx/consensus/params.h`.

## Características de Desempenho

### Operações de Banco de Dados

- **Obter atribuição atual:** O(n) - escanear todas as atribuições para endereço do plot para encontrar mais recente
- **Obter histórico de atribuição:** O(n) - iterar todas as atribuições para plot
- **Criar atribuição:** O(1) - inserção única
- **Revogar atribuição:** O(1) - atualização única
- **Reorg (por atribuição):** O(1) - aplicação direta de dados de undo

Onde n = número de atribuições para um plot (tipicamente pequeno, < 10)

### Uso de Memória

- **Por atribuição:** ~160 bytes (struct ForgingAssignment)
- **Overhead de cache:** Overhead de hash map para rastreamento dirty
- **Bloco típico:** <10 atribuições = <2 KB de memória

### Uso de Disco

- **Por atribuição:** ~200 bytes em disco (com overhead do LevelDB)
- **10000 atribuições:** ~2 MB espaço em disco
- **Negligível comparado ao conjunto UTXO:** <0,001% do chainstate típico

## Limitações Atuais e Trabalho Futuro

### Poda de Histórico de Atribuição

**Atual:** Todas as atribuições armazenadas indefinidamente

**Impacto:** ~200 bytes por atribuição para sempre

**Futuro:** Poda opcional de atribuições totalmente revogadas mais antigas que N blocos

**Nota:** Improvável que seja necessário - mesmo 1 milhão de atribuições = 200 MB

## Status de Testes

### Testes Implementados

✅ Parsing e validação de OP_RETURN
✅ Verificação de propriedade
✅ Criação de atribuição em ConnectBlock
✅ Revogação em ConnectBlock
✅ Tratamento de reorg em DisconnectBlock
✅ Operações de leitura/escrita de banco de dados
✅ Transições de estado (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ Comandos RPC (get_assignment, create_assignment, revoke_assignment)
✅ Criação de transação de carteira

### Áreas de Cobertura de Testes

- Testes unitários: `src/pocx/test/pocx_*_tests.cpp`
- Testes de integração: `test/pocx/functional/feature_pocx_*.py`

## Regras de Consenso

### Regras de Criação de Atribuição

1. **Propriedade:** Transação deve ser assinada pelo proprietário do plot (input P2WPKH do endereço do plot, SIGHASH_ALL simples)
2. **Estado:** Plot deve estar em estado UNASSIGNED ou REVOKED
3. **Formato:** OP_RETURN válido com marcador POCX + 2x endereços de 20 bytes
4. **Unicidade:** Uma atribuição ativa por plot por vez, e no máximo uma atribuição por plot por bloco

### Regras de Revogação

1. **Propriedade:** Transação deve ser assinada pelo proprietário do plot (input P2WPKH do endereço do plot, SIGHASH_ALL simples)
2. **Estado:** Plot deve estar em estado ASSIGNED (não ASSIGNING, REVOKING ou REVOKED)
3. **Formato:** OP_RETURN válido com marcador XCOP + endereço de 20 bytes
4. **Unicidade:** No máximo uma revogação por plot por bloco, e nenhuma para um plot atribuído no mesmo bloco

### Regras de Ativação

- **Ativação de atribuição:** `assignment_height + nForgingAssignmentDelay`
- **Ativação de revogação:** `revocation_height + nForgingRevocationDelay`
- **Atrasos:** Configuráveis por rede (mainnet/testnet: 30 blocos ≈ 1 hora para atribuições, 720 blocos ≈ 1 dia para revogações; regtest: 4 e 8)

### Validação de Bloco

- Atribuição/revogação inválida → bloco rejeitado (falha de consenso)
- Saídas OP_RETURN automaticamente excluídas do conjunto UTXO (comportamento padrão do Bitcoin)
- Processamento de atribuição ocorre antes de atualizações UTXO em ConnectBlock

## Conclusão

O sistema de atribuição de forja do PoCX como implementado fornece:

✅ **Simplicidade:** Transações padrão do Bitcoin, sem UTXOs especiais
✅ **Custo-Efetivo:** Sem requisito de dust, apenas taxas de transação
✅ **Segurança de Reorg:** Dados de undo abrangentes restauram estado correto
✅ **Atualizações Atômicas:** Consistência de banco de dados através de lotes LevelDB
✅ **Histórico Completo:** Trilha de auditoria completa de todas as atribuições ao longo do tempo
✅ **Arquitetura Limpa:** Modificações mínimas ao Bitcoin Core, código PoCX isolado
✅ **Pronto para Produção:** Totalmente implementado, testado e operacional

### Qualidade de Implementação

- **Organização de código:** Excelente - separação clara entre Bitcoin Core e PoCX
- **Tratamento de erros:** Validação de consenso abrangente
- **Documentação:** Comentários de código e estrutura bem documentados
- **Testes:** Funcionalidade core testada, integração verificada

### Decisões de Design Principais Validadas

1. ✅ Abordagem exclusivamente OP_RETURN (vs baseada em UTXO)
2. ✅ Armazenamento separado em banco de dados (vs Coin extraData)
3. ✅ Rastreamento de histórico completo (vs apenas atual)
4. ✅ Propriedade por assinatura (vs gasto de UTXO)
5. ✅ Atrasos de ativação (previne ataques de reorg)

O sistema alcança com sucesso todos os objetivos arquiteturais com uma implementação limpa e manutenível.

---

[← Anterior: Consenso e Mineração](3-consensus-and-mining.md) | [📘 Índice](index.md) | [Próximo: Sincronização de Tempo →](5-timing-security.md)
