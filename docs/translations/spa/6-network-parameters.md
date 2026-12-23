[← Anterior: Sincronización temporal](5-timing-security.md) | [📘 Tabla de contenidos](index.md) | [Siguiente: Referencia RPC →](7-rpc-reference.md)

---

# Capítulo 6: Parámetros de red y configuración

Referencia completa para la configuración de red de Bitcoin-PoCX en todos los tipos de red.

---

## Tabla de contenidos

1. [Parámetros del bloque génesis](#parámetros-del-bloque-génesis)
2. [Configuración de chainparams](#configuración-de-chainparams)
3. [Parámetros de consenso](#parámetros-de-consenso)
4. [Coinbase y recompensas de bloque](#coinbase-y-recompensas-de-bloque)
5. [Escalado dinámico](#escalado-dinámico)
6. [Configuración de red](#configuración-de-red)
7. [Configuración del protocolo P2P](#configuración-del-protocolo-p2p)
8. [Estructura del directorio de datos](#estructura-del-directorio-de-datos)

---

## Parámetros del bloque génesis

### Cálculo del objetivo base

**Fórmula**: `genesis_base_target = 2^42 / block_time_seconds`

**Justificación**:
- Cada nonce representa 256 KiB (64 bytes × 4096 scoops)
- 1 TiB = 2^22 nonces (suposición de capacidad inicial de red)
- Calidad mínima esperada para n nonces ≈ 2^64 / n
- Para 1 TiB: E(calidad) = 2^64 / 2^22 = 2^42
- Por lo tanto: base_target = 2^42 / block_time

**Valores calculados**:
- Mainnet/Testnet/Signet (120s): `36650387592`
- Regtest (120s): Usa modo de calibración de baja capacidad (base_power 2^58)

### Mensaje del génesis

Cada red tiene su propio mensaje del génesis. Consulte `src/kernel/chainparams.cpp` para más detalles.

---

## Configuración de chainparams

### Parámetros de Mainnet

**Identidad de red**:
- **Bytes mágicos**: `0xa7 0x3c 0x91 0x5e`
- **Puerto predeterminado**: `8338`
- **HRP Bech32**: `pocx`

**Prefijos de dirección** (Base58):
- PUBKEY_ADDRESS: `85` (direcciones comienzan con 'b')
- SCRIPT_ADDRESS: `90` (direcciones comienzan con 'd')
- SECRET_KEY: `128`

**Temporización de bloques**:
- **Objetivo de tiempo de bloque**: `120` segundos (2 minutos)
- **Intervalo objetivo**: `1209600` segundos (14 días)
- **MAX_FUTURE_BLOCK_TIME**: `15` segundos

**Recompensas de bloque**:
- **Subsidio inicial**: `10 BTCX`
- **Intervalo de halving**: `1050000` bloques (~4 años)
- **Conteo de halvings**: el subsidio llega a cero en el halving 30 (1 satoshi durante el halving 29)

**Ajuste de dificultad**:
- **Ventana móvil**: `24` bloques
- **Ajuste**: Cada bloque
- **Algoritmo**: Promedio móvil ponderado (estilo Burstcoin, límite de ±20% por bloque)

**Retardos de asignación**:
- **Activación**: `30` bloques (~1 hora)
- **Revocación**: `720` bloques (~24 horas)

### Parámetros de Testnet

**Identidad de red**:
- **Bytes mágicos**: `0x6d 0xf2 0x48 0xb4`
- **Puerto predeterminado**: `18338`
- **HRP Bech32**: `tpocx`

**Prefijos de dirección** (Base58):
- PUBKEY_ADDRESS: `127`
- SCRIPT_ADDRESS: `132`
- SECRET_KEY: `239`

**Temporización de bloques**:
- **Objetivo de tiempo de bloque**: `120` segundos
- **MAX_FUTURE_BLOCK_TIME**: `15` segundos
- **Permitir dificultad mínima**: `true`

**Recompensas de bloque**:
- **Subsidio inicial**: `10 BTCX`
- **Intervalo de halving**: `1050000` bloques

**Ajuste de dificultad**:
- **Ventana móvil**: `24` bloques

**Retardos de asignación**:
- **Activación**: `30` bloques (~1 hora)
- **Revocación**: `720` bloques (~24 horas)

### Parámetros de Regtest

**Identidad de red**:
- **Bytes mágicos**: `0xfa 0xbf 0xb5 0xda`
- **Puerto predeterminado**: `18444`
- **HRP Bech32**: `rpocx`

**Prefijos de dirección** (compatibles con Bitcoin):
- PUBKEY_ADDRESS: `111`
- SCRIPT_ADDRESS: `196`
- SECRET_KEY: `239`

**Temporización de bloques**:
- **Objetivo de tiempo de bloque**: `120` segundos (minería bajo demanda mediante `generatetoaddress` en regtest)
- **Intervalo objetivo**: `86400` segundos (1 día)
- **MAX_FUTURE_BLOCK_TIME**: `15` segundos

**Recompensas de bloque**:
- **Subsidio inicial**: `10 BTCX`
- **Intervalo de halving**: `500` bloques

**Ajuste de dificultad**:
- **Ventana móvil**: `24` bloques
- **Permitir dificultad mínima**: `true`
- **Sin reajuste**: `true`
- **Calibración de baja capacidad**: `true` (usa calibración de 64 nonces ≈ 16 MiB en lugar de 1 TiB)

**Retardos de asignación**:
- **Activación**: `4` bloques (~8 minutos con espaciado de 120s)
- **Revocación**: `8` bloques (~16 minutos con espaciado de 120s)

### Parámetros de Signet

**Identidad de red**:
- **Bytes mágicos**: Primeros 4 bytes de SHA256d(signet_challenge)
- **Puerto predeterminado**: `38333`
- **HRP Bech32**: `tpocx`

**Temporización de bloques**:
- **Objetivo de tiempo de bloque**: `120` segundos
- **MAX_FUTURE_BLOCK_TIME**: `15` segundos

**Recompensas de bloque**:
- **Subsidio inicial**: `10 BTCX`
- **Intervalo de halving**: `1050000` bloques

**Ajuste de dificultad**:
- **Ventana móvil**: `24` bloques

---

## Parámetros de consenso

### Parámetros de temporización

**MAX_FUTURE_BLOCK_TIME**: `15` segundos
- Específico de PoCX (Bitcoin usa 2 horas)
- Justificación: La temporización PoC requiere validación casi en tiempo real
- Los bloques más de 15s en el futuro son rechazados

**Advertencia de desfase temporal**: `10` segundos
- Los operadores son advertidos cuando el reloj del nodo se desvía >10s del tiempo de la red
- Sin aplicación, solo informativo

**Objetivos de tiempo de bloque**:
- Todas las redes: `120` segundos

**TIMESTAMP_WINDOW**: `15` segundos (igual a MAX_FUTURE_BLOCK_TIME)

**Implementación**: `src/chain.h`, `src/validation.cpp`

### Parámetros de ajuste de dificultad

**Tamaño de ventana móvil**: `24` bloques (todas las redes)
- Promedio móvil ponderado de objetivos base recientes (estilo Burstcoin), escalado por el intervalo de tiempo medido de la ventana
- Ajuste en cada bloque
- Responde a cambios de capacidad

**Implementación**: `src/consensus/params.h`, `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()`

### Parámetros del sistema de asignación

**nForgingAssignmentDelay** (retardo de activación):
- Mainnet: `30` bloques (~1 hora)
- Testnet: `30` bloques (~1 hora)
- Regtest: `4` bloques (~8 minutos con espaciado de 120s)

**nForgingRevocationDelay** (retardo de revocación):
- Mainnet: `720` bloques (~24 horas)
- Testnet: `720` bloques (~24 horas)
- Regtest: `8` bloques (~16 minutos con espaciado de 120s)

**Justificación**:
- El retardo de activación previene reasignación rápida durante carreras de bloques
- El retardo de revocación proporciona estabilidad y previene abuso

**Implementación**: `src/consensus/params.h`

---

## Coinbase y recompensas de bloque

### Calendario de subsidio de bloque

**Subsidio inicial**: `10 BTCX` (todas las redes)

**Calendario de halving**:
- Cada `1050000` bloques (mainnet/testnet)
- Cada `500` bloques (regtest)
- El subsidio llega a cero en el halving 30 (bloque 31500000 en mainnet/testnet)

**Progresión de halving**:
```
Halving 0: 10.00000000 BTCX (bloques 0 - 1049999)
Halving 1:  5.00000000 BTCX (bloques 1050000 - 2099999)
Halving 2:  2.50000000 BTCX (bloques 2100000 - 3149999)
Halving 3:  1.25000000 BTCX (bloques 3150000 - 4199999)
...
```

**Suministro total**: ~21 millones de BTCX (igual que Bitcoin)

### Reglas de salida de coinbase

**Destino de pago**:
- **Sin asignación**: Coinbase paga a la dirección de parcela (proof.account_id)
- **Con asignación**: Coinbase paga a la dirección de forjado (firmante efectivo)

**Formato de salida**: P2WPKH por defecto
- Por defecto: una salida P2WPKH (SegWit v0 bech32) al firmante efectivo
- Reparto opcional `coinbase_outputs` (véase `submit_nonce`): primero se pagan las salidas indicadas, el resto va al firmante efectivo
- No se impone por consenso: la validación de bloques no comprueba el destino de la coinbase

**Resolución de asignación**:
```cpp
effective_signer = GetEffectiveSigner(plot_address, height, view.GetForgingAssignment(plot_address, height));
coinbase_script = P2WPKH(effective_signer);
```

**Implementación**: `src/pocx/mining/block_builder.cpp:BuildBlock()`

---

## Escalado dinámico

### Límites de escalado

**Propósito**: Aumentar la dificultad de generación de parcelas a medida que la red madura para prevenir inflación de capacidad

**Estructura**:
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Nivel mínimo aceptado
    uint32_t nPoCXTargetCompression;  // Nivel recomendado
};
```

**Relación**: `target = min + 1` (siempre un nivel por encima del mínimo)

### Calendario de incremento de escalado

Los niveles de escalado aumentan según un **calendario con espaciado exponencial** basado en intervalos de halving:

| Período | Altura de bloque | Halvings | Mín | Objetivo |
|---------|------------------|----------|-----|----------|
| Años 0-4 | 0 a 1049999 | 0 | X1 | X2 |
| Años 4-12 | 1050000 a 3149999 | 1-2 | X2 | X3 |
| Años 12-28 | 3150000 a 7349999 | 3-6 | X3 | X4 |
| Años 28-60 | 7350000 a 15749999 | 7-14 | X4 | X5 |
| Años 60-124 | 15750000 a 32549999 | 15-30 | X5 | X6 |
| Años 124+ | 32550000+ | 31+ | X6 | X7 |

**Alturas clave** (años → halvings → bloques):
- Año 4: Halving 1 en bloque 1050000
- Año 12: Halving 3 en bloque 3150000
- Año 28: Halving 7 en bloque 7350000
- Año 60: Halving 15 en bloque 15750000
- Año 124: Halving 31 en bloque 32550000

### Dificultad del nivel de escalado

**Escalado de PoW**:
- Nivel de escalado X0: Línea base POC2 (teórico)
- Nivel de escalado X1: Línea base XOR-transposición
- Nivel de escalado Xn: 2^(n-1) × trabajo X1 incrustado
- Cada nivel duplica el trabajo de generación de parcela

**Alineación económica**:
- Las recompensas de bloque se reducen a la mitad → la dificultad de generación de parcela aumenta
- Mantiene margen de seguridad: costo de creación de parcela > costo de consulta
- Previene inflación de capacidad por mejoras de hardware

### Validación de parcelas

**Reglas de validación**:
- Rango aceptado: mínimo ≤ nivel de escalado ≤ objetivo
- Todo lo que quede fuera de ese rango se rechaza (`bad-pocx-compression`)

**Obtención de límites**:
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
```

**Implementación**: `src/pocx/consensus/params.h:GetPoCXCompressionBounds()`, `src/pocx/consensus/params.cpp`

---

## Configuración de red

### Nodos semilla y semillas DNS

**Estado**: Activo (mainnet activa desde el 3 de mayo de 2026)

**Semillas DNS de mainnet**:
- `seeds.bitcoin-pocx.org`
- `bitcoin-pocx.bootseed.net`

**Semillas DNS de testnet**:
- `testnet.seeds.bitcoin-pocx.org`

**Configuración**:
- Semillas fijas incluidas en `src/pocx/pocx_seeds.h` (formato BIP155)
- También se admiten conexiones manuales de pares vía `-addnode`

**Implementación**: `src/kernel/chainparams.cpp`

### Puntos de control

**Puntos de control**: Ninguno (la base Bitcoin Core v31 no tiene mecanismo de puntos de control)

**Trabajo mínimo de cadena / Assume-Valid**: `nMinimumChainWork` y `defaultAssumeValid` no están establecidos actualmente (cero) en mainnet y testnet

---

## Configuración del protocolo P2P

### Versión del protocolo

**Base**: Protocolo Bitcoin Core v31.3
- **Versión del protocolo**: Heredada de Bitcoin Core
- **Bits de servicio**: Servicios estándar de Bitcoin
- **Tipos de mensaje**: Mensajes P2P estándar de Bitcoin

**Extensiones PoCX**:
- Los encabezados de bloque incluyen campos específicos de PoCX
- Los mensajes de bloque incluyen datos de prueba PoCX
- Las reglas de validación aplican el consenso PoCX

**Compatibilidad**: Los nodos PoCX son incompatibles con los nodos Bitcoin PoW (consenso diferente)

**Implementación**: `src/protocol.h`, `src/net_processing.cpp`

---

## Estructura del directorio de datos

### Directorio predeterminado

**Ubicación**: `.bitcoin-pocx/` (separado de Bitcoin Core)
- Linux: `~/.bitcoin-pocx/`
- macOS: `~/Library/Application Support/Bitcoin-PocX/`
- Windows: `%LOCALAPPDATA%\Bitcoin-PocX\` (se usa `%APPDATA%\Bitcoin-PocX\` si ya existe)

### Contenido del directorio

```
.bitcoin-pocx/
├── blocks/              # Datos de bloques
│   ├── blk*.dat        # Archivos de bloques
│   ├── rev*.dat        # Datos de deshacer
│   └── index/          # Índice de bloques (LevelDB)
├── chainstate/         # Conjunto UTXO + asignaciones de forjado (LevelDB)
├── wallets/            # Archivos de cartera
│   └── wallet.dat      # Cartera predeterminada
├── bitcoin.conf        # Archivo de configuración
├── debug.log           # Registro de depuración
├── peers.dat           # Direcciones de pares
├── mempool.dat         # Persistencia del mempool
└── banlist.dat         # Pares baneados
```

### Diferencias clave con Bitcoin

**Base de datos chainstate**:
- Estándar: Conjunto UTXO
- **Adición PoCX**: Estado de asignación de forjado
- Actualizaciones atómicas: UTXO + asignaciones actualizados juntos
- Datos de deshacer seguros ante reorganizaciones para asignaciones

**Archivos de bloques**:
- Formato de bloque estándar de Bitcoin
- **Adición PoCX**: Extendido con campos de prueba PoCX (account_id, seed, nonce, compression, quality, signature, pubkey)

### Ejemplo de archivo de configuración

**bitcoin.conf**:
```ini
# Selección de red
#testnet=1
#regtest=1

# Configuración RPC
server=1
rpcuser=yourusername
rpcpassword=yourpassword
rpcallowip=127.0.0.1
rpcport=8332

# Configuración de conexión
listen=1
port=8338
maxconnections=125
```

---

## Referencias de código

- **Chainparams**: `src/kernel/chainparams.cpp`
- **Parámetros de consenso**: `src/consensus/params.h`
- **Límites de compresión**: `src/pocx/consensus/params.h`, `src/pocx/consensus/params.cpp`
- **Cálculo de objetivo base del génesis**: `src/pocx/consensus/params.cpp`
- **Lógica de pago de coinbase**: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- **Almacenamiento de estado de asignación**: `src/coins.h`, `src/coins.cpp` (extensiones de CCoinsViewCache)

---

## Referencias cruzadas

Capítulos relacionados:
- [Capítulo 2: Formato de parcelas](2-plot-format.md) - Niveles de escalado en generación de parcelas
- [Capítulo 3: Consenso y minería](3-consensus-and-mining.md) - Validación de escalado, sistema de asignación
- [Capítulo 4: Asignaciones de forjado](4-forging-assignments.md) - Parámetros de retardo de asignación
- [Capítulo 5: Seguridad temporal](5-timing-security.md) - Justificación de MAX_FUTURE_BLOCK_TIME

---

[← Anterior: Sincronización temporal](5-timing-security.md) | [📘 Tabla de contenidos](index.md) | [Siguiente: Referencia RPC →](7-rpc-reference.md)
