[← Anterior: Atribuições de Forja](4-forging-assignments.md) | [📘 Índice](index.md) | [Próximo: Parâmetros de Rede →](6-network-parameters.md)

---

# Capítulo 5: Sincronização de Tempo e Segurança

## Visão Geral

O consenso PoCX requer sincronização precisa de tempo em toda a rede. Este capítulo documenta mecanismos de segurança relacionados a tempo, tolerância a desvio de relógio e comportamento de forja defensiva.

**Mecanismos Principais**:
- Tolerância de 15 segundos para o futuro em timestamps de blocos
- Sistema de aviso de desvio de relógio de 10 segundos
- Forja defensiva (anti-manipulação de relógio)
- Integração do algoritmo Time Bending

---

## Índice

1. [Requisitos de Sincronização de Tempo](#requisitos-de-sincronização-de-tempo)
2. [Detecção e Avisos de Desvio de Relógio](#detecção-e-avisos-de-desvio-de-relógio)
3. [Mecanismo de Forja Defensiva](#mecanismo-de-forja-defensiva)
4. [Análise de Ameaças de Segurança](#análise-de-ameaças-de-segurança)
5. [Melhores Práticas para Operadores de Nós](#melhores-práticas-para-operadores-de-nós)
6. [Decisões de Design e Justificativas](#decisões-de-design-e-justificativas)

---

## Requisitos de Sincronização de Tempo

### Constantes e Parâmetros

**Configuração do Bitcoin-PoCX:**
```cpp
// src/chain.h
static constexpr int64_t MAX_FUTURE_BLOCK_TIME = 15;  // 15 segundos

// src/node/timeoffsets.h
static constexpr std::chrono::seconds WARN_THRESHOLD{10};  // 10 segundos
```

### Verificações de Validação

**Validação de Timestamp de Bloco** (`src/validation.cpp:ContextualCheckBlockHeader()`):
```cpp
// 1. Verificação de futuro: timestamp <= agora + 15 segundos
if (block.Time() > NodeClock::now() + std::chrono::seconds{MAX_FUTURE_BLOCK_TIME}) {
    return state.Invalid("time-too-new");
}

// 2. Verificação monotônica: timestamp >= timestamp do bloco anterior
if (block.nTime < pindexPrev->nTime) {
    return state.Invalid("time-too-old");
}

// 3. Verificação de deadline: tempo decorrido >= deadline
uint32_t elapsed_time = block.nTime - pindexPrev->nTime;
if (poc_time > elapsed_time) {
    return state.Invalid("bad-pocx-timing");
}
```

### Tabela de Impacto de Desvio de Relógio

| Offset de Relógio | Pode Sincronizar? | Pode Minerar? | Status de Validação | Efeito Competitivo |
|-------------------|-------------------|---------------|---------------------|-------------------|
| -30s atrasado | ❌ NÃO - Verificação de futuro falha | N/A | Nó isolado | Não pode participar |
| -14s atrasado | ✅ Sim | ✅ Sim | Forja atrasada, passa validação | Perde disputas |
| 0s perfeito | ✅ Sim | ✅ Sim | Ideal | Ideal |
| +14s adiantado | ✅ Sim | ✅ Sim | Forja antecipada, passa validação | Ganha disputas ⚠️ |
| +16s adiantado | ✅ Sim | ❌ Verificação de futuro falha | Não pode propagar blocos | Pode sincronizar, não pode minerar |

**Insight Chave**: A janela de 15 segundos é simétrica para participação (±14.9s), mas relógios rápidos fornecem vantagem competitiva injusta dentro da tolerância.

### Integração de Time Bending

O algoritmo Time Bending (detalhado no [Capítulo 3](3-consensus-and-mining.md#passo-7-cálculo-de-time-bending)) transforma deadlines brutos usando raiz cúbica:

```
time_bended_deadline = scale × (raw_deadline)^(1/3)
```

**Interação com Desvio de Relógio**:
- Soluções melhores continuam sendo forjadas primeiro (a transformação é monotônica), mas deadlines muito curtos são esticados e os longos são comprimidos
- Desvio de relógio afeta tempo de forja relativo à rede
- Forja defensiva garante competição baseada em qualidade apesar da variância de tempo

---

## Detecção e Avisos de Desvio de Relógio

### Sistema de Aviso

O Bitcoin-PoCX monitora o offset de tempo entre o nó local e os peers da rede.

**Mensagem de Aviso** (quando desvio excede 10 segundos):
> "Your computer's date and time appear to be more than 10 seconds out of sync with the network, this may lead to PoCX consensus failure. Please check your system clock." (A data e hora do seu computador parecem estar mais de 10 segundos fora de sincronia com a rede, o que pode levar a falha de consenso PoCX. Verifique o relógio do seu sistema.)

**Implementação**: `src/node/timeoffsets.cpp`

### Justificativa de Design

**Por que 10 segundos?**
- Fornece margem de segurança de 5 segundos antes do limite de tolerância de 15 segundos
- Mais rigoroso que o padrão do Bitcoin Core (10 minutos)
- Apropriado para requisitos de timing do PoC

**Abordagem Preventiva**:
- Aviso antecipado antes de falha crítica
- Permite que operadores corrijam problemas proativamente
- Reduz fragmentação de rede por falhas relacionadas a tempo

---

## Mecanismo de Forja Defensiva

### O Que É

A forja defensiva é um comportamento padrão do nó no Bitcoin-PoCX que elimina vantagens baseadas em timing na produção de blocos. Quando seu nó recebe um bloco concorrente construído sobre o mesmo bloco pai (mesma altura, mesmo tip), ele automaticamente verifica se você tem uma solução melhor. Se sim, ele imediatamente forja seu bloco, garantindo competição baseada em qualidade em vez de competição baseada em manipulação de relógio.

### O Problema

O consenso PoCX permite blocos com timestamps até 15 segundos no futuro. Esta tolerância é necessária para sincronização de rede global. No entanto, ela cria uma oportunidade para manipulação de relógio:

**Sem Forja Defensiva:**
- Minerador A: Tempo correto, qualidade 800 (melhor), espera deadline adequado
- Minerador B: Relógio rápido (+14s), qualidade 1000 (pior), forja 14 segundos antes
- Resultado: Minerador B ganha a disputa apesar de trabalho inferior de proof-of-capacity

**O Problema:** Manipulação de relógio fornece vantagem mesmo com qualidade pior, comprometendo o princípio de proof-of-capacity.

### A Solução: Defesa em Duas Camadas

#### Camada 1: Aviso de Desvio de Relógio (Preventiva)

O Bitcoin-PoCX monitora o offset de tempo entre seu nó e os peers da rede. Se seu relógio desviar mais de 10 segundos do consenso da rede, você recebe um aviso alertando para corrigir problemas de relógio antes que causem problemas.

#### Camada 2: Forja Defensiva (Reativa)

Quando outro minerador publica um bloco sobre o mesmo bloco pai em que você está minerando:

1. **Detecção**: Seu nó identifica competição na mesma altura
2. **Validação**: Extrai e valida a qualidade do bloco concorrente
3. **Comparação**: Verifica se sua qualidade é melhor
4. **Resposta**: Se melhor, rejeita localmente o bloco concorrente (`pocx-defensive-forge`, sem punição) e forja seu bloco imediatamente

**Resultado:** O restante da rede recebe ambos os blocos e escolhe o de melhor qualidade através de resolução padrão de forks.

### Como Funciona

#### Cenário: Competição na Mesma Altura

```
Tempo 150s: Minerador B (relógio +10s) forja com qualidade 1000
           → Timestamp do bloco mostra 160s (10s no futuro)

Tempo 150s: Seu nó recebe bloco do Minerador B
           → Detecta: mesma altura, qualidade 1000
           → Você tem: qualidade 800 (melhor!)
           → Ação: Rejeitar localmente o bloco do Minerador B, forjar imediatamente
           → O timestamp do bloco é avançado pelo deadline restante para que a
             verificação de deadline passe (deve permanecer dentro da tolerância de 15s)

Tempo 152s: Outros nós validam ambos os blocos
           → Ambos válidos (dentro de tolerância de 15s)
           → Qualidade 800 ganha (menor = melhor)
           → Seu bloco se torna tip da cadeia
```

#### Cenário: Reorg Genuína

```
Sua altura de mineração 100, concorrente publica bloco 99
→ Não é competição na mesma altura
→ Forja defensiva NÃO dispara
→ Tratamento normal de reorg prossegue
```

### Benefícios

**Zero Incentivo para Manipulação de Relógio**
- Relógios rápidos só ajudam se você tiver a melhor qualidade de qualquer forma
- Manipulação de relógio se torna economicamente inútil

**Competição Baseada em Qualidade Garantida**
- Força mineradores a competir em trabalho real de proof-of-capacity
- Preserva integridade do consenso PoCX

**Segurança de Rede**
- Resistente a estratégias de gaming baseadas em timing
- Nenhuma mudança de consenso necessária - comportamento puro do nó

**Totalmente Automático**
- Nenhuma configuração necessária
- Dispara apenas quando necessário
- Comportamento padrão em todos os nós Bitcoin-PoCX

### Trade-offs

**Aumento Mínimo de Taxa de Órfãos**
- Intencional - blocos de ataque são orfanados
- Ocorre apenas durante tentativas reais de manipulação de relógio
- Resultado natural de resolução de fork baseada em qualidade

**Competição Breve na Rede**
- Rede brevemente vê dois blocos concorrentes
- Resolve em segundos através de validação padrão
- Mesmo comportamento que mineração simultânea no Bitcoin

### Detalhes Técnicos

- Disparado apenas em competição na mesma altura
- Usa dados em memória (sem E/S de disco)
- Validação completa em milissegundos
- Implementação compacta em `scheduler.cpp` e `defensive_forge.cpp`
- Reutiliza infraestrutura de validação existente
- Duas aquisições curtas de mutex

---

## Análise de Ameaças de Segurança

### Ataque de Relógio Rápido (Mitigado por Forja Defensiva)

**Vetor de Ataque**:
Um minerador com relógio **+14s à frente** pode:
1. Receber blocos normalmente (os timestamps deles parecem antigos para o relógio do atacante)
2. Forjar blocos imediatamente quando deadline passa
3. Transmitir blocos que parecem 14s "antecipados" para a rede
4. **Blocos são aceitos** (dentro de tolerância de 15s)
5. **Ganha disputas** contra mineradores honestos

**Impacto Sem Forja Defensiva**:
A vantagem é limitada a 14.9 segundos (não o suficiente para pular trabalho significativo de PoC), mas fornece vantagem consistente em disputas de blocos.

**Mitigação (Forja Defensiva)**:
- Mineradores honestos detectam competição na mesma altura
- Comparam valores de qualidade
- Imediatamente forjam se qualidade é melhor
- **Resultado**: Relógio rápido só ajuda se você já tiver a melhor qualidade
- **Incentivo**: Zero - manipulação de relógio se torna economicamente inútil

### Falha de Relógio Lento (Crítica)

**Modo de Falha**:
Um relógio mais de 15 s atrasado isola o nó:
- Não pode validar blocos recebidos (verificação de futuro falha)
- Fica isolado da rede
- Não pode minerar ou sincronizar

**Mitigação**:
- Aviso forte a 10s de desvio dá margem de 5 segundos antes de falha crítica
- Operadores podem corrigir problemas de relógio proativamente
- Mensagens de erro claras guiam resolução de problemas

---

## Melhores Práticas para Operadores de Nós

### Configuração de Sincronização de Tempo

**Configuração Recomendada**:
1. **Habilitar NTP**: Use Network Time Protocol para sincronização automática
   ```bash
   # Linux (systemd-timesyncd)
   sudo timedatectl set-ntp true

   # Verificar status
   timedatectl status
   ```

2. **Verificar Precisão do Relógio**: Verifique regularmente o offset de tempo
   ```bash
   # Verificar status de sincronização NTP
   ntpq -p

   # Ou com chrony
   chronyc tracking
   ```

3. **Monitorar Avisos**: Observe avisos de desvio de relógio do Bitcoin-PoCX nos logs

### Para Mineradores

**Nenhuma Ação Necessária**:
- A forja defensiva está sempre ativa
- Opera automaticamente
- Apenas mantenha seu relógio de sistema preciso

**Melhores Práticas**:
- Use sincronização de tempo NTP
- Monitore avisos de desvio de relógio
- Resolva avisos prontamente se aparecerem

**Comportamento Esperado**:
- Rede privada ou com um único minerador: nunca dispara (sem blocos concorrentes)
- Rede pública: dispara apenas quando um bloco concorrente pior chega antes do seu deadline
- Operação transparente: A maioria dos mineradores nunca percebe

### Resolução de Problemas

**Aviso: "10 seconds out of sync"** (10 segundos fora de sincronia)
- Ação: Verificar e corrigir sincronização de relógio do sistema
- Impacto: Margem de 5 segundos antes de falha crítica
- Ferramentas: NTP, chrony, systemd-timesyncd

**Erro: "time-too-new" em blocos recebidos**
- Causa: Seu relógio está >15 segundos atrasado
- Impacto: Não pode validar blocos, nó isolado
- Correção: Sincronizar relógio do sistema imediatamente

**Erro: Não pode propagar blocos forjados**
- Causa: Seu relógio está >15 segundos adiantado
- Impacto: Blocos rejeitados pela rede
- Correção: Sincronizar relógio do sistema imediatamente

---

## Decisões de Design e Justificativas

### Por Que Tolerância de 15 Segundos?

**Justificativa**:
- 15s fornece proteção adequada enquanto previne fragmentação de rede

**Trade-offs**:
- Tolerância mais apertada = mais fragmentação de rede por desvios menores
- Tolerância mais frouxa = mais oportunidade para ataques de timing
- 15s equilibra segurança e robustez

### Por Que Aviso de 10 Segundos?

**Raciocínio**:
- Fornece margem de segurança de 5 segundos
- Mais apropriado para PoC que o padrão de 10 minutos do Bitcoin
- Permite correções proativas antes de falha crítica

### Por Que Forja Defensiva?

**Problema Resolvido**:
- Tolerância de 15 segundos permite vantagem de relógio rápido
- Consenso baseado em qualidade poderia ser comprometido por manipulação de timing

**Benefícios da Solução**:
- Defesa de custo zero (sem mudanças de consenso)
- Operação automática
- Elimina incentivo de ataque
- Preserva princípios de proof-of-capacity

### Por Que Sem Sincronização de Tempo Intra-Rede?

**Raciocínio de Segurança**:
- O ajuste de tempo baseado em peers é vulnerável a ataques Sybil no tempo percebido da rede; o Bitcoin Core o removeu
- PoCX deliberadamente evita depender de fontes de tempo internas à rede
- Relógio do sistema é mais confiável que consenso de peers
- Operadores devem sincronizar usando NTP ou fonte de tempo externa equivalente
- Nós monitoram seu próprio desvio e emitem avisos se o relógio local diverge mais de 10 segundos do offset de tempo mediano reportado pelos peers de saída (apenas aviso, o relógio nunca é ajustado)

---

## Referências de Implementação

**Arquivos Core**:
- Validação de tempo: `src/validation.cpp:ContextualCheckBlockHeader()`
- Constante de tolerância futura: `src/chain.h`
- Limiar de aviso: `src/node/timeoffsets.h`
- Monitoramento de offset de tempo: `src/node/timeoffsets.cpp`
- Forja defensiva: `src/pocx/mining/scheduler.cpp`, `src/pocx/mining/defensive_forge.cpp`

**Documentação Relacionada**:
- Algoritmo Time Bending: [Capítulo 3: Consenso e Mineração](3-consensus-and-mining.md#passo-7-cálculo-de-time-bending)
- Validação de bloco: [Capítulo 3: Validação de Bloco](3-consensus-and-mining.md#validação-de-bloco)

---

[← Anterior: Atribuições de Forja](4-forging-assignments.md) | [📘 Índice](index.md) | [Próximo: Parâmetros de Rede →](6-network-parameters.md)
