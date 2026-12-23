[← Anterior: Parâmetros de Rede](6-network-parameters.md) | [📘 Índice](index.md) | [Próximo: Guia da Carteira →](8-wallet-guide.md)

---

# Capítulo 7: Referência da Interface RPC

Referência completa para comandos RPC do Bitcoin-PoCX, incluindo RPCs de mineração, gerenciamento de atribuições e RPCs de blockchain modificados.

---

## Índice

1. [Configuração](#configuração)
2. [RPCs de Mineração PoCX](#rpcs-de-mineração-pocx)
3. [RPCs de Atribuição](#rpcs-de-atribuição)
4. [RPCs de Blockchain Modificados](#rpcs-de-blockchain-modificados)
5. [RPCs Desabilitados e Restritos](#rpcs-desabilitados-e-restritos)
6. [Exemplos de Integração](#exemplos-de-integração)
7. [Tratamento de Erros](#tratamento-de-erros)

---

## Configuração

### RPCs de Mineração

`get_mining_info` está sempre disponível quando compilado com `ENABLE_POCX=ON`; `submit_nonce` requer adicionalmente uma compilação com suporte a carteira (`ENABLE_WALLET`). Autenticação RPC padrão é necessária. `submit_nonce` é limitado apenas pela fila de submissão (1000 entradas); quando a fila está cheia, a chamada falha e o minerador deve tentar novamente.

**Implementação**: `src/pocx/rpc/mining.cpp`

---

## RPCs de Mineração PoCX

### get_mining_info

**Categoria**: mining

**Requer Carteira**: Não

**Propósito**: Retorna parâmetros de mineração atuais necessários para mineradores externos escanearem arquivos de plot e calcularem deadlines.

**Parâmetros**: Nenhum

**Valores de Retorno**:
```jsonc
{
  "blocks": 12344,                           // numérico, altura atual do bloco
  "currentblockweight": 4000,                // numérico, opcional (último bloco montado)
  "currentblocktx": 0,                       // numérico, opcional (último bloco montado)
  "pooledtx": 3,                             // numérico, transações no mempool
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // nome da rede
  "signet_challenge": "5121...",             // hex, apenas signet
  "generation_signature": "abc123...",       // hex, 64 caracteres
  "base_target": 36650387592,                // numérico
  "height": 12345,                           // numérico, altura do próximo bloco
  "block_hash": "def456...",                 // hex, tip atual da cadeia
  "target_quality": 18446744073709551615,    // uint64_max (todas as soluções aceitas)
  "minimum_compression_level": 1,            // numérico
  "target_compression_level": 2,             // numérico
  "warnings": []                             // array de strings (avisos de rede e de blockchain)
}
```

**Descrições dos Campos**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Campos gerais do nó, como no `getmininginfo` do Bitcoin Core
- `generation_signature`: Entropia determinística de mineração para esta altura de bloco
- `base_target`: Dificuldade atual (maior = mais fácil)
- `height`: Altura do bloco que mineradores devem mirar
- `block_hash`: Hash do tip atual da cadeia (o bloco pai do bloco que está sendo minerado). Deve ser repassado sem alteração a `submit_nonce`; uma divergência é rejeitada como obsoleta
- `target_quality`: Limiar de qualidade (atualmente uint64_max, sem filtragem)
- `minimum_compression_level`: Nível de escala mínimo aceito
- `target_compression_level`: Nível de escala recomendado

**Códigos de Erro**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: O nó está importando ou reindexando blocos (não é lançado durante a sincronização normal com a rede)

**Exemplo**:
```bash
bitcoin-cli get_mining_info
```

**Implementação**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Categoria**: mining

**Requer Carteira**: Sim (para chaves privadas)

**Propósito**: Submeter uma solução de mineração PoCX. Valida prova, enfileira para forja com Time Bending e automaticamente cria bloco no tempo agendado.

**Parâmetros**:
1. `block_hash` (string hex, obrigatório) - Hash do tip atual da cadeia (`block_hash` de `get_mining_info`)
2. `height` (numérico, obrigatório) - Altura do bloco que está sendo minerado (`height` de `get_mining_info`)
3. `generation_signature` (string hex, obrigatório) - Assinatura de geração (64 caracteres)
4. `base_target` (numérico, obrigatório) - Base target para este bloco
5. `account_id` (string hex, obrigatório) - ID da conta (exatamente 40 caracteres hex = 20 bytes; um endereço não é aceito)
6. `seed` (string hex, obrigatório) - Seed do plot (64 caracteres hex = 32 bytes)
7. `nonce` (numérico, obrigatório) - Nonce de mineração
8. `compression` (numérico, obrigatório) - Nível de escala do plot; deve estar dentro de `minimum_compression_level`..`target_compression_level` de `get_mining_info` (atualmente 1-2)
9. `raw_quality` (numérico, obrigatório) - Qualidade calculada pelo minerador (apenas informativa; o nó a recalcula)
10. `coinbase_outputs` (array, opcional) - Divisão de pagamento do pool `[{"address": "...", "amount_sat": n}, ...]`; o restante (recompensa não alocada mais todas as taxas) vai para o signatário efetivo. Omitido = saída única para o signatário efetivo

**Valores de Retorno** (sucesso):
```jsonc
{
  "raw_quality": 120,       // qualidade bruta da validação de prova
  "poc_time": 45            // tempo de forja com Time Bending em segundos
}
```

Não há campo `accepted`. Em caso de rejeição, o RPC **não** retorna um objeto JSON — ele lança um `JSONRPCError` (ver Códigos de Erro abaixo).

**Passos de Validação**:
1. **Validação de Formato** (fail-fast):
   - ID da conta: exatamente 40 caracteres hex
   - Seed: exatamente 64 caracteres hex
2. **Validação de Contexto**:
   - Hash do bloco deve corresponder ao tip atual
   - Altura deve corresponder a tip atual + 1
   - Assinatura de geração deve corresponder à atual
   - Base target deve corresponder ao atual
3. **Verificação de Carteira**:
   - Determinar signatário efetivo (verificar atribuições ativas)
   - Verificar que carteira tem chave privada para signatário efetivo
4. **Validação de Prova** (cara):
   - Validar prova PoCX com limites de compressão
   - Calcular qualidade bruta
5. **Submissão ao Scheduler**:
   - Enfileirar nonce para forja com Time Bending
   - Bloco será criado automaticamente em forge_time

**Códigos de Erro** (lançados como `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Formato inválido (account_id, seed), incompatibilidade de altura (`"Invalid height: expected X, got Y"`), nível de compressão fora de [mínimo, alvo] ou entrada malformada em `coinbase_outputs`
- `RPC_VERIFY_REJECTED`: Incompatibilidade de hash de bloco, incompatibilidade de assinatura de geração, incompatibilidade de base target ou validação de prova falhou
- `RPC_INVALID_ADDRESS_OR_KEY`: Sem chave privada para signatário efetivo, ou endereço inválido em `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` fora da faixa em `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: A carteira que contém a chave do signatário efetivo está bloqueada (desbloqueie com `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Fila de submissão cheia
- `RPC_INTERNAL_ERROR`: Falha ao inicializar scheduler PoCX

**Códigos de Erro de Validação de Prova** (`error_code` na mensagem `PoCX validation failed: ...` de um erro `RPC_VERIFY_REJECTED`; `-2`, `-107` e `-108` ocorrem apenas na validação de bloco, nunca em `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Exemplo**:
```bash
bitcoin-cli submit_nonce \
  "blockhash..." \
  12345 \
  "gensig..." \
  18325193796 \
  "1234567890abcdef1234567890abcdef12345678" \
  "seed..." \
  999888777 \
  1 \
  123456789
```

**Notas**:
- Submissão é assíncrona - RPC retorna imediatamente, bloco forjado depois
- Time Bending atrasa boas soluções para permitir escaneamento de plots em toda a rede
- Sistema de atribuição: se plot atribuído, carteira deve ter chave do endereço de forja
- Limites de compressão ajustados dinamicamente baseado na altura do bloco

**Implementação**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## RPCs de Atribuição

### get_assignment

**Categoria**: mining

**Requer Carteira**: Não

**Propósito**: Consultar status de atribuição de forja para um endereço de plot. Somente leitura, sem carteira necessária.

**Parâmetros**:
1. `plot_address` (string, obrigatório) - Endereço do plot (formato P2WPKH bech32)
2. `height` (numérico, opcional) - Altura do bloco para consulta (padrão: tip atual)

**Valores de Retorno** (sem atribuição):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Valores de Retorno** (atribuição ativa):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": false
}
```

**Valores de Retorno** (revogando):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "REVOKING",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": true,
  "revocation_txid": "def456...",
  "revocation_height": 12300,
  "revocation_effective_height": 13020
}
```

**Valores de Retorno** (operação pendente no mempool, adicionada a qualquer um dos acima):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": "",
  "pending": {
    "type": "assignment",
    "txid": "abc123...",
    "forging_address": "pocx1qforger..."
  }
}
```

`pending` aparece apenas quando nenhuma `height` é informada e o mempool contém uma atribuição ou revogação não confirmada para o plot. `type` é `"assignment"` ou `"revocation"`; `forging_address` está presente apenas para uma atribuição. Todos os demais campos continuam refletindo a visão confirmada.

**Estados de Atribuição**:
- `UNASSIGNED`: Nenhuma atribuição existe
- `ASSIGNING`: Tx de atribuição confirmada, atraso de ativação em andamento
- `ASSIGNED`: Atribuição ativa, direitos de forja delegados
- `REVOKING`: Tx de revogação confirmada, ainda ativa até atraso expirar
- `REVOKED`: Revogação completa, direitos de forja retornados ao proprietário do plot

**Códigos de Erro**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Endereço inválido ou não P2WPKH (bech32)

**Exemplo**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementação**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Categoria**: wallet

**Requer Carteira**: Sim (deve estar carregada e desbloqueada)

**Propósito**: Criar transação de atribuição de forja para delegar direitos de forja para outro endereço (ex: pool de mineração).

**Parâmetros**:
1. `plot_address` (string, obrigatório) - Endereço do proprietário do plot (deve possuir chave privada, P2WPKH bech32)
2. `forging_address` (string, obrigatório) - Endereço para atribuir direitos de forja (P2WPKH bech32)
3. `fee_rate` (numérico, opcional) - Taxa em BTCX/kvB (padrão: `0` → estimativa de taxa mínima padrão da carteira; o padrão de 10× minRelayFee aplica-se apenas ao diálogo do Qt GUI, não a este RPC)

**Valores de Retorno**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Requisitos**:
- Carteira carregada e desbloqueada
- Chave privada para plot_address na carteira
- Ambos os endereços devem ser P2WPKH (formato bech32: pocx1q... mainnet, tpocx1q... testnet)
- Endereço do plot deve ter UTXOs confirmados (prova propriedade)
- Plot deve estar UNASSIGNED ou REVOKED (um plot ASSIGNING, ASSIGNED ou REVOKING é rejeitado; revogue e aguarde o atraso de revogação primeiro)

**Estrutura de Transação**:
- Input: UTXO do endereço do plot (prova propriedade)
- Output: script OP_RETURN (46 bytes) = opcode `OP_RETURN` + comprimento de push de 1 byte + payload de dados de 44 bytes (marcador `POCX` 4 + plot_address 20 + forging_address 20)
- Output: Troco retornado para carteira

**Ativação**:
- Atribuição se torna ASSIGNING na confirmação
- Torna-se ASSIGNED após `nForgingAssignmentDelay` blocos
- Atraso previne reatribuição rápida durante forks da cadeia

**Códigos de Erro**:
- `RPC_WALLET_NOT_FOUND`: Nenhuma carteira disponível
- `RPC_WALLET_UNLOCK_NEEDED`: Carteira criptografada e bloqueada
- `RPC_WALLET_ERROR`: Criação de transação falhou (endereço não P2WPKH, sem coins no endereço do plot, fundos insuficientes, estimativa de taxa, assinatura)
- `RPC_TRANSACTION_REJECTED`: O mempool local rejeitou a transação (ex: `plot-not-available-for-assignment`, `assignment-conflict`); a carteira a abandona, de modo que o coin do plot volta a ser gastável

Com `-walletbroadcast=0`, a transação é apenas registrada na carteira, não submetida, e nenhuma verificação de mempool é feita.

**Exemplo**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementação**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Categoria**: wallet

**Requer Carteira**: Sim (deve estar carregada e desbloqueada)

**Propósito**: Revogar atribuição de forja existente, retornando direitos de forja ao proprietário do plot.

**Parâmetros**:
1. `plot_address` (string, obrigatório) - Endereço do plot (deve possuir chave privada, P2WPKH bech32)
2. `fee_rate` (numérico, opcional) - Taxa em BTCX/kvB (padrão: `0` → estimativa de taxa mínima padrão da carteira; o padrão de 10× minRelayFee aplica-se apenas ao diálogo do Qt GUI, não a este RPC)

**Valores de Retorno**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Requisitos**:
- Carteira carregada e desbloqueada
- Chave privada para plot_address na carteira
- Endereço do plot deve ser P2WPKH (formato bech32)
- Endereço do plot deve ter UTXOs confirmados

**Estrutura de Transação**:
- Input: UTXO do endereço do plot (prova propriedade)
- Output: script OP_RETURN (26 bytes) = opcode `OP_RETURN` + comprimento de push de 1 byte + payload de dados de 24 bytes (marcador `XCOP` 4 + plot_address 20)
- Output: Troco retornado para carteira

**Efeito**:
- Estado transiciona para REVOKING assim que a revogação é confirmada (até lá, `get_assignment` a reporta como `pending`)
- Endereço de forja ainda pode forjar durante período de atraso
- Torna-se REVOKED após `nForgingRevocationDelay` blocos
- Proprietário do plot pode forjar após revogação efetiva
- Pode criar nova atribuição após revogação completa

**Códigos de Erro**:
- `RPC_WALLET_NOT_FOUND`: Nenhuma carteira disponível
- `RPC_WALLET_UNLOCK_NEEDED`: Carteira criptografada e bloqueada
- `RPC_WALLET_ERROR`: Criação de transação falhou (endereço não P2WPKH, sem coins no endereço do plot, fundos insuficientes, estimativa de taxa, assinatura)
- `RPC_TRANSACTION_REJECTED`: O mempool local rejeitou a transação (ex: `cannot-revoke-inactive`, `revocation-conflict`); a carteira a abandona, de modo que o coin do plot volta a ser gastável

Com `-walletbroadcast=0`, a transação é apenas registrada na carteira, não submetida, e nenhuma verificação de mempool é feita.

**Exemplo**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Notas**:
- Apenas um plot ASSIGNED pode ser revogado; em qualquer outro estado a chamada falha com `RPC_TRANSACTION_REJECTED` e a transação é abandonada
- Não pode cancelar revogação uma vez submetida

**Implementação**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## RPCs de Blockchain Modificados

### getdifficulty

**Modificações PoCX**:
- **Cálculo**: `reference_base_target / current_base_target`
- **Referência**: Capacidade de rede de 1 TiB (base_target = 36650387592)
- **Interpretação**: Capacidade estimada de armazenamento da rede em TiB
  - Exemplo: `1.0` = ~1 TiB
  - Exemplo: `1024.0` = ~1 PiB
- **Diferença do PoW**: Representa capacidade, não poder de hash

**Exemplo**:
```bash
bitcoin-cli getdifficulty
# Retorna: 2048.5 (rede ~2 PiB)
```

**Implementação**: `src/rpc/blockchain.cpp`

---

### getblockheader

**Campos Adicionados pelo PoCX**:
- `time_since_last_block` (numérico) - Segundos desde bloco anterior (adicionado junto com mediantime)
- `poc_time` (numérico) - Tempo de forja com Time Bending em segundos
- `base_target` (numérico) - Base target de dificuldade PoCX
- `generation_signature` (string hex) - Assinatura de geração
- `pocx_proof` (objeto):
  - `account_id` (string) - Conta do plot como endereço bech32
  - `seed` (string hex) - Seed do plot (32 bytes)
  - `nonce` (numérico) - Nonce de mineração
  - `compression` (numérico) - Nível de escala usado
  - `quality` (numérico) - Valor de qualidade reivindicado
- `pubkey` (string hex) - Chave pública do signatário do bloco (33 bytes)
- `signer_address` (string, opcional) - Endereço do signatário do bloco (presente apenas se a pubkey for válida)
- `signature` (string hex) - Assinatura do bloco (65 bytes)

**Campos Removidos pelo PoCX**:
- `nonce`, `bits`, `target` - Removidos (específicos de PoW; `mediantime` é mantido)

**Exemplo**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementação**: `src/rpc/blockchain.cpp`

---

### getblock

**Modificações PoCX**: Mesmo que getblockheader, mais dados completos de transação

**Exemplo**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbose com detalhes de tx
```

**Implementação**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**Campos Adicionados pelo PoCX**:
- `base_target` (numérico) - Base target atual
- `generation_signature` (string hex) - Assinatura de geração atual

**Campos Modificados pelo PoCX**:
- `difficulty` - Usa cálculo PoCX (baseado em capacidade)

**Campos Removidos pelo PoCX**:
- `bits`, `target` - Removidos (específicos de PoW; `mediantime` é mantido)

**Exemplo**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementação**: `src/rpc/blockchain.cpp`

---

### getchainstates

**Campos Adicionados pelo PoCX** (por chainstate):
- `base_target` (numérico) - Base target de dificuldade PoCX
- `generation_signature` (string hex) - Assinatura de geração PoCX

**Campos Removidos pelo PoCX**:
- `bits`, `target` - Removidos (específicos de PoW)

**Implementação**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**Campos Adicionados pelo PoCX**:
- `pocx_type` (string, opcional) - `assignment` ou `revocation` se a transação contiver um marcador OP_RETURN do PoCX; ausente caso contrário

**Implementação**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**Campos Adicionados pelo PoCX**:
- `generation_signature` (string hex) - Para mineração em pool
- `base_target` (numérico) - Para mineração em pool

**Campos Removidos pelo PoCX**:
- `target` - Removido (substituído por `base_target`)
- `noncerange` - Removido (específico de PoW)
- `bits` - Removido (específico de PoW)

**Notas**:
- Ainda inclui dados completos de transação para construção de bloco
- Usado por servidores de pool para mineração coordenada

**Exemplo**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementação**: `src/rpc/mining.cpp`

---

### submitblock

**Modificações PoCX**:
- Se o bloco submetido não tiver assinatura, o nó o assina no próprio lugar com a chave de carteira do signatário efetivo (a carteira que contém essa chave deve estar carregada e desbloqueada)
- Um bloco que já está assinado é processado como está
- `RPC_INVALID_ADDRESS_OR_KEY` é lançado se o bloco não puder ser assinado

**Implementação**: `src/rpc/mining.cpp`

---

## RPCs Desabilitados e Restritos

Os seguintes RPCs específicos de PoW são desabilitados ou restritos no modo PoCX:

### getnetworkhashps
- **Motivo**: Taxa de hash não aplicável a Proof of Capacity
- **Alternativa**: Use `getdifficulty` para estimativa de capacidade de rede

### getmininginfo
- **Motivo**: Retorna informações específicas de PoW
- **Alternativa**: Use `get_mining_info` (específico do PoCX)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Status**: Disponíveis como comandos ocultos (`generatetoaddress`, `generatetodescriptor`, `generateblock` funcionais no regtest para testes; `generate` é um stub que sempre retorna `RPC_METHOD_NOT_FOUND`, como no Bitcoin Core)
- **Nota**: No regtest, esses comandos forjam blocos com uma prova sintética determinística assinada pela conta de regtest embutida; não há arquivos de plot nem carteira envolvidos. Com mocktime definido (`-mocktime` / `setmocktime`), o relógio é avançado até o tempo de forja; caso contrário, a chamada falha com "block not yet forgeable" até que o deadline tenha decorrido. Veja [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Produção**: Use plotter externo + minerador + `submit_nonce`

**Implementação**: `src/rpc/mining.cpp`

---

## Exemplos de Integração

### Integração de Minerador Externo

**Loop Básico de Mineração**:
```python
import requests
import time

RPC_URL = "http://user:pass@localhost:8332"

def rpc_call(method, params=[]):
    payload = {
        "jsonrpc": "2.0",
        "id": "miner",
        "method": method,
        "params": params
    }
    response = requests.post(RPC_URL, json=payload).json()
    if response.get("error"):
        raise RuntimeError(f"{response['error']['code']}: {response['error']['message']}")
    return response["result"]

# Loop de mineração
while True:
    # 1. Obter parâmetros de mineração
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Escanear arquivos de plot (implementação externa)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Submeter melhor solução (rpc_call lança RuntimeError em caso de rejeição)
    try:
        result = rpc_call("submit_nonce", [
            info["block_hash"],
            height,
            gen_sig,
            base_target,
            best_nonce["account_id"],
            best_nonce["seed"],
            best_nonce["nonce"],
            best_nonce["compression"],
            best_nonce["raw_quality"]
        ])
        print(f"Solution accepted! Quality: {result['raw_quality']}, "
              f"Forge time: {result['poc_time']}s")
    except RuntimeError as e:
        print(f"Rejected: {e}")

    # 4. Aguardar próximo bloco
    time.sleep(10)  # Intervalo de polling
```

---

### Padrão de Integração de Pool

**Fluxo de Trabalho do Servidor de Pool**:
1. Mineradores criam atribuições de forja para endereço do pool
2. Pool executa carteira com chaves do endereço de forja
3. Pool chama `get_mining_info` e distribui para mineradores
4. Mineradores submetem soluções via pool (não diretamente para cadeia)
5. Pool valida e chama `submit_nonce` com chaves do pool
6. Pool distribui recompensas conforme política do pool

**Gerenciamento de Atribuição**:
```bash
# Minerador cria atribuição (da carteira do minerador)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Aguardar ativação (30 blocos mainnet)

# Pool verifica status de atribuição
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Pool pode agora submeter nonces para este plot
# (carteira do pool deve ter chave privada de pocx1qpool...)
```

---

### Consultas de Block Explorer

**Consultando Dados de Bloco PoCX**:
```bash
# Obter último bloco
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Obter detalhes do bloco com prova PoCX
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Extrair campos específicos do PoCX
echo $BLOCK | jq '{
  height: .height,
  time_since_last: .time_since_last_block,
  poc_time: .poc_time,
  base_target: .base_target,
  generation_signature: .generation_signature,
  pocx_proof: .pocx_proof,
  signer_address: .signer_address,
  plot_address: .pocx_proof.account_id
}'
```

**Detectando Transações de Atribuição**:
```bash
# Escanear transação por OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Verificar marcador de atribuição (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Tratamento de Erros

### Padrões Comuns de Erro

**Incompatibilidade de Altura** (lançado `RPC_INVALID_PARAMETER`, código -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Solução**: Re-buscar info de mineração, cadeia avançou

**Incompatibilidade de Assinatura de Geração** (lançado `RPC_VERIFY_REJECTED`, código -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Solução**: Re-buscar info de mineração, novo bloco chegou

**Sem Chave Privada**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Solução**: Importar chave para plot ou endereço de forja

**Ativação de Atribuição Pendente**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Solução**: Aguardar atraso de ativação expirar

---

## Referências de Código

- **RPCs de Mineração**: `src/pocx/rpc/mining.cpp`
- **RPCs de Atribuição**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **RPCs de Blockchain**: `src/rpc/blockchain.cpp`
- **Validação de Prova**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Estado de Atribuição**: `src/pocx/assignments/assignment_state.cpp`
- **Criação de Transação**: `src/pocx/assignments/transactions.cpp`

---

## Referências Cruzadas

Capítulos relacionados:
- [Capítulo 3: Consenso e Mineração](3-consensus-and-mining.md) - Detalhes do processo de mineração
- [Capítulo 4: Atribuições de Forja](4-forging-assignments.md) - Arquitetura do sistema de atribuição
- [Capítulo 6: Parâmetros de Rede](6-network-parameters.md) - Valores de atraso de atribuição
- [Capítulo 8: Guia da Carteira](8-wallet-guide.md) - GUI para gerenciamento de atribuição

---

[← Anterior: Parâmetros de Rede](6-network-parameters.md) | [📘 Índice](index.md) | [Próximo: Guia da Carteira →](8-wallet-guide.md)
