[← Anterior: Parámetros de red](6-network-parameters.md) | [📘 Tabla de contenidos](index.md) | [Siguiente: Guía de cartera →](8-wallet-guide.md)

---

# Capítulo 7: Referencia de interfaz RPC

Referencia completa para los comandos RPC de Bitcoin-PoCX, incluyendo RPCs de minería, gestión de asignaciones y RPCs de blockchain modificados.

---

## Tabla de contenidos

1. [Configuración](#configuración)
2. [RPCs de minería PoCX](#rpcs-de-minería-pocx)
3. [RPCs de asignación](#rpcs-de-asignación)
4. [RPCs de blockchain modificados](#rpcs-de-blockchain-modificados)
5. [RPCs deshabilitados y restringidos](#rpcs-deshabilitados-y-restringidos)
6. [Ejemplos de integración](#ejemplos-de-integración)
7. [Manejo de errores](#manejo-de-errores)

---

## Configuración

### RPCs de minería

`get_mining_info` está siempre disponible cuando se compila con `ENABLE_POCX=ON`; `submit_nonce` requiere además una compilación con soporte de cartera (`ENABLE_WALLET`). Se requiere la autenticación RPC estándar. `submit_nonce` solo está limitado por la cola de envíos (1000 entradas); cuando la cola está llena la llamada falla y el minero debe reintentar.

**Implementación**: `src/pocx/rpc/mining.cpp`

---

## RPCs de minería PoCX

### get_mining_info

**Categoría**: minería

**Requiere cartera**: No

**Propósito**: Devuelve los parámetros de minería actuales necesarios para que los mineros externos escaneen archivos de parcela y calculen plazos.

**Parámetros**: Ninguno

**Valores de retorno**:
```jsonc
{
  "blocks": 12344,                           // numérico, altura de bloque actual
  "currentblockweight": 4000,                // numérico, opcional (último bloque ensamblado)
  "currentblocktx": 0,                       // numérico, opcional (último bloque ensamblado)
  "pooledtx": 3,                             // numérico, transacciones en el mempool
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // nombre de la red
  "signet_challenge": "5121...",             // hex, solo signet
  "generation_signature": "abc123...",       // hex, 64 caracteres
  "base_target": 36650387592,                // numérico
  "height": 12345,                           // numérico, altura del próximo bloque
  "block_hash": "def456...",                 // hex, punta actual de la cadena
  "target_quality": 18446744073709551615,    // uint64_max (todas las soluciones aceptadas)
  "minimum_compression_level": 1,            // numérico
  "target_compression_level": 2,             // numérico
  "warnings": []                             // array de cadenas (advertencias de red y de blockchain)
}
```

**Descripción de campos**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Campos generales del nodo, como en `getmininginfo` de Bitcoin Core
- `generation_signature`: Entropía de minería determinista para esta altura de bloque
- `base_target`: Dificultad actual (mayor = más fácil)
- `height`: Altura de bloque que los mineros deben apuntar
- `block_hash`: Hash de la punta actual de la cadena (el padre del bloque que se está minando). Debe devolverse sin cambios a `submit_nonce`; un desajuste se rechaza por obsoleto
- `target_quality`: Umbral de calidad (actualmente uint64_max, sin filtrado)
- `minimum_compression_level`: Nivel de escalado mínimo aceptado
- `target_compression_level`: Nivel de escalado recomendado

**Códigos de error**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: El nodo está importando o reindexando bloques (no se produce durante la sincronización normal de la red)

**Ejemplo**:
```bash
bitcoin-cli get_mining_info
```

**Implementación**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Categoría**: minería

**Requiere cartera**: Sí (para claves privadas)

**Propósito**: Enviar una solución de minería PoCX. Valida la prueba, la pone en cola para forjado con flexión temporal y crea automáticamente el bloque en el tiempo programado.

**Parámetros**:
1. `block_hash` (cadena hex, requerido) - Hash de la punta actual de la cadena (`block_hash` de `get_mining_info`)
2. `height` (numérico, requerido) - Altura del bloque que se está minando (`height` de `get_mining_info`)
3. `generation_signature` (cadena hex, requerido) - Firma de generación (64 caracteres)
4. `base_target` (numérico, requerido) - Objetivo base para este bloque
5. `account_id` (cadena hex, requerido) - ID de cuenta (exactamente 40 caracteres hex = 20 bytes; no se acepta una dirección)
6. `seed` (cadena hex, requerido) - Semilla de parcela (64 caracteres hex = 32 bytes)
7. `nonce` (numérico, requerido) - Nonce de minería
8. `compression` (numérico, requerido) - Nivel de escalado de la parcela; debe estar dentro de `minimum_compression_level`..`target_compression_level` de `get_mining_info` (actualmente 1-2)
9. `raw_quality` (numérico, requerido) - Calidad calculada por el minero (orientativa; el nodo la recalcula)
10. `coinbase_outputs` (array, opcional) - Reparto de pagos del pool `[{"address": "...", "amount_sat": n}, ...]`; el resto (recompensa no asignada más todas las comisiones) va al firmante efectivo. Omitido = una única salida al firmante efectivo

**Valores de retorno** (éxito):
```jsonc
{
  "raw_quality": 120,       // calidad cruda de la validación de prueba
  "poc_time": 45            // tiempo de forjado con flexión temporal en segundos
}
```

No hay campo `accepted`. En caso de rechazo, el RPC **no** devuelve un objeto JSON — lanza un `JSONRPCError` (ver Códigos de error abajo).

**Pasos de validación**:
1. **Validación de formato** (fallo rápido):
   - ID de cuenta: exactamente 40 caracteres hex
   - Semilla: exactamente 64 caracteres hex
2. **Validación de contexto**:
   - El hash de bloque debe coincidir con la punta actual
   - La altura debe coincidir con la punta actual + 1
   - La firma de generación debe coincidir con la actual
   - El objetivo base debe coincidir con el actual
3. **Verificación de cartera**:
   - Determinar firmante efectivo (verificar asignaciones activas)
   - Verificar que la cartera tiene clave privada para el firmante efectivo
4. **Validación de prueba** (costosa):
   - Validar prueba PoCX con límites de compresión
   - Calcular calidad cruda
5. **Envío al planificador**:
   - Poner nonce en cola para forjado con flexión temporal
   - El bloque se creará automáticamente en forge_time

**Códigos de error** (lanzados como `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Formato inválido (account_id, seed), desajuste de altura (`"Invalid height: expected X, got Y"`), nivel de compresión fuera de [mínimo, objetivo] o entrada `coinbase_outputs` mal formada
- `RPC_VERIFY_REJECTED`: Desajuste de hash de bloque, desajuste de firma de generación, desajuste de objetivo base o validación de prueba fallida
- `RPC_INVALID_ADDRESS_OR_KEY`: Sin clave privada para el firmante efectivo, o dirección inválida en `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` fuera de rango en `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: La cartera que contiene la clave del firmante efectivo está bloqueada (desbloquéela con `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Cola de envío llena
- `RPC_INTERNAL_ERROR`: Falló al inicializar el planificador PoCX

**Códigos de error de validación de prueba** (`error_code` en el mensaje `PoCX validation failed: ...` de un error `RPC_VERIFY_REJECTED`; `-2`, `-107` y `-108` solo se producen en la validación de bloques, nunca desde `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Ejemplo**:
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
- El envío es asincrónico - RPC retorna inmediatamente, el bloque se forja después
- La flexión temporal retrasa las buenas soluciones para permitir escaneo de parcelas en toda la red
- Sistema de asignación: si la parcela está asignada, la cartera debe tener la clave de la dirección de forjado
- Los límites de compresión se ajustan dinámicamente según la altura del bloque

**Implementación**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## RPCs de asignación

### get_assignment

**Categoría**: minería

**Requiere cartera**: No

**Propósito**: Consultar el estado de asignación de forjado para una dirección de parcela. Solo lectura, no requiere cartera.

**Parámetros**:
1. `plot_address` (cadena, requerido) - Dirección de parcela (formato bech32 P2WPKH)
2. `height` (numérico, opcional) - Altura de bloque a consultar (predeterminado: punta actual)

**Valores de retorno** (sin asignación):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Valores de retorno** (asignación activa):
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

**Valores de retorno** (revocando):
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

**Valores de retorno** (operación pendiente en el mempool, añadida a cualquiera de los anteriores):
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

`pending` aparece solo cuando no se indica `height` y el mempool contiene una asignación o revocación sin confirmar para la parcela. `type` es `"assignment"` o `"revocation"`; `forging_address` solo está presente para una asignación. Todos los demás campos siguen siendo la vista confirmada.

**Estados de asignación**:
- `UNASSIGNED`: No existe asignación
- `ASSIGNING`: Tx de asignación confirmada, retardo de activación en progreso
- `ASSIGNED`: Asignación activa, derechos de forjado delegados
- `REVOKING`: Tx de revocación confirmada, aún activa hasta que expire el retardo
- `REVOKED`: Revocación completa, derechos de forjado devueltos al propietario de parcela

**Códigos de error**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Dirección inválida o no es P2WPKH (bech32)

**Ejemplo**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementación**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Categoría**: cartera

**Requiere cartera**: Sí (debe estar cargada y desbloqueada)

**Propósito**: Crear transacción de asignación de forjado para delegar derechos de forjado a otra dirección (por ejemplo, pool de minería).

**Parámetros**:
1. `plot_address` (cadena, requerido) - Dirección del propietario de parcela (debe poseer clave privada, P2WPKH bech32)
2. `forging_address` (cadena, requerido) - Dirección a la que asignar derechos de forjado (P2WPKH bech32)
3. `fee_rate` (numérico, opcional) - Tasa de comisión en BTCX/kvB (predeterminado: `0` → estimación de comisión mínima estándar de la cartera; el valor predeterminado de 10× minRelayFee solo se aplica al diálogo de la GUI Qt, no a este RPC)

**Valores de retorno**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Requisitos**:
- Cartera cargada y desbloqueada
- Clave privada para plot_address en la cartera
- Ambas direcciones deben ser P2WPKH (formato bech32: pocx1q... mainnet, tpocx1q... testnet)
- La dirección de parcela debe tener UTXOs confirmados (demuestra propiedad)
- La parcela debe estar UNASSIGNED o REVOKED (una parcela ASSIGNING, ASSIGNED o REVOKING se rechaza; revoque primero y espere el retardo de revocación)

**Estructura de transacción**:
- Entrada: UTXO de la dirección de parcela (demuestra propiedad)
- Salida: script OP_RETURN (46 bytes) = opcode `OP_RETURN` + longitud de push de 1 byte + carga de datos de 44 bytes (marcador `POCX` 4 + plot_address 20 + forging_address 20)
- Salida: Cambio devuelto a la cartera

**Activación**:
- La asignación se convierte en ASSIGNING en la confirmación
- Se convierte en ASSIGNED después de `nForgingAssignmentDelay` bloques
- El retardo previene reasignación rápida durante bifurcaciones de cadena

**Códigos de error**:
- `RPC_WALLET_NOT_FOUND`: No hay cartera disponible
- `RPC_WALLET_UNLOCK_NEEDED`: Cartera encriptada y bloqueada
- `RPC_WALLET_ERROR`: Creación de transacción fallida (dirección no P2WPKH, sin monedas en la dirección de parcela, fondos insuficientes, estimación de comisión, firma)
- `RPC_TRANSACTION_REJECTED`: El mempool local rechazó la transacción (p. ej. `plot-not-available-for-assignment`, `assignment-conflict`); la cartera la abandona, de modo que la moneda de la parcela vuelve a ser gastable

Con `-walletbroadcast=0` la transacción solo se registra en la cartera, no se envía, y no se realiza ninguna comprobación de mempool.

**Ejemplo**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementación**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Categoría**: cartera

**Requiere cartera**: Sí (debe estar cargada y desbloqueada)

**Propósito**: Revocar asignación de forjado existente, devolviendo los derechos de forjado al propietario de parcela.

**Parámetros**:
1. `plot_address` (cadena, requerido) - Dirección de parcela (debe poseer clave privada, P2WPKH bech32)
2. `fee_rate` (numérico, opcional) - Tasa de comisión en BTCX/kvB (predeterminado: `0` → estimación de comisión mínima estándar de la cartera; el valor predeterminado de 10× minRelayFee solo se aplica al diálogo de la GUI Qt, no a este RPC)

**Valores de retorno**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Requisitos**:
- Cartera cargada y desbloqueada
- Clave privada para plot_address en la cartera
- La dirección de parcela debe ser P2WPKH (formato bech32)
- La dirección de parcela debe tener UTXOs confirmados

**Estructura de transacción**:
- Entrada: UTXO de la dirección de parcela (demuestra propiedad)
- Salida: script OP_RETURN (26 bytes) = opcode `OP_RETURN` + longitud de push de 1 byte + carga de datos de 24 bytes (marcador `XCOP` 4 + plot_address 20)
- Salida: Cambio devuelto a la cartera

**Efecto**:
- El estado transiciona a REVOKING una vez que la revocación se confirma (hasta entonces `get_assignment` la muestra como `pending`)
- La dirección de forjado aún puede forjar durante el período de retardo
- Se convierte en REVOKED después de `nForgingRevocationDelay` bloques
- El propietario de parcela puede forjar después de que la revocación sea efectiva
- Puede crear nueva asignación después de que la revocación se complete

**Códigos de error**:
- `RPC_WALLET_NOT_FOUND`: No hay cartera disponible
- `RPC_WALLET_UNLOCK_NEEDED`: Cartera encriptada y bloqueada
- `RPC_WALLET_ERROR`: Creación de transacción fallida (dirección no P2WPKH, sin monedas en la dirección de parcela, fondos insuficientes, estimación de comisión, firma)
- `RPC_TRANSACTION_REJECTED`: El mempool local rechazó la transacción (p. ej. `cannot-revoke-inactive`, `revocation-conflict`); la cartera la abandona, de modo que la moneda de la parcela vuelve a ser gastable

Con `-walletbroadcast=0` la transacción solo se registra en la cartera, no se envía, y no se realiza ninguna comprobación de mempool.

**Ejemplo**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Notas**:
- Solo se puede revocar una parcela ASSIGNED; en cualquier otro estado la llamada falla con `RPC_TRANSACTION_REJECTED` y la transacción se abandona
- No puede cancelar la revocación una vez enviada

**Implementación**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## RPCs de blockchain modificados

### getdifficulty

**Modificaciones PoCX**:
- **Cálculo**: `reference_base_target / current_base_target`
- **Referencia**: Capacidad de red de 1 TiB (base_target = 36650387592)
- **Interpretación**: Capacidad de almacenamiento estimada de la red en TiB
  - Ejemplo: `1.0` = ~1 TiB
  - Ejemplo: `1024.0` = ~1 PiB
- **Diferencia con PoW**: Representa capacidad, no poder de hash

**Ejemplo**:
```bash
bitcoin-cli getdifficulty
# Retorna: 2048.5 (red ~2 PiB)
```

**Implementación**: `src/rpc/blockchain.cpp`

---

### getblockheader

**Campos añadidos por PoCX**:
- `time_since_last_block` (numérico) - Segundos desde el bloque anterior (añadido junto a mediantime)
- `poc_time` (numérico) - Tiempo de forjado con flexión temporal en segundos
- `base_target` (numérico) - Objetivo base de dificultad PoCX
- `generation_signature` (cadena hex) - Firma de generación
- `pocx_proof` (objeto):
  - `account_id` (cadena) - Cuenta de parcela como dirección bech32
  - `seed` (cadena hex) - Semilla de parcela (32 bytes)
  - `nonce` (numérico) - Nonce de minería
  - `compression` (numérico) - Nivel de escalado usado
  - `quality` (numérico) - Valor de calidad declarado
- `pubkey` (cadena hex) - Clave pública del firmante del bloque (33 bytes)
- `signer_address` (cadena, opcional) - Dirección del firmante del bloque (solo presente si pubkey es válida)
- `signature` (cadena hex) - Firma del bloque (65 bytes)

**Campos eliminados por PoCX**:
- `nonce`, `bits`, `target` - Eliminados (específicos de PoW; `mediantime` se conserva)

**Ejemplo**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementación**: `src/rpc/blockchain.cpp`

---

### getblock

**Modificaciones PoCX**: Igual que getblockheader, más datos completos de transacción

**Ejemplo**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verboso con detalles de tx
```

**Implementación**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**Campos añadidos por PoCX**:
- `base_target` (numérico) - Objetivo base actual
- `generation_signature` (cadena hex) - Firma de generación actual

**Campos modificados por PoCX**:
- `difficulty` - Usa cálculo PoCX (basado en capacidad)

**Campos eliminados por PoCX**:
- `bits`, `target` - Eliminados (específicos de PoW; `mediantime` se conserva)

**Ejemplo**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementación**: `src/rpc/blockchain.cpp`

---

### getchainstates

**Campos añadidos por PoCX** (por chainstate):
- `base_target` (numérico) - Objetivo base de dificultad PoCX
- `generation_signature` (cadena hex) - Firma de generación PoCX

**Campos eliminados por PoCX**:
- `bits`, `target` - Eliminados (específicos de PoW)

**Implementación**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**Campos añadidos por PoCX**:
- `pocx_type` (cadena, opcional) - `assignment` o `revocation` si la transacción lleva un marcador OP_RETURN de PoCX; ausente en caso contrario

**Implementación**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**Campos añadidos por PoCX**:
- `generation_signature` (cadena hex) - Para minería en pool
- `base_target` (numérico) - Para minería en pool

**Campos eliminados por PoCX**:
- `target` - Eliminado (reemplazado por `base_target`)
- `noncerange` - Eliminado (específico de PoW)
- `bits` - Eliminado (específico de PoW)

**Notas**:
- Aún incluye datos completos de transacción para construcción de bloques
- Usado por servidores de pool para minería coordinada

**Ejemplo**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementación**: `src/rpc/mining.cpp`

---

### submitblock

**Modificaciones PoCX**:
- Si el bloque enviado no lleva firma, el nodo lo firma en el sitio con la clave de cartera del firmante efectivo (la cartera que contiene esa clave debe estar cargada y desbloqueada)
- Un bloque que ya está firmado se procesa tal cual
- Se lanza `RPC_INVALID_ADDRESS_OR_KEY` si el bloque no puede firmarse

**Implementación**: `src/rpc/mining.cpp`

---

## RPCs deshabilitados y restringidos

Los siguientes RPCs específicos de PoW están deshabilitados o restringidos en modo PoCX:

### getnetworkhashps
- **Razón**: Tasa de hash no aplicable a Prueba de Capacidad
- **Alternativa**: Use `getdifficulty` para estimación de capacidad de red

### getmininginfo
- **Razón**: Devuelve información específica de PoW
- **Alternativa**: Use `get_mining_info` (específico de PoCX)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Estado**: Disponibles como comandos ocultos (`generatetoaddress`, `generatetodescriptor`, `generateblock` funcionales en regtest para pruebas; `generate` es un stub que siempre devuelve `RPC_METHOD_NOT_FOUND`, como en Bitcoin Core)
- **Nota**: En regtest estos comandos forjan bloques con una prueba sintética determinista firmada por la cuenta de regtest integrada; no intervienen archivos de parcela ni cartera. Con mocktime establecido (`-mocktime` / `setmocktime`) el reloj se adelanta hasta el tiempo de forjado; de lo contrario la llamada falla con "block not yet forgeable" (el bloque aún no puede forjarse) hasta que haya transcurrido el plazo. Véase [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Producción**: Use plotter externo + minero + `submit_nonce`

**Implementación**: `src/rpc/mining.cpp`

---

## Ejemplos de integración

### Integración de minero externo

**Bucle básico de minería**:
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

# Bucle de minería
while True:
    # 1. Obtener parámetros de minería
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Escanear archivos de parcela (implementación externa)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Enviar mejor solución (rpc_call lanza RuntimeError en caso de rechazo)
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

    # 4. Esperar siguiente bloque
    time.sleep(10)  # Intervalo de sondeo
```

---

### Patrón de integración de pool

**Flujo de trabajo del servidor de pool**:
1. Los mineros crean asignaciones de forjado a la dirección del pool
2. El pool ejecuta cartera con claves de dirección de forjado
3. El pool llama a `get_mining_info` y distribuye a los mineros
4. Los mineros envían soluciones a través del pool (no directamente a la cadena)
5. El pool valida y llama a `submit_nonce` con las claves del pool
6. El pool distribuye recompensas según la política del pool

**Gestión de asignaciones**:
```bash
# El minero crea asignación (desde la cartera del minero)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Esperar activación (30 bloques en mainnet)

# El pool verifica estado de asignación
bitcoin-cli get_assignment "pocx1qminer_plot..."

# El pool ahora puede enviar nonces para esta parcela
# (la cartera del pool debe tener la clave privada de pocx1qpool...)
```

---

### Consultas de explorador de bloques

**Consultando datos de bloque PoCX**:
```bash
# Obtener último bloque
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Obtener detalles del bloque con prueba PoCX
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Extraer campos específicos de PoCX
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

**Detectando transacciones de asignación**:
```bash
# Escanear transacción por OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Verificar marcador de asignación (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Manejo de errores

### Patrones de error comunes

**Desajuste de altura** (lanzado `RPC_INVALID_PARAMETER`, código -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Solución**: Volver a obtener info de minería, la cadena avanzó

**Desajuste de firma de generación** (lanzado `RPC_VERIFY_REJECTED`, código -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Solución**: Volver a obtener info de minería, llegó nuevo bloque

**Sin clave privada**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Solución**: Importar clave para la dirección de parcela o forjado

**Activación de asignación pendiente**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Solución**: Esperar a que expire el retardo de activación

---

## Referencias de código

- **RPCs de minería**: `src/pocx/rpc/mining.cpp`
- **RPCs de asignación**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **RPCs de blockchain**: `src/rpc/blockchain.cpp`
- **Validación de prueba**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Estado de asignación**: `src/pocx/assignments/assignment_state.cpp`
- **Creación de transacción**: `src/pocx/assignments/transactions.cpp`

---

## Referencias cruzadas

Capítulos relacionados:
- [Capítulo 3: Consenso y minería](3-consensus-and-mining.md) - Detalles del proceso de minería
- [Capítulo 4: Asignaciones de forjado](4-forging-assignments.md) - Arquitectura del sistema de asignación
- [Capítulo 6: Parámetros de red](6-network-parameters.md) - Valores de retardo de asignación
- [Capítulo 8: Guía de cartera](8-wallet-guide.md) - GUI para gestión de asignaciones

---

[← Anterior: Parámetros de red](6-network-parameters.md) | [📘 Tabla de contenidos](index.md) | [Siguiente: Guía de cartera →](8-wallet-guide.md)
