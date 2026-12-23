[← Anterior: Referência RPC](7-rpc-reference.md) | [📘 Índice](index.md)

---

# Capítulo 8: Guia do Usuário da Carteira e Interface Gráfica

Guia completo para a carteira Qt do Bitcoin-PoCX e gerenciamento de atribuição de forja.

---

## Índice

1. [Visão Geral](#visão-geral)
2. [Unidades de Moeda](#unidades-de-moeda)
3. [Diálogo de Atribuição de Forja](#diálogo-de-atribuição-de-forja)
4. [Histórico de Transações](#histórico-de-transações)
5. [Requisitos de Endereço](#requisitos-de-endereço)
6. [Integração de Mineração](#integração-de-mineração)
7. [Resolução de Problemas](#resolução-de-problemas)
8. [Melhores Práticas de Segurança](#melhores-práticas-de-segurança)

---

## Visão Geral

### Recursos da Carteira Bitcoin-PoCX

A carteira Qt do Bitcoin-PoCX (`bitcoin-qt`) fornece:
- Funcionalidade padrão de carteira Bitcoin Core (enviar, receber, gerenciamento de transações)
- **Gerenciador de Atribuição de Forja**: GUI para criar/revogar atribuições de plots
- **Recursos de Mineração**: RPCs de mineração e atribuições de forja estão sempre disponíveis quando compilado com `ENABLE_POCX=ON`
- **Histórico de Transações**: Exibição de transações de atribuição e revogação

### Iniciando a Carteira

**Apenas Nó** (sem mineração):
```bash
./build/bin/bitcoin-qt
```

**Com RPC** (para mineradores externos):
```bash
./build/bin/bitcoin-qt -server
```

**Alternativa de Linha de Comando**:
```bash
./build/bin/bitcoind
```

### Requisitos de Mineração

**Para Operações de Mineração**:
- Carteira com endereços P2WPKH e chaves privadas
- Plotter externo (`pocx_plotter`) para geração de plots
- Minerador externo (`pocx_miner`) para mineração

**Para Mineração em Pool**:
- Criar atribuição de forja para endereço do pool
- Nenhuma carteira é necessária na máquina de mineração; o nó do pool guarda a chave de forja em sua carteira

---

## Unidades de Moeda

### Exibição de Unidade

O Bitcoin-PoCX usa a unidade de moeda **BTCX** (não BTC):

| Unidade | Satoshis | 1 BTCX exibido como |
|---------|----------|----------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**Configurações da GUI**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Diálogo de Atribuição de Forja

### Acessando o Diálogo

- **Aba da Barra de Ferramentas**: "Forging Assignment" (Atribuição de Forja) na barra de ferramentas principal (visível quando compilado com `ENABLE_POCX=ON`). Uma carteira precisa estar carregada antes: na primeira inicialização, clique em "Create a new wallet" (criar uma nova carteira) e depois crie um endereço do plot em Receive com o tipo de endereço "Bech32 (SegWit)".
- **Tamanho da Janela**: 600×450 pixels

### Modos do Diálogo

#### Modo 1: Criar Atribuição

**Propósito**: Delegar direitos de forja para pool ou outro endereço enquanto mantém propriedade do plot.

**Casos de Uso**:
- Mineração em pool (atribuir para endereço do pool)
- Armazenamento frio (chave de mineração separada da propriedade do plot)
- Infraestrutura compartilhada (delegar para carteira online)

**Requisitos**:
- Endereço do plot (P2WPKH bech32, deve possuir chave privada)
- Endereço de forja (P2WPKH bech32, diferente do endereço do plot)
- Carteira desbloqueada (se criptografada). O diálogo não solicita a frase secreta: desbloqueie antes em Window → Console com `walletpassphrase "your_passphrase" 300`
- Endereço do plot tem UTXOs confirmados

**Passos**:
1. Selecione o modo "Create Assignment" (Criar Atribuição)
2. Escolha o endereço do plot no dropdown ou insira manualmente
3. Insira o endereço de forja (pool ou delegado)
4. Clique em "Send Assignment" (Enviar Atribuição; o botão exibe "Send Transaction" até que um modo seja selecionado e é habilitado quando os dados inseridos são válidos)
5. Transação transmitida imediatamente
6. Atribuição ativa após `nForgingAssignmentDelay` blocos:
   - Mainnet/Testnet: 30 blocos (~1 hora)
   - Regtest: 4 blocos (~8 minutos com espaçamento de 120s)

**Taxa de Transação**: Fixa em 10× `minRelayFee` na GUI; os RPCs `create_assignment` / `revoke_assignment` aceitam um `fee_rate` opcional

**Estrutura de Transação**:
- Input: UTXO do endereço do plot (prova propriedade)
- Saída OP_RETURN (script de 46 bytes, payload de dados de 44 bytes): marcador `POCX` + plot_address + forging_address
- Saída de troco: Retornado para carteira

#### Modo 2: Revogar Atribuição

**Propósito**: Cancelar atribuição de forja e retornar direitos ao proprietário do plot.

**Requisitos**:
- Endereço do plot (deve possuir chave privada)
- Plot está no estado ASSIGNED (um plot ASSIGNING não pode ser revogado até ser ativado; caso contrário: "Cannot revoke assignment: plot is in ... state")
- Carteira desbloqueada (se criptografada); desbloqueie como descrito no Modo 1
- Endereço do plot tem UTXOs confirmados

**Passos**:
1. Selecione o modo "Revoke Assignment" (Revogar Atribuição)
2. Escolha o endereço do plot
3. Clique em "Send Revocation" (Enviar Revogação)
4. Transação transmitida imediatamente
5. Revogação efetiva após `nForgingRevocationDelay` blocos:
   - Mainnet/Testnet: 720 blocos (~24 horas)
   - Regtest: 8 blocos (~16 minutos com espaçamento de 120s)

**Efeito**:
- Endereço de forja ainda pode forjar durante período de atraso
- Proprietário do plot recupera direitos após revogação completa
- Pode criar nova atribuição depois

**Estrutura de Transação**:
- Input: UTXO do endereço do plot (prova propriedade)
- Saída OP_RETURN (script de 26 bytes, payload de dados de 24 bytes): marcador `XCOP` + plot_address
- Saída de troco: Retornado para carteira

#### Modo 3: Verificar Status de Atribuição

**Propósito**: Consultar estado atual de atribuição para qualquer endereço de plot.

**Requisitos**: Carteira carregada (somente leitura, sem necessidade de chaves privadas ou desbloqueio). Sem carteira, use `bitcoin-cli get_assignment`.

**Passos**:
1. Selecione o modo "Check Assignment Status" (Verificar Status de Atribuição)
2. Insira o endereço do plot
3. Clique em "Check Status" (Verificar Status)
4. Caixa de status exibe estado atual com detalhes

**Indicadores de Estado** (codificados por cor):

**Cinza - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Laranja - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Verde - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Vermelho-Laranja - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Vermelho - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Histórico de Transações

### Exibição de Transação de Atribuição

- **Tipo**: "Assignment" (Atribuição)
- **Ícone**: Ícone de mineração (mesmo que blocos minerados)
- **Coluna de Endereço**: Endereço do plot (endereço cujos direitos de forja estão sendo atribuídos)
- **Coluna de Valor**: Taxa de transação (negativo, transação de saída)
- **Coluna de Status**: Contagem de confirmações (0-6+)

**Detalhes** (quando clicado):
- ID da transação
- Endereço do plot da atribuição
- Endereço de forja da atribuição (parseado do OP_RETURN)
- Altura de ativação da atribuição ("Pending confirmation" até ser confirmada)
- Taxa de transação
- Timestamp

### Exibição de Transação de Revogação

- **Tipo**: "Revocation" (Revogação)
- **Ícone**: Ícone de mineração
- **Coluna de Endereço**: Endereço do plot
- **Coluna de Valor**: Taxa de transação (negativo)
- **Coluna de Status**: Contagem de confirmações

**Detalhes** (quando clicado):
- ID da transação
- Endereço do plot da revogação
- Altura efetiva de revogação
- Taxa de transação
- Timestamp

### Filtragem de Transações

**Filtros Disponíveis**:
- "All" (Todas; padrão, inclui atribuições/revogações)
- Intervalo de datas
- Valor mínimo
- Busca por endereço
- Busca por ID de transação
- Busca por rótulo (se endereço rotulado)

**Nota**: Transações de Atribuição/Revogação atualmente aparecem sob o filtro "All". Filtro dedicado por tipo ainda não implementado.

### Ordenação de Transações

**Ordem de Ordenação** (pela chave de ordenação da UI):
- Enviadas (SendToAddress, SendToOther)
- Recebidas (RecvWithAddress, RecvFromOther)
- Atribuição (PoCXAssignment)
- Revogação (PoCXRevocation)
- Outras / Geradas

---

## Requisitos de Endereço

### Apenas P2WPKH (SegWit v0)

**Operações de forja requerem**:
- Endereços codificados em Bech32 (começando com "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- Formato P2WPKH (Pay-to-Witness-Public-Key-Hash)
- Hash de chave de 20 bytes

**NÃO Suportados**:
- P2PKH (legado, começando com "b" na mainnet)
- P2SH (SegWit encapsulado, começando com "d" na mainnet)
- P2TR (Taproot, começando com "pocx1p")

**Justificativa**: Assinaturas de bloco PoCX requerem formato específico witness v0 para validação de prova.

### Filtragem de Dropdown de Endereço

**ComboBox de Endereço do Plot**:
- Automaticamente populado com endereços de recebimento da carteira
- Filtra endereços não-P2WPKH
- Mostra formato: "Label (address)" (rótulo e endereço) se rotulado, caso contrário apenas endereço
- Primeiro item: "-- Enter custom address --" (inserir endereço personalizado) para entrada manual

**Entrada Manual**:
- Valida formato quando inserido
- Deve ser bech32 P2WPKH válido
- Botão desabilitado se formato inválido

### Mensagens de Erro de Validação

**Erros do Diálogo**:
- "Plot address must be segwit v0 (bech32)"
- Endereço de forja inválido desabilita silenciosamente o botão Send
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (a carteira está bloqueada; os RPCs reportam, em vez disso, "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Integração de Mineração

### Requisitos de Configuração

**Configuração do Nó**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Requisitos de Carteira**:
- Endereços P2WPKH para propriedade de plot
- Chave privada do endereço do plot (ou do endereço de forja enquanto uma atribuição estiver ativa)
- UTXOs confirmados para criação de transação

**Ferramentas Externas**:
- `pocx_plotter`: Gerar arquivos de plot
- `pocx_miner`: Escanear plots e submeter nonces

### Fluxo de Trabalho

#### Mineração Solo

1. **Gerar Arquivos de Plot**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. O parâmetro opcional `-x <scaling_level>` define o nível de escala do plot (padrão: 1).

2. **Iniciar Nó** com RPC habilitado:
   ```bash
   bitcoin-qt -server
   ```

3. **Configurar Minerador** em `miner_config.yaml`:
   - Em `chains:`, definir o endpoint RPC do nó (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), a autenticação por cookie (`rpc_auth` com `type: cookie` e `cookie_path` apontando para o arquivo `.cookie` no diretório de dados do nó) e `submission_mode: wallet`
   - Listar os diretórios de arquivos de plot em `plot_dirs:`

4. **Iniciar Mineração**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Monitorar**:
   - Minerador chama `get_mining_info` a cada bloco
   - Escaneia plots para melhor deadline
   - Chama `submit_nonce` quando solução encontrada
   - Nó valida e forja bloco automaticamente

#### Mineração em Pool

1. **Gerar Arquivos de Plot** (mesmo que mineração solo)

2. **Criar Atribuição de Forja**:
   - Abrir Diálogo de Atribuição de Forja
   - Selecionar endereço do plot
   - Inserir endereço de forja do pool
   - Clicar em "Send Assignment"
   - Aguardar atraso de ativação (30 blocos mainnet/testnet)

3. **Configurar Minerador**:
   - Apontar para endpoint do **pool** (não nó local)
   - Pool trata `submit_nonce` para cadeia

4. **Operação do Pool**:
   - Carteira do pool tem chaves privadas do endereço de forja
   - Pool valida submissões de mineradores
   - Pool chama `submit_nonce` para blockchain
   - Pool distribui recompensas conforme política do pool

### Recompensas Coinbase

**Sem Atribuição**:
- Coinbase paga diretamente ao endereço do proprietário do plot
- Verificar saldo no endereço do plot

**Com Atribuição**:
- Coinbase paga ao endereço de forja
- Pool recebe recompensas
- Minerador recebe parte do pool

Esse é o comportamento padrão do nó. Um pool pode pagar os participantes diretamente por meio do parâmetro `coinbase_outputs` de `submit_nonce`, e o destino da coinbase não é imposto pelo consenso.

**Cronograma de Recompensa**:
- Inicial: 10 BTCX por bloco
- Halving: A cada 1050000 blocos (~4 anos)
- Cronograma: 10 → 5 → 2.5 → 1.25 → ...

---

## Resolução de Problemas

### Problemas Comuns

#### "Cannot create transactions with watch-only wallet"

- **Causa**: A carteira carregada foi criada com chaves privadas desabilitadas
- **Solução**: Abrir ou criar uma carteira com chaves privadas habilitadas (File → Create Wallet…, deixar "Disable Private Keys" desmarcado), importar nela a chave do plot com o RPC `importdescriptors` (ex: um descritor `wpkh(<WIF>)`) e selecionar essa carteira

#### "Cannot create assignment: plot is in ... state"

- **Causa**: Plot não está no estado UNASSIGNED ou REVOKED
- **Solução**:

1. Revogar atribuição existente
2. Aguardar atraso de revogação (720 blocos mainnet/testnet, 8 blocos regtest)
3. Criar nova atribuição

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Causa**: Endereço não é P2WPKH bech32
- **Solução**:
  - Usar endereços começando com "pocx1q" (mainnet) ou "tpocx1q" (testnet)
  - Gerar novo endereço se necessário: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Causa**: Congestionamento do mempool de rede ou taxa muito baixa para relay
- **Solução**:
  - Usar o RPC `create_assignment` / `revoke_assignment` com um `fee_rate` mais alto (a taxa do diálogo é fixa)
  - Aguardar limpeza do mempool

#### "ASSIGNING - Assignment pending activation"

- **Causa**: Atraso de ativação ainda não expirou
- **Solução**:
  - Verificar status: blocos restantes até ativação
  - Aguardar período de atraso completar

#### "No coins available at the plot address"

- **Causa**: Endereço do plot não tem UTXOs confirmados
- **Solução**:

1. Enviar fundos para endereço do plot
2. Aguardar 1 confirmação
3. Tentar novamente criação de atribuição

### Passos de Depuração

1. **Verificar Status da Carteira**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Verificar Propriedade de Endereço**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Verificar: "ismine": true, "solvable": true
   ```

3. **Verificar Status de Atribuição**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Ver Transações Recentes**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Verificar Sincronização do Nó**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Verificar: blocks == headers (totalmente sincronizado)
   ```

---

## Melhores Práticas de Segurança

### Segurança do Endereço do Plot

**Gerenciamento de Chaves**:
- Armazenar chaves privadas do endereço do plot com segurança
- Transações de atribuição provam propriedade via assinatura
- Apenas proprietário do plot pode criar/revogar atribuições

**Backup**:
- Fazer backup da carteira regularmente (`backupwallet`)
- Armazenar wallet.dat em local seguro

### Delegação de Endereço de Forja

**Modelo de Segurança**:
- Endereço de forja recebe recompensas de bloco
- Endereço de forja pode assinar blocos (mineração)
- Endereço de forja **não pode** modificar ou revogar atribuição
- Proprietário do plot mantém controle total

**Casos de Uso**:
- **Delegação de Carteira Online**: Chave do plot em armazenamento frio, chave de forja em carteira online para mineração
- **Mineração em Pool**: Delegar para pool, manter propriedade do plot
- **Infraestrutura Compartilhada**: Múltiplos mineradores, um endereço de forja

### Sincronização de Tempo de Rede

**Importância**:
- Consenso PoCX requer tempo preciso
- Desvio de relógio >10s dispara aviso
- Desvio de relógio >15s impede mineração

**Solução**:
- Manter relógio do sistema sincronizado com NTP
- Monitorar: `bitcoin-cli getnetworkinfo` para avisos de offset de tempo
- Usar servidores NTP confiáveis

### Atrasos de Atribuição

**Atraso de Ativação** (30 blocos mainnet/testnet):
- Previne reatribuição rápida durante forks de cadeia
- Permite rede atingir consenso
- Não pode ser contornado

**Atraso de Revogação** (720 blocos mainnet/testnet):
- Fornece estabilidade para pools de mineração
- Previne ataques de "griefing" de atribuição
- Endereço de forja permanece ativo durante atraso

### Criptografia de Carteira

**Habilitar Criptografia**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Desbloquear para Transações**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Melhores Práticas**:
- Usar frase secreta forte (20+ caracteres)
- Não armazenar frase secreta em texto simples
- Bloquear a carteira após criar atribuições, a menos que este nó faça mineração solo: a assinatura de blocos precisa da carteira desbloqueada. Um nó de mineração solo deve permanecer desbloqueado (`walletpassphrase "your_passphrase" <seconds>` com um timeout que cubra a sessão de mineração); caso contrário, `submit_nonce` falha com "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Referências de Código

- **Diálogo de Atribuição de Forja**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Exibição de Transação**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Parsing de Transação**: `src/qt/transactionrecord.cpp`
- **Integração de Carteira**: `src/pocx/assignments/transactions.cpp`
- **RPCs de Atribuição**: `src/pocx/rpc/assignments_wallet.cpp`
- **Main da GUI**: `src/qt/bitcoingui.cpp`

---

## Referências Cruzadas

Capítulos relacionados:
- [Capítulo 3: Consenso e Mineração](3-consensus-and-mining.md) - Processo de mineração
- [Capítulo 4: Atribuições de Forja](4-forging-assignments.md) - Arquitetura de atribuição
- [Capítulo 6: Parâmetros de Rede](6-network-parameters.md) - Valores de atraso de atribuição
- [Capítulo 7: Referência RPC](7-rpc-reference.md) - Detalhes de comandos RPC

---

[← Anterior: Referência RPC](7-rpc-reference.md) | [📘 Índice](index.md)
