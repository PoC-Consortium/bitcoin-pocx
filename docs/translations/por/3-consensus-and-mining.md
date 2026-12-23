[← Anterior: Formato de Plot](2-plot-format.md) | [📘 Índice](index.md) | [Próximo: Atribuições de Forja →](4-forging-assignments.md)

---

# Capítulo 3: Processo de Consenso e Mineração do Bitcoin-PoCX

Especificação técnica completa do mecanismo de consenso PoCX (Proof of Capacity neXt generation) e processo de mineração integrado ao Bitcoin Core.

---

## Índice

1. [Visão Geral](#visão-geral)
2. [Arquitetura de Consenso](#arquitetura-de-consenso)
3. [Processo de Mineração](#processo-de-mineração)
4. [Validação de Bloco](#validação-de-bloco)
5. [Sistema de Atribuição](#sistema-de-atribuição)
6. [Propagação na Rede](#propagação-na-rede)
7. [Detalhes Técnicos](#detalhes-técnicos)
8. [Apêndice: Especificações de Algoritmos](#apêndice-especificações-de-algoritmos)

---

## Visão Geral

O Bitcoin-PoCX implementa um mecanismo de consenso puro de Proof of Capacity como substituição completa do Proof of Work do Bitcoin. Esta é uma nova blockchain sem requisitos de compatibilidade retroativa.

**Propriedades Principais:**
- **Eficiente em Energia:** A mineração usa arquivos de plot pré-gerados em vez de hashing computacional
- **Deadlines com Time Bending:** Transformação de distribuição (exponencial→Weibull, parâmetro de forma k=3) reduz a variância do tempo de bloco mantendo a média de 120 segundos
- **Suporte a Atribuição:** Proprietários de plots podem delegar direitos de forja para outros endereços
- **Integração Nativa em C++:** Algoritmos criptográficos implementados em C++ para validação de consenso

**Fluxo de Mineração:**
```
Minerador Externo → get_mining_info → Calcular Nonce → submit_nonce →
Fila de Forja → Espera de Deadline → Forja de Bloco → Propagação na Rede →
Validação de Bloco → Extensão da Cadeia
```

---

## Arquitetura de Consenso

### Estrutura de Bloco

Blocos PoCX estendem a estrutura de bloco do Bitcoin com campos de consenso adicionais:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed do plot (32 bytes)
    std::array<uint8_t, 20> account_id;       // Endereço do plot (20-byte hash160)
    uint32_t compression;                     // Nível de escala; deve estar em [mín, alvo] para a altura do bloco (1-2 hoje, 7 no máximo)
    uint64_t nonce;                           // Nonce de mineração (64-bit)
    uint64_t quality;                         // Qualidade declarada (saída do hash PoC)
};

class CBlockHeader {
    // Campos padrão do Bitcoin
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Campos de consenso PoCX (substituem nBits e nNonce)
    int nHeight;                              // Altura do bloco (validação sem contexto)
    uint256 generationSignature;              // Assinatura de geração (entropia de mineração)
    uint64_t nBaseTarget;                     // Parâmetro de dificuldade (dificuldade inversa)
    PoCXProof pocxProof;                      // Prova de mineração

    // Campos de assinatura de bloco
    std::array<uint8_t, 33> vchPubKey;        // Chave pública comprimida (33 bytes)
    std::array<uint8_t, 65> vchSignature;     // Assinatura compacta (65 bytes)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transações
};
```

**Nota:** A assinatura (`vchSignature`) é excluída do cálculo do hash do bloco para prevenir maleabilidade.

**Implementação:** `src/primitives/block.h`

### Assinatura de Geração

A assinatura de geração cria entropia de mineração e previne ataques de pré-computação.

**Cálculo:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Bloco Gênesis:** Usa uma assinatura de geração inicial hardcoded

**Implementação:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (chamado a partir de `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base Target (Dificuldade)

O base target é o inverso da dificuldade — valores mais altos significam mineração mais fácil.

**Algoritmo de Ajuste:**
- Tempo de bloco alvo: 120 segundos (todas as redes)
- Intervalo de ajuste: A cada bloco
- Usa média móvel de base targets recentes
- Limitado para prevenir oscilações extremas de dificuldade

**Implementação:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (calculado em `src/node/blockstorage.cpp` quando uma entrada do índice de blocos é criada e armazenado em cache como `CBlockIndex::nNextBaseTarget`); tamanho da janela em `src/consensus/params.h`

### Níveis de Escala

O PoCX suporta proof-of-work escalável em arquivos de plot através de níveis de escala (Xn).

No código, nos campos RPC e nos nomes de erro, o nível de escala é chamado de *compressão* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Os dois termos significam a mesma coisa.

**Limites Dinâmicos:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Nível mínimo aceito
    uint32_t nPoCXTargetCompression;  // Nível recomendado
};
```

**Cronograma de Aumento de Escala:**
- Nos halvings 1, 3, 7, 15 e 31 (aproximadamente anos 4, 12, 28, 60 e 124), o nível mínimo e o nível alvo sobem 1 cada
- Mantém margem de segurança entre custos de criação e consulta de plots
- Nível máximo de escala: 7 (alvo = mínimo + 1, com o mínimo limitado a 6)

**Implementação:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Processo de Mineração

### 1. Recuperação de Informações de Mineração

**Comando RPC:** `get_mining_info`

**Processo:**
1. Chama `GetNewBlockContext(chainman)` para buscar estado atual da blockchain
2. Calcula limites dinâmicos de compressão para altura atual
3. Retorna parâmetros de mineração

**Resposta:**
```json
{
  "generation_signature": "abc123...",
  "base_target": 18325193796,
  "height": 12345,
  "block_hash": "def456...",
  "target_quality": 18446744073709551615,
  "minimum_compression_level": 1,
  "target_compression_level": 2
}
```

Apenas os campos específicos do PoCX são mostrados. A resposta também contém os campos padrão de `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` e, opcionalmente, `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementação:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Notas:**
- `cs_main` é mantido durante toda a chamada
- `target_quality` é sempre o valor máximo de uint64 (não utilizado)
- `block_hash` é o hash do tip; deve ser repetido em `submit_nonce` e é o indicador de obsolescência

### 2. Mineração Externa

**Responsabilidades do minerador externo:**
1. Ler arquivos de plot do disco
2. Calcular scoop baseado na assinatura de geração e altura
3. Encontrar nonce com melhor deadline
4. Submeter ao nó via `submit_nonce`

**Formato de Arquivo de Plot:**
- Baseado no formato POC2 (Burstcoin)
- Aprimorado com correções de segurança e melhorias de escalabilidade

**Implementação do Minerador:** Externa (ex: baseada no Scavenger)

### 3. Submissão e Validação de Nonce

**Comando RPC:** `submit_nonce`

**Parâmetros:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (opcional)
```

- `raw_quality` é apenas informativo: o nó recalcula a qualidade e não usa o valor submetido
- `coinbase_outputs` é uma divisão opcional de pagamento do pool, um array de `{address, amount_sat}`

**Resultado:** `{ "raw_quality": ..., "poc_time": ... }` (qualidade calculada e tempo de forja com Time Bending em segundos)

**Fluxo de Validação (Ordem Otimizada):**

#### Passo 1: Validação Rápida de Formato
```cpp
// ID da conta: 40 caracteres hex = 20 bytes
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 caracteres hex = 32 bytes
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Passo 2: Aquisição de Contexto
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Retorna: height, generation_signature, base_target, block_hash
```

**Locking:** `cs_main` adquirido brevemente durante a aquisição de contexto e a verificação de carteira

#### Passo 3: Validação de Contexto
```cpp
// Verificação de altura
if (height != context.height) reject;

// Verificação de hash do bloco
if (block_hash != context.block_hash) reject;

// Verificação de assinatura de geração
if (submitted_gen_sig != context.generation_signature) reject;

// Verificação de base target
if (base_target != context.base_target) reject;
```

#### Passo 4: Verificação de Carteira
```cpp
// Determinar signatário efetivo (considerando atribuições)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Verificar em cada carteira carregada a chave privada do signatário efetivo
// haveAccountKey() retorna Available, Locked ou Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Suporte a Atribuição:** Proprietário do plot pode atribuir direitos de forja para outro endereço. A carteira deve ter a chave do signatário efetivo, não necessariamente do proprietário do plot. Uma carteira com a chave disponível é suficiente; uma carteira bloqueada é reportada separadamente para que o operador possa desbloqueá-la.

#### Passo 5: Validação de Compressão
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Passo 6: Validação de Prova
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 bytes
    block_height,
    nonce,
    seed,                // 32 bytes
    compression,
    &result             // Saída: quality
);
```

**Algoritmo:**
1. Decodifica assinatura de geração de hex
2. Calcula a qualidade no nível de compressão especificado
3. Calcula o deadline bruto = quality / base_target (sem verificação de limiar)
4. Retorna valor de qualidade bruto

**Implementação:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Passo 7: Cálculo de Time Bending
```cpp
// Deadline bruto ajustado por dificuldade (segundos)
uint64_t raw_deadline = quality / base_target;

// Deadline com Time Bending (segundos), retornado ao minerador como poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Fórmula de Time Bending:**
```
Y = scale * (X^(1/3))
onde:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Propósito:** Transforma distribuição exponencial para Weibull (parâmetro de forma k=3). Soluções muito boas são forjadas mais tarde (a rede tem tempo para escanear seus discos) e soluções fracas são forjadas mais cedo. Isso encurta blocos longos e mantém a média de 120 segundos.

**Implementação:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Passo 8: Submissão ao Forjador
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // único indicador de obsolescência
    coinbase_outputs  // divisão opcional de pagamento do pool (vazio = saída única)
);
```

**Design Baseado em Fila:**
- Submissão adicionada à fila (rejeitada se a fila estiver cheia — `MAX_QUEUE_SIZE` = 1000, erro `"Submission queue is full, please try again later"`)
- RPC retorna imediatamente
- Thread worker processa assincronamente

**Implementação:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Processamento da Fila do Forjador

**Arquitetura:**
- Thread worker única e persistente
- Fila de submissão FIFO
- Estado de forja protegido por `m_forging_mutex` (escrito pela thread worker, lido pelo callback de forja defensiva a partir da validação)
- `cs_main` adquirido apenas brevemente, nunca mantido durante a espera

**Loop Principal da Thread Worker:**
```cpp
while (!shutdown) {
    // 1. Requisição de forja defensiva (prioridade máxima)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Verificar submissões em fila
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Aguardar deadline ou nova submissão
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // acorda pelo menos a cada 30 segundos
    }
}
```

**Forja Defensiva:** Quando chega um bloco concorrente para o mesmo tip, a validação chama `TryDefensiveForge()` através de um callback registrado. Se a solução local tiver qualidade melhor (menor), o worker forja imediatamente em vez de aguardar seu deadline, e o bloco recebido é rejeitado com `"pocx-defensive-forge"`. Veja [Capítulo 5: Sincronização de Tempo e Segurança](5-timing-security.md#mecanismo-de-forja-defensiva).

**Lógica de ProcessSubmission:**
```
1. Obter contexto atualizado: GetNewBlockContext(*chainman)

2. Verificação de obsolescência (descarte silencioso):
   - Incompatibilidade de block_hash → descartar (cobre altura, gen_sig e reorgs)

3. Calcular deadline com Time Bending:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Comparação de qualidade (menor = melhor):
   - Se quality >= current_best para o mesmo tip → descartar

5. Atualizar estado de forja:
   - Cancelar forja existente (se melhor encontrada)
   - Armazenar: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Calcular: forge_time = tip_block_time + deadline
   - Armazenar hash do tip para detecção de reorg
```

**Implementação:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Espera de Deadline e Forja de Bloco

**WaitForDeadlineOrNewSubmission:**

**Condições de Espera:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Quando o Deadline é Atingido - Validação de Contexto Atualizado:**
```
1. Obter contexto atual: GetNewBlockContext(*chainman)

2. Validação do hash do tip (cobre altura, gen_sig e reorgs):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Caso especial de base target:
   if (forging_base_target != current_base_target) {
       // Recalcular deadline com novo base target
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Aguardar novamente
   }

4. Tudo válido → ForgeBlock()
```

**Processo ForgeBlock:**

```
1. Determinar signatário efetivo (suporte a atribuição):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Criar script de coinbase:
   coinbase_script = P2WPKH(effective_signer);  // Paga ao signatário efetivo

3. Criar template de bloco:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Divisão opcional de pagamento do pool:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // restante para o signatário efetivo

5. Adicionar prova PoCX:
   block.pocxProof.account_id = plot_address;    // Endereço original do plot
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Recalcular merkle root:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Apenas na forja defensiva: avançar nTime até o deadline original (antes de assinar)

8. Assinar bloco (wallet->signPoCXBlock):
   // Usar chave do signatário efetivo (pode ser diferente do proprietário do plot)
   block.vchPubKey = effective_signer_pubkey;    // definido primeiro, o hash do bloco o inclui
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Submeter à cadeia:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Tratamento de resultado:
   if (accepted) {
       log_success();
       reset_forging_state();  // Pronto para próximo bloco
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementação:**
- Orquestração: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Passos 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Assinatura: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Decisões de Design Principais:**
- Coinbase paga ao signatário efetivo por padrão (uma saída, respeita atribuições); uma divisão opcional via `coinbase_outputs` paga as saídas listadas e envia o restante ao signatário efetivo. O destino da coinbase não é imposto pelo consenso
- Prova contém endereço original do plot (para validação)
- Assinatura da chave do signatário efetivo (prova de propriedade)
- Criação de template inclui transações do mempool automaticamente

---

## Validação de Bloco

### Fluxo de Validação de Bloco Recebido

Quando um bloco é recebido da rede ou submetido localmente, ele passa por validação em múltiplos estágios:

### Estágio 1: Validação de Cabeçalho (CheckBlockHeader)

**Validação Sem Contexto:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**Validação PoCX (quando ENABLE_POCX definido, fCheckPOW ativado e altura > 0):**

1. **Validação de Assinatura**: Verificar a assinatura do bloco via `VerifyPoCXBlockCompactSignature()` (erro: `"bad-pocx-sig"`)
2. **Verificação de Faixa de Compressão**: Verificar que `compression` está dentro dos limites de `GetPoCXCompressionBounds()` (erro: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Validação completa da prova PoC via `ValidateProofOfCapacity()` (erro: `"bad-pocx-proof"`)
4. **Correspondência de Qualidade**: A qualidade submetida deve corresponder à qualidade calculada (erro: `"bad-pocx-quality-mismatch"`)

Os passos 3 e 4 são ignorados quando `skip_pocx_proof` está ativado, ou seja, quando a prova do cabeçalho já foi validada (validação em lote durante a sincronização de cabeçalhos, `src/pocx/consensus/batch_validation.cpp`). No regtest, uma prova sintética determinística é aceita no lugar deles (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementação:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Estágio 2: Validação de Bloco (CheckBlock)

**Valida:**
- Correção da merkle root
- Validade de transações
- Requisitos de coinbase
- Limites de tamanho de bloco
- Regras padrão de consenso do Bitcoin

**Implementação:** `src/validation.cpp:CheckBlock()`

### Estágio 3: Validação Contextual de Cabeçalho (ContextualCheckBlockHeader)

**Validação Específica do PoCX:**

```cpp
#ifdef ENABLE_POCX
    // Passo 1: Validar altura do bloco
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Passo 2: Validar assinatura de geração
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Passo 3: Validar base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Passo 4: Timestamp não muito à frente no futuro (MAX_FUTURE_BLOCK_TIME = 15 segundos)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Passo 5: Timestamp não retrocede
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Passo 6: Verificar temporização do deadline (deadline com Time Bending <= tempo decorrido)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Passo 7: Forja defensiva (não é regra de validade, o peer não é punido)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Passos de Validação:**
1. **Altura:** Deve ser a altura anterior + 1
2. **Assinatura de Geração:** Deve corresponder ao valor calculado a partir do bloco anterior
3. **Base Target:** Deve corresponder ao valor pré-calculado a partir do bloco anterior
4. **Limite Futuro:** Timestamp no máximo 15 segundos à frente do relógio local
5. **Tempo Monotônico:** Timestamp não anterior ao do bloco anterior
6. **Temporização do Deadline:** O deadline com Time Bending deve ser ≤ tempo decorrido
7. **Forja Defensiva:** O bloco é recusado se o forjador local tiver uma solução melhor para o mesmo tip (veja [Capítulo 5](5-timing-security.md#mecanismo-de-forja-defensiva))

**Implementação:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Estágio 4: Conexão de Bloco (ConnectBlock)

**Validação Contextual Completa:**

```cpp
#ifdef ENABLE_POCX
    // Validação estendida de assinatura com suporte a atribuição
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Validação Estendida de Assinatura:**
1. Realizar validação básica de assinatura
2. Extrair o ID da conta da pubkey recuperada
3. Obter signatário efetivo para endereço do plot: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Verificar que o ID da conta da pubkey corresponde ao signatário efetivo

**Lógica de Atribuição:**
```cpp
// Função pura: o chamador resolve a atribuição via
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) e a passa como argumento
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Retornar signatário atribuído
    }

    return plotAddress;  // Sem atribuição - proprietário do plot assina
}
```

**Implementação:**
- Conexão: `src/validation.cpp:ConnectBlock()`
- Validação estendida: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Lógica de atribuição: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Estágio 5: Ativação da Cadeia

**Fluxo de ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validar e armazenar em disco
    2. ActivateBestChain → Atualizar tip da cadeia se esta for a melhor cadeia
    3. Notificar rede do novo bloco
```

**Implementação:** `src/validation.cpp:ProcessNewBlock()`

### Resumo de Validação

**Caminho Completo de Validação:**
```
Receber Bloco
    ↓
CheckBlockHeader (assinatura, compressão, prova PoC, correspondência de qualidade)
    ↓
CheckBlock (transações, merkle)
    ↓
ContextualCheckBlockHeader (altura, gen sig, base target, deadline)
    ↓
ConnectBlock (assinatura estendida com atribuições, transições de estado)
    ↓
ActivateBestChain (tratamento de reorg, extensão da cadeia)
    ↓
Propagação na Rede
```

---

## Sistema de Atribuição

### Visão Geral

Atribuições permitem que proprietários de plots deleguem direitos de forja para outros endereços enquanto mantêm a propriedade do plot.

**Casos de Uso:**
- Mineração em pool (plots atribuídos ao endereço do pool)
- Armazenamento frio (chave de mineração separada da propriedade do plot)
- Mineração multipartidária (infraestrutura compartilhada)

### Arquitetura de Atribuição

**Design Exclusivamente OP_RETURN:**
- Atribuições armazenadas em saídas OP_RETURN (sem UTXO)
- Sem requisitos de gasto (sem dust, sem taxas para manter)
- Rastreadas no estado estendido do CCoinsViewCache
- Ativadas após período de atraso (padrão: 30 blocos; 4 no regtest)

**Estados de Atribuição:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Nenhuma atribuição existe
    ASSIGNING = 1,   // Atribuição pendente de ativação (período de atraso)
    ASSIGNED = 2,    // Atribuição ativa, forja permitida
    REVOKING = 3,    // Revogação pendente (período de atraso, ainda ativa)
    REVOKED = 4      // Revogação completa, atribuição não mais ativa
};
```

### Criando Atribuições

**Formato de Transação:**
```cpp
Transaction {
    inputs: [...]  // pelo menos um input P2WPKH do endereço do plot (prova propriedade)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // um único push de 44 bytes (ASSIGNMENT_MARKER)
    ]
}
```

**Regras de Validação:**
1. Input deve ser assinado pelo proprietário do plot (prova propriedade): um input P2WPKH do endereço do plot assinado com SIGHASH_ALL simples
2. OP_RETURN contém dados de atribuição válidos
3. Plot deve estar UNASSIGNED ou REVOKED
4. Sem atribuições pendentes duplicadas no mempool, e no máximo uma atribuição por plot em um bloco
5. Taxa mínima de transação paga

**Ativação:**
- Atribuição se torna ASSIGNING na altura de confirmação
- Torna-se ASSIGNED após período de atraso (4 blocos regtest, 30 blocos mainnet)
- Atraso previne reatribuições rápidas durante disputas de blocos

**Implementação:** `src/pocx/assignments/opcodes.h`, validação em ConnectBlock

### Revogando Atribuições

**Formato de Transação:**
```cpp
Transaction {
    inputs: [...]  // pelo menos um input P2WPKH do endereço do plot (prova propriedade)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // um único push de 24 bytes (REVOCATION_MARKER)
    ]
}
```

**Regras de Validação:**
1. Mesma prova de propriedade das atribuições
2. Plot deve estar ASSIGNED (erro: `"cannot-revoke-inactive"`); uma atribuição ainda em seu atraso de ativação não pode ser revogada
3. No máximo uma revogação por plot em um bloco, e não no mesmo bloco que uma atribuição para esse plot

**Efeito:**
- Estado transiciona para REVOKING
- Após `nForgingRevocationDelay` blocos (720 mainnet, 8 regtest), transiciona para REVOKED
- Proprietário do plot pode forjar novamente depois que a revogação se torna efetiva
- Pode criar nova atribuição depois

### Validação de Atribuição Durante Mineração

**Determinação de Signatário Efetivo:**
```cpp
// Na validação de submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Na forja de bloco
coinbase_script = P2WPKH(effective_signer);  // Recompensa vai para aqui por padrão

// Na assinatura de bloco
signature = effective_signer_key.SignCompact(hash);  // Deve assinar com signatário efetivo
```

**Validação de Bloco:**
```cpp
// Em VerifyPoCXBlockCompactSignature (estendido)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Propriedades Principais:**
- Prova sempre contém endereço original do plot
- Assinatura deve ser do signatário efetivo
- Coinbase paga ao signatário efetivo por padrão (divisão opcional via `coinbase_outputs`, restante para o signatário efetivo; não imposto pelo consenso)
- Validação usa estado de atribuição na altura do bloco

---

## Propagação na Rede

### Anúncio de Bloco

**Protocolo P2P Padrão do Bitcoin:**
1. Bloco forjado submetido via `ProcessNewBlock()`
2. Bloco validado e adicionado à cadeia
3. Notificação de rede: `m_options.signals->BlockConnected()`
4. Camada P2P transmite bloco para peers

**Implementação:** net_processing padrão do Bitcoin Core

### Retransmissão de Bloco

**Blocos Compactos (BIP 152):**
- Usado para propagação eficiente de blocos
- Apenas IDs de transação enviados inicialmente
- Peers solicitam transações faltantes

**Retransmissão de Bloco Completo:**
- Fallback quando blocos compactos falham
- Dados completos de bloco transmitidos

### Reorganizações de Cadeia

**Tratamento de Reorg:**
```cpp
// Na thread worker do forjador
if (current_tip_hash != stored_tip_hash) {
    // Reorganização de cadeia detectada
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Nível de Blockchain:**
- Tratamento padrão de reorg do Bitcoin Core
- Melhor cadeia determinada por chainwork
- Blocos desconectados retornam ao mempool

---

## Detalhes Técnicos

### Prevenção de Deadlock

**Padrão de Deadlock ABBA (Prevenido):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**Solução:**
1. **submit_nonce:** `cs_main` adquirido brevemente duas vezes, nunca mantido durante a validação de prova
   - `GetNewBlockContext()` trata locking internamente
   - Segunda aquisição curta para a consulta de atribuição
   - Toda validação antes de submissão ao forjador

2. **Forjador:** Arquitetura baseada em fila
   - Thread worker única (join feito no shutdown)
   - Contexto atualizado em cada acesso
   - `cs_main` adquirido apenas para consultas curtas do tip, nunca enquanto `cs_wallet` é mantido

3. **Verificações de carteira:** Realizadas antes de operações caras
   - Rejeição antecipada se nenhuma chave disponível
   - Separado do acesso ao estado da blockchain

### Otimizações de Desempenho

**Validação Fail-Fast:**
```
1. Verificações de formato (imediatas)
2. Validação de contexto (leve)
3. Verificação de carteira (local)
4. Validação de prova (SIMD caro)
```

**Busca Única de Contexto:**
- Uma chamada `GetNewBlockContext()` por submissão
- Resultados em cache para múltiplas verificações
- Mais uma aquisição curta de cs_main (consulta de atribuição no RPC, tempo do tip no forjador)

**Eficiência de Fila:**
- Estrutura de submissão leve
- Sem base_target/deadline na fila (recalculados atualizados)
- Footprint mínimo de memória

### Tratamento de Obsolescência

**Design de Forjador "Burro":**
- Sem assinaturas de eventos da interface de validação (o único hook é o callback de forja defensiva invocado a partir da validação de cabeçalho)
- Validação lazy quando necessário
- Descartes silenciosos de submissões obsoletas

**Benefícios:**
- Arquitetura simples
- Sem sincronização complexa
- Robusto contra casos especiais

**Casos Especiais Tratados:**
- Mudanças do hash do tip (novo bloco, nova altura, nova assinatura de geração) → descartar
- Mudanças de base target → recalcular deadline
- Reorgs → resetar estado de forja

### Detalhes Criptográficos

**Assinatura de Geração:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Hash de Assinatura de Bloco:**
```cpp
// Usa HashWriter (double-SHA256) com serialização do Bitcoin (strings prefixadas pelo comprimento)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Formato de Assinatura Compacta:**
- 65 bytes: [recovery_id][r][s]
- Permite recuperação de chave pública
- Usado para eficiência de espaço

**ID da Conta:**
- HASH160 de 20 bytes de chave pública comprimida
- O mesmo hash de chave de 20 bytes de um witness program P2WPKH; o PoCX aceita apenas endereços P2WPKH (bech32)

### Limitações Conhecidas

1. Sem métricas de desempenho (taxas de submissão, distribuições de deadline)
2. Sem categorização detalhada de erros para mineradores
3. Consulta limitada de status do forjador (deadline atual, profundidade da fila)

---

## Referências de Código

**Implementações Core:**
- Interface RPC: `src/pocx/rpc/mining.cpp`
- Fila do Forjador: `src/pocx/mining/scheduler.cpp`
- Validação de Prova: `src/pocx/consensus/proof.cpp`
- Validação de Assinatura: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Validação de Bloco: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Lógica de Atribuição: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Gerenciamento de Contexto: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Estruturas de Dados:**
- Formato de Bloco: `src/primitives/block.h`
- Parâmetros de Consenso: `src/consensus/params.h`
- Rastreamento de Atribuição: `src/coins.h` (extensões do CCoinsViewCache)

---

## Apêndice: Especificações de Algoritmos

### Fórmula de Time Bending

**Definição Matemática:**
```
raw_deadline = quality / base_target  (bruto)

time_bended_deadline = scale * (raw_deadline)^(1/3)

onde:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementação:**
- Aritmética de ponto fixo (formato Q42)
- Cálculo de raiz cúbica apenas com inteiros
- Otimizado para aritmética de 256 bits

### Cálculo de Qualidade

**Processo:**
1. Derivar o índice do scoop (0–4095) a partir da assinatura de geração e da altura
2. Obter esse scoop do nonce no nível de escala declarado: um minerador o lê do plot, um validador o regenera (XOR de 2^nível nonces base)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. O resultado é a qualidade (quanto menor, melhor)

**Escala:**
- Nível X0: Baseline POC2 (teórico)
- Nível X1: Baseline XOR-transpose
- Nível Xn: 2^(n-1) × trabalho X1 embutido
- Escala maior = mais trabalho de geração de plot

### Ajuste de Base Target

**Ajuste a cada bloco:**
1. Calcular média móvel de base targets recentes
2. Calcular timespan real vs timespan alvo para a janela móvel
3. Ajustar base target proporcionalmente
4. Limitar para prevenir oscilações extremas

**Fórmula:**
```
avg_base_target = moving_average(base targets recentes)

// Correção híbrida: tempo de relógio ajustado pelos deadlines com Time Bending
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target de cada bloco na janela (seu deadline bruto, sem Time Bending)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // nunca mais fácil que o gênesis
new_base_target = max(new_base_target, 1)
```

O bloco seguinte ao gênesis usa o base target do gênesis sem alteração.

---

*Esta documentação reflete a implementação do consenso PoCX na versão v31.3.1-pocx (dezembro de 2026).*

---

[← Anterior: Formato de Plot](2-plot-format.md) | [📘 Índice](index.md) | [Próximo: Atribuições de Forja →](4-forging-assignments.md)
