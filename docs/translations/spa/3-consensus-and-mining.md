[← Anterior: Formato de parcelas](2-plot-format.md) | [📘 Tabla de contenidos](index.md) | [Siguiente: Asignaciones de forjado →](4-forging-assignments.md)

---

# Capítulo 3: Proceso de consenso y minería de Bitcoin-PoCX

Especificación técnica completa del mecanismo de consenso y proceso de minería PoCX (Prueba de Capacidad de Nueva Generación) integrado en Bitcoin Core.

---

## Tabla de contenidos

1. [Panorama general](#panorama-general)
2. [Arquitectura de consenso](#arquitectura-de-consenso)
3. [Proceso de minería](#proceso-de-minería)
4. [Validación de bloques](#validación-de-bloques)
5. [Sistema de asignaciones](#sistema-de-asignaciones)
6. [Propagación en la red](#propagación-en-la-red)
7. [Detalles técnicos](#detalles-técnicos)
8. [Apéndice: Especificaciones de algoritmos](#apéndice-especificaciones-de-algoritmos)

---

## Panorama general

Bitcoin-PoCX implementa un mecanismo de consenso de Prueba de Capacidad puro como reemplazo completo de la Prueba de Trabajo de Bitcoin. Esta es una nueva cadena sin requisitos de compatibilidad retroactiva.

**Propiedades clave:**
- **Eficiente energéticamente:** La minería usa archivos de parcela pregenerados en lugar de hashing computacional
- **Plazos con flexión temporal:** Transformación de distribución (exponencial→Weibull, parámetro de forma k=3) reduce la varianza del tiempo de bloque manteniendo el promedio de 120 segundos
- **Soporte de asignaciones:** Los propietarios de parcelas pueden delegar derechos de forjado a otras direcciones
- **Integración nativa en C++:** Algoritmos criptográficos implementados en C++ para validación de consenso

**Flujo de minería:**
```
Minero externo → get_mining_info → Calcular nonce → submit_nonce →
Cola de forjado → Espera de plazo → Forjado de bloque → Propagación en red →
Validación de bloque → Extensión de cadena
```

---

## Arquitectura de consenso

### Estructura de bloque

Los bloques PoCX extienden la estructura de bloque de Bitcoin con campos de consenso adicionales:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Semilla de parcela (32 bytes)
    std::array<uint8_t, 20> account_id;       // Dirección de parcela (hash160 de 20 bytes)
    uint32_t compression;                     // Nivel de escalado; debe estar dentro de [mín, objetivo] para la altura del bloque (1-2 hoy, 7 como máximo)
    uint64_t nonce;                           // Nonce de minería (64 bits)
    uint64_t quality;                         // Calidad declarada (salida de hash PoC)
};

class CBlockHeader {
    // Campos estándar de Bitcoin
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Campos de consenso PoCX (reemplazan nBits y nNonce)
    int nHeight;                              // Altura de bloque (validación sin contexto)
    uint256 generationSignature;              // Firma de generación (entropía de minería)
    uint64_t nBaseTarget;                     // Parámetro de dificultad (dificultad inversa)
    PoCXProof pocxProof;                      // Prueba de minería

    // Campos de firma de bloque
    std::array<uint8_t, 33> vchPubKey;        // Clave pública comprimida (33 bytes)
    std::array<uint8_t, 65> vchSignature;     // Firma compacta (65 bytes)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transacciones
};
```

**Nota:** La firma (`vchSignature`) se excluye del cálculo del hash del bloque para prevenir maleabilidad.

**Implementación:** `src/primitives/block.h`

### Firma de generación

La firma de generación crea entropía de minería y previene ataques de precomputación.

**Cálculo:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Bloque génesis:** Usa una firma de generación inicial codificada

**Implementación:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (llamado desde `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Objetivo base (dificultad)

El objetivo base es el inverso de la dificultad - valores más altos significan minería más fácil.

**Algoritmo de ajuste:**
- Objetivo de tiempo de bloque: 120 segundos (todas las redes)
- Intervalo de ajuste: Cada bloque
- Usa promedio móvil de objetivos base recientes
- Limitado para prevenir oscilaciones extremas de dificultad

**Implementación:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (calculado en `src/node/blockstorage.cpp` cuando se crea una entrada del índice de bloques y almacenado en caché como `CBlockIndex::nNextBaseTarget`); tamaño de ventana en `src/consensus/params.h`

### Niveles de escalado

PoCX soporta prueba de trabajo escalable en archivos de parcela a través de niveles de escalado (Xn).

En el código, los campos RPC y los nombres de error, el nivel de escalado se llama *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Ambas palabras significan lo mismo.

**Límites dinámicos:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Nivel mínimo aceptado
    uint32_t nPoCXTargetCompression;  // Nivel recomendado
};
```

**Calendario de incremento de escalado:**
- En los halvings 1, 3, 7, 15 y 31 (aproximadamente los años 4, 12, 28, 60 y 124) el nivel mínimo y el nivel objetivo aumentan en 1 cada uno
- Mantiene margen de seguridad entre costos de creación y consulta de parcelas
- Nivel máximo de escalado: 7 (objetivo = mínimo + 1, con el mínimo limitado a 6)

**Implementación:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Proceso de minería

### 1. Obtención de información de minería

**Comando RPC:** `get_mining_info`

**Proceso:**
1. Llamar a `GetNewBlockContext(chainman)` para obtener el estado actual de la blockchain
2. Calcular límites de compresión dinámicos para la altura actual
3. Devolver parámetros de minería

**Respuesta:**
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

Solo se muestran los campos específicos de PoCX. La respuesta también incluye los campos estándar de `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` y, opcionalmente, `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementación:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Notas:**
- `cs_main` se mantiene durante toda la llamada
- `target_quality` es siempre el máximo de uint64 (no se usa)
- `block_hash` es el hash de la punta; debe devolverse en `submit_nonce` y es el indicador de obsolescencia

### 2. Minería externa

**Responsabilidades del minero externo:**
1. Leer archivos de parcela del disco
2. Calcular scoop basado en firma de generación y altura
3. Encontrar nonce con mejor plazo
4. Enviar al nodo vía `submit_nonce`

**Formato de archivo de parcela:**
- Basado en formato POC2 (Burstcoin)
- Mejorado con correcciones de seguridad y mejoras de escalabilidad

**Implementación del minero:** Externa (por ejemplo, basada en Scavenger)

### 3. Envío y validación de nonce

**Comando RPC:** `submit_nonce`

**Parámetros:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (opcional)
```

- `raw_quality` es orientativo: el nodo recalcula la calidad y no usa el valor enviado
- `coinbase_outputs` es un reparto opcional de pagos del pool, un array de `{address, amount_sat}`

**Resultado:** `{ "raw_quality": ..., "poc_time": ... }` (calidad calculada y tiempo de forjado con flexión temporal en segundos)

**Flujo de validación (orden optimizado):**

#### Paso 1: Validación rápida de formato
```cpp
// ID de cuenta: 40 caracteres hex = 20 bytes
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Semilla: 64 caracteres hex = 32 bytes
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Paso 2: Adquisición de contexto
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Devuelve: height, generation_signature, base_target, block_hash
```

**Bloqueo:** `cs_main` se adquiere brevemente durante la adquisición de contexto y la verificación de cartera

#### Paso 3: Validación de contexto
```cpp
// Verificación de altura
if (height != context.height) reject;

// Verificación de hash de bloque
if (block_hash != context.block_hash) reject;

// Verificación de firma de generación
if (submitted_gen_sig != context.generation_signature) reject;

// Verificación de objetivo base
if (base_target != context.base_target) reject;
```

#### Paso 4: Verificación de cartera
```cpp
// Determinar firmante efectivo (considerando asignaciones)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Comprobar en cada cartera cargada la clave privada del firmante efectivo
// haveAccountKey() devuelve Available, Locked o Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Soporte de asignaciones:** El propietario de la parcela puede asignar derechos de forjado a otra dirección. La cartera debe tener la clave del firmante efectivo, no necesariamente del propietario de la parcela. Basta con una cartera que tenga la clave disponible; una cartera bloqueada se notifica por separado para que el operador pueda desbloquearla.

#### Paso 5: Validación de compresión
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Paso 6: Validación de prueba
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 bytes
    block_height,
    nonce,
    seed,                // 32 bytes
    compression,
    &result             // Salida: quality
);
```

**Algoritmo:**
1. Decodificar firma de generación desde hex
2. Calcular la calidad en el nivel de compresión especificado
3. Calcular plazo crudo = quality / base_target (sin comprobación de umbral)
4. Devolver valor de calidad crudo

**Implementación:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Paso 7: Cálculo de flexión temporal
```cpp
// Plazo crudo ajustado por dificultad (segundos)
uint64_t raw_deadline = quality / base_target;

// Plazo con flexión temporal (segundos), devuelto al minero como poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Fórmula de flexión temporal:**
```
Y = scale * (X^(1/3))
donde:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Propósito:** Transforma distribución exponencial a Weibull (parámetro de forma k=3). Las soluciones muy buenas se forjan más tarde (la red tiene tiempo de escanear sus discos) y las soluciones pobres se forjan antes. Esto acorta los bloques largos manteniendo el promedio de 120 segundos.

**Implementación:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Paso 8: Envío al forjador
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // único indicador de obsolescencia
    coinbase_outputs  // reparto opcional de pagos del pool (vacío = salida única)
);
```

**Diseño basado en cola:**
- El envío se añade a la cola (se rechaza si la cola está llena — `MAX_QUEUE_SIZE` = 1000, error `"Submission queue is full, please try again later"`)
- RPC retorna inmediatamente
- Hilo trabajador procesa asincrónicamente

**Implementación:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Procesamiento de la cola de forjado

**Arquitectura:**
- Hilo trabajador persistente único
- Cola de envío FIFO
- Estado de forjado protegido por `m_forging_mutex` (lo escribe el hilo trabajador, lo lee el callback de forjado defensivo desde la validación)
- `cs_main` se toma solo brevemente, nunca se mantiene durante una espera

**Bucle principal del hilo trabajador:**
```cpp
while (!shutdown) {
    // 1. Solicitud de forjado defensivo (máxima prioridad)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Verificar envíos en cola
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Esperar plazo o nuevo envío
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // despierta al menos cada 30 segundos
    }
}
```

**Forjado defensivo:** Cuando llega un bloque competidor para la misma punta, la validación llama a `TryDefensiveForge()` a través de un callback registrado. Si la solución local tiene mejor calidad (más baja), el hilo trabajador forja de inmediato en lugar de esperar a su plazo, y el bloque entrante se rechaza con `"pocx-defensive-forge"`. Véase [Capítulo 5: Sincronización temporal y seguridad](5-timing-security.md#mecanismo-de-forjado-defensivo).

**Lógica de ProcessSubmission:**
```
1. Obtener contexto fresco: GetNewBlockContext(*chainman)

2. Verificación de obsolescencia (descarte silencioso):
   - Desajuste de block_hash → descartar (cubre altura, gen_sig y reorgs)

3. Calcular plazo con flexión temporal:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Comparación de calidad (menor = mejor):
   - Si quality >= current_best para la misma punta → descartar

5. Actualizar estado de forjado:
   - Cancelar forjado existente (si se encontró mejor)
   - Almacenar: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Calcular: forge_time = tip_block_time + deadline
   - Almacenar hash de punta para detección de reorg
```

**Implementación:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Espera de plazo y forjado de bloque

**WaitForDeadlineOrNewSubmission:**

**Condiciones de espera:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Cuando se alcanza el plazo - Validación de contexto fresco:**
```
1. Obtener contexto actual: GetNewBlockContext(*chainman)

2. Validación del hash de punta (cubre altura, gen_sig y reorgs):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Caso límite de objetivo base:
   if (forging_base_target != current_base_target) {
       // Recalcular plazo con nuevo objetivo base
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Esperar de nuevo
   }

4. Todo válido → ForgeBlock()
```

**Proceso de ForgeBlock:**

```
1. Determinar firmante efectivo (soporte de asignaciones):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Crear script de coinbase:
   coinbase_script = P2WPKH(effective_signer);  // Paga al firmante efectivo

3. Crear plantilla de bloque:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Reparto opcional de pagos del pool:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // el resto va al firmante efectivo

5. Añadir prueba PoCX:
   block.pocxProof.account_id = plot_address;    // Dirección de parcela original
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Recalcular raíz merkle:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Solo en forjado defensivo: adelantar nTime hasta el plazo original (antes de firmar)

8. Firmar bloque (wallet->signPoCXBlock):
   // Usar clave del firmante efectivo (puede ser diferente del propietario de parcela)
   block.vchPubKey = effective_signer_pubkey;    // se asigna primero, el hash del bloque lo cubre
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Enviar a la cadena:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Manejo de resultado:
   if (accepted) {
       log_success();
       reset_forging_state();  // Listo para siguiente bloque
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementación:**
- Orquestación: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Pasos 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Firma: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Decisiones de diseño clave:**
- Coinbase paga al firmante efectivo por defecto (una salida, respeta asignaciones); un reparto opcional `coinbase_outputs` paga las salidas indicadas y envía el resto al firmante efectivo. El destino de la coinbase no se impone por consenso
- La prueba contiene la dirección de parcela original (para validación)
- Firma de la clave del firmante efectivo (prueba de propiedad)
- La creación de plantilla incluye transacciones del mempool automáticamente

---

## Validación de bloques

### Flujo de validación de bloques entrantes

Cuando se recibe un bloque de la red o se envía localmente, pasa por validación en múltiples etapas:

### Etapa 1: Validación de encabezado (CheckBlockHeader)

**Validación sin contexto:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**Validación PoCX (cuando ENABLE_POCX está definido, fCheckPOW está activo y height > 0):**

1. **Validación de firma**: Verificar la firma del bloque mediante `VerifyPoCXBlockCompactSignature()` (error: `"bad-pocx-sig"`)
2. **Comprobación del rango de compresión**: Verificar que `compression` está dentro de los límites de `GetPoCXCompressionBounds()` (error: `"bad-pocx-compression"`)
3. **Prueba de Capacidad**: Validación completa de la prueba PoC mediante `ValidateProofOfCapacity()` (error: `"bad-pocx-proof"`)
4. **Coincidencia de calidad**: La calidad enviada debe coincidir con la calidad calculada (error: `"bad-pocx-quality-mismatch"`)

Los pasos 3 y 4 se omiten cuando `skip_pocx_proof` está activo, es decir, cuando la prueba del encabezado ya fue validada (validación por lotes durante la sincronización de encabezados, `src/pocx/consensus/batch_validation.cpp`). En regtest se acepta en su lugar una prueba sintética determinista (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementación:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Etapa 2: Validación de bloque (CheckBlock)

**Valida:**
- Corrección de raíz merkle
- Validez de transacciones
- Requisitos de coinbase
- Límites de tamaño de bloque
- Reglas de consenso estándar de Bitcoin

**Implementación:** `src/validation.cpp:CheckBlock()`

### Etapa 3: Validación contextual de encabezado (ContextualCheckBlockHeader)

**Validación específica de PoCX:**

```cpp
#ifdef ENABLE_POCX
    // Paso 1: Validar altura de bloque
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Paso 2: Validar firma de generación
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Paso 3: Validar objetivo base
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Paso 4: Marca de tiempo no demasiado adelantada en el futuro (MAX_FUTURE_BLOCK_TIME = 15 segundos)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Paso 5: La marca de tiempo no retrocede
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Paso 6: Verificar temporización del plazo (plazo con flexión temporal <= tiempo transcurrido)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Paso 7: Forjado defensivo (no es una regla de validez, no se penaliza al par)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Pasos de validación:**
1. **Altura:** Debe ser la altura anterior + 1
2. **Firma de generación:** Debe coincidir con el valor calculado a partir del bloque anterior
3. **Objetivo base:** Debe coincidir con el valor precalculado a partir del bloque anterior
4. **Límite futuro:** La marca de tiempo puede adelantarse como máximo 15 segundos al reloj local
5. **Tiempo monótono:** La marca de tiempo no puede ser anterior a la del bloque previo
6. **Temporización del plazo:** El plazo con flexión temporal debe ser ≤ tiempo transcurrido
7. **Forjado defensivo:** El bloque se rechaza si el forjador local tiene una solución mejor para la misma punta (véase [Capítulo 5](5-timing-security.md#mecanismo-de-forjado-defensivo))

**Implementación:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Etapa 4: Conexión de bloque (ConnectBlock)

**Validación contextual completa:**

```cpp
#ifdef ENABLE_POCX
    // Validación extendida de firma con soporte de asignaciones
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Validación extendida de firma:**
1. Realizar validación básica de firma
2. Extraer ID de cuenta de la clave pública recuperada
3. Obtener firmante efectivo para la dirección de parcela: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Verificar que la cuenta de la clave pública coincide con el firmante efectivo

**Lógica de asignación:**
```cpp
// Función pura: quien la llama resuelve la asignación mediante
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) y la pasa como argumento
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Devolver firmante asignado
    }

    return plotAddress;  // Sin asignación - el propietario de parcela firma
}
```

**Implementación:**
- Conexión: `src/validation.cpp:ConnectBlock()`
- Validación extendida: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Lógica de asignación: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Etapa 5: Activación de cadena

**Flujo de ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validar y almacenar en disco
    2. ActivateBestChain → Actualizar punta de cadena si esta es la mejor cadena
    3. Notificar a la red del nuevo bloque
```

**Implementación:** `src/validation.cpp:ProcessNewBlock()`

### Resumen de validación

**Ruta completa de validación:**
```
Recibir bloque
    ↓
CheckBlockHeader (firma, compresión, prueba PoC, coincidencia de calidad)
    ↓
CheckBlock (transacciones, merkle)
    ↓
ContextualCheckBlockHeader (altura, firma gen, objetivo base, plazo)
    ↓
ConnectBlock (firma extendida con asignaciones, transiciones de estado)
    ↓
ActivateBestChain (manejo de reorg, extensión de cadena)
    ↓
Propagación en red
```

---

## Sistema de asignaciones

### Panorama general

Las asignaciones permiten a los propietarios de parcelas delegar derechos de forjado a otras direcciones mientras mantienen la propiedad de la parcela.

**Casos de uso:**
- Minería en pool (las parcelas se asignan a la dirección del pool)
- Almacenamiento en frío (clave de minería separada de la propiedad de la parcela)
- Minería multipartita (infraestructura compartida)

### Arquitectura de asignaciones

**Diseño exclusivo OP_RETURN:**
- Asignaciones almacenadas en salidas OP_RETURN (sin UTXO)
- Sin requisitos de gasto (sin polvo, sin comisiones por mantener)
- Rastreadas en estado extendido de CCoinsViewCache
- Activadas después de período de retardo (por defecto: 30 bloques; 4 en regtest)

**Estados de asignación:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // No existe asignación
    ASSIGNING = 1,   // Asignación pendiente de activación (período de retardo)
    ASSIGNED = 2,    // Asignación activa, forjado permitido
    REVOKING = 3,    // Revocación pendiente (período de retardo, aún activa)
    REVOKED = 4      // Revocación completa, asignación ya no activa
};
```

### Creación de asignaciones

**Formato de transacción:**
```cpp
Transaction {
    inputs: [...]  // al menos una entrada P2WPKH de la dirección de parcela (demuestra la propiedad)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // un único push de 44 bytes (ASSIGNMENT_MARKER)
    ]
}
```

**Reglas de validación:**
1. La entrada debe estar firmada por el propietario de la parcela (demuestra propiedad): una entrada P2WPKH de la dirección de parcela firmada con SIGHASH_ALL simple
2. OP_RETURN contiene datos de asignación válidos
3. La parcela debe estar UNASSIGNED o REVOKED
4. Sin asignaciones pendientes duplicadas en mempool, y como máximo una asignación por parcela en un bloque
5. Comisión mínima de transacción pagada

**Activación:**
- La asignación se convierte en ASSIGNING en la altura de confirmación
- Se convierte en ASSIGNED después del período de retardo (4 bloques regtest, 30 bloques mainnet)
- El retardo previene reasignaciones rápidas durante carreras de bloques

**Implementación:** `src/pocx/assignments/opcodes.h`, validación en ConnectBlock

### Revocación de asignaciones

**Formato de transacción:**
```cpp
Transaction {
    inputs: [...]  // al menos una entrada P2WPKH de la dirección de parcela (demuestra la propiedad)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // un único push de 24 bytes (REVOCATION_MARKER)
    ]
}
```

**Reglas de validación:**
1. La misma prueba de propiedad que para las asignaciones
2. La parcela debe estar ASSIGNED (error: `"cannot-revoke-inactive"`); una asignación que aún está en su retardo de activación no puede revocarse
3. Como máximo una revocación por parcela en un bloque, y no en el mismo bloque que una asignación para esa parcela

**Efecto:**
- El estado pasa a REVOKING
- Después de `nForgingRevocationDelay` bloques (720 en mainnet, 8 en regtest), pasa a REVOKED
- El propietario de la parcela puede volver a forjar cuando la revocación se hace efectiva
- Puede crear nueva asignación después

### Validación de asignaciones durante minería

**Determinación del firmante efectivo:**
```cpp
// En validación de submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// En forjado de bloque
coinbase_script = P2WPKH(effective_signer);  // La recompensa va aquí por defecto

// En firma de bloque
signature = effective_signer_key.SignCompact(hash);  // Debe firmar con firmante efectivo
```

**Validación de bloque:**
```cpp
// En VerifyPoCXBlockCompactSignature (extendida)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Propiedades clave:**
- La prueba siempre contiene la dirección de parcela original
- La firma debe ser del firmante efectivo
- Coinbase paga al firmante efectivo por defecto (reparto opcional `coinbase_outputs`, el resto va al firmante efectivo; no se impone por consenso)
- La validación usa el estado de asignación a la altura del bloque

---

## Propagación en la red

### Anuncio de bloque

**Protocolo P2P estándar de Bitcoin:**
1. Bloque forjado enviado vía `ProcessNewBlock()`
2. Bloque validado y añadido a la cadena
3. Notificación de red: `m_options.signals->BlockConnected()`
4. Capa P2P difunde bloque a pares

**Implementación:** net_processing estándar de Bitcoin Core

### Retransmisión de bloques

**Bloques compactos (BIP 152):**
- Usados para propagación eficiente de bloques
- Solo IDs de transacciones enviados inicialmente
- Pares solicitan transacciones faltantes

**Retransmisión de bloque completo:**
- Respaldo cuando los bloques compactos fallan
- Datos completos del bloque transmitidos

### Reorganizaciones de cadena

**Manejo de reorganizaciones:**
```cpp
// En hilo trabajador del forjador
if (current_tip_hash != stored_tip_hash) {
    // Reorganización de cadena detectada
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Nivel de blockchain:**
- Manejo estándar de reorganizaciones de Bitcoin Core
- Mejor cadena determinada por chainwork
- Bloques desconectados devueltos al mempool

---

## Detalles técnicos

### Prevención de interbloqueo

**Patrón de interbloqueo ABBA (prevenido):**
```
Hilo A: cs_main → cs_wallet
Hilo B: cs_wallet → cs_main
```

**Solución:**
1. **submit_nonce:** `cs_main` se toma brevemente dos veces, nunca se mantiene durante la validación de la prueba
   - `GetNewBlockContext()` maneja bloqueo internamente
   - Segunda adquisición breve para la consulta de la asignación
   - Toda validación antes del envío al forjador

2. **Forjador:** Arquitectura basada en cola
   - Hilo trabajador único (se une con join al apagar)
   - Contexto fresco en cada acceso
   - `cs_main` solo se toma para consultas breves de la punta, nunca mientras se mantiene `cs_wallet`

3. **Verificaciones de cartera:** Realizadas antes de operaciones costosas
   - Rechazo temprano si no hay clave disponible
   - Separado del acceso al estado de blockchain

### Optimizaciones de rendimiento

**Validación con fallo rápido:**
```
1. Verificaciones de formato (inmediato)
2. Validación de contexto (ligero)
3. Verificación de cartera (local)
4. Validación de prueba (SIMD costoso)
```

**Obtención de contexto única:**
- Una llamada a `GetNewBlockContext()` por envío
- Cachear resultados para múltiples verificaciones
- Una adquisición breve adicional de cs_main (consulta de la asignación en el RPC, tiempo de la punta en el forjador)

**Eficiencia de cola:**
- Estructura de envío ligera
- Sin base_target/deadline en cola (recalculado fresco)
- Huella de memoria mínima

### Manejo de obsolescencia

**Diseño de forjador "simple":**
- Sin suscripciones a eventos de la interfaz de validación (el único enganche es el callback de forjado defensivo invocado desde la validación de encabezados)
- Validación perezosa cuando se necesita
- Descartes silenciosos de envíos obsoletos

**Beneficios:**
- Arquitectura simple
- Sin sincronización compleja
- Robusto ante casos límite

**Casos límite manejados:**
- Cambios del hash de punta (nuevo bloque, nueva altura, nueva firma de generación) → descartar
- Cambios de objetivo base → recalcular plazo
- Reorganizaciones → reiniciar estado de forjado

### Detalles criptográficos

**Firma de generación:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Hash de firma de bloque:**
```cpp
// Usa HashWriter (doble SHA256) con serialización de Bitcoin (cadenas con prefijo de longitud)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // doble SHA256
```

**Formato de firma compacta:**
- 65 bytes: [recovery_id][r][s]
- Permite recuperación de clave pública
- Usado para eficiencia de espacio

**ID de cuenta:**
- HASH160 de 20 bytes de clave pública comprimida
- El mismo hash de clave de 20 bytes que un programa testigo P2WPKH; PoCX solo acepta direcciones P2WPKH (bech32)

### Limitaciones conocidas

1. Sin métricas de rendimiento (tasas de envío, distribuciones de plazo)
2. Sin categorización detallada de errores para mineros
3. Consulta limitada de estado del forjador (plazo actual, profundidad de cola)

---

## Referencias de código

**Implementaciones centrales:**
- Interfaz RPC: `src/pocx/rpc/mining.cpp`
- Cola del forjador: `src/pocx/mining/scheduler.cpp`
- Validación de prueba: `src/pocx/consensus/proof.cpp`
- Validación de firma: `src/pocx/consensus/signature.cpp`
- Flexión temporal: `src/pocx/algorithms/time_bending.cpp`
- Validación de bloque: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Lógica de asignación: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Gestión de contexto: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Estructuras de datos:**
- Formato de bloque: `src/primitives/block.h`
- Parámetros de consenso: `src/consensus/params.h`
- Rastreo de asignaciones: `src/coins.h` (extensiones de CCoinsViewCache)

---

## Apéndice: Especificaciones de algoritmos

### Fórmula de flexión temporal

**Definición matemática:**
```
raw_deadline = quality / base_target  (crudo)

time_bended_deadline = scale * (raw_deadline)^(1/3)

donde:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementación:**
- Aritmética de punto fijo (formato Q42)
- Cálculo de raíz cúbica solo con enteros
- Optimizado para aritmética de 256 bits

### Cálculo de calidad

**Proceso:**
1. Derivar el índice de scoop (0–4095) a partir de la firma de generación y la altura
2. Obtener ese scoop del nonce en el nivel de escalado declarado: un minero lo lee de la parcela, un validador lo regenera (XOR de 2^nivel nonces base)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. El resultado es la calidad (cuanto menor, mejor)

**Escalado:**
- Nivel X0: Línea base POC2 (teórico)
- Nivel X1: Línea base XOR-transposición
- Nivel Xn: 2^(n-1) × trabajo X1 incrustado
- Mayor escalado = más trabajo de generación de parcela

### Ajuste de objetivo base

**Ajuste en cada bloque:**
1. Calcular promedio móvil de objetivos base recientes
2. Calcular intervalo real vs intervalo objetivo para ventana deslizante
3. Ajustar objetivo base proporcionalmente
4. Limitar para prevenir oscilaciones extremas

**Fórmula:**
```
avg_base_target = moving_average(objetivos base recientes)

// Corrección híbrida: tiempo de reloj ajustado por los plazos con flexión temporal
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target de cada bloque de la ventana (su plazo crudo, sin flexión)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% de prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // nunca más fácil que el génesis
new_base_target = max(new_base_target, 1)
```

El bloque que sigue al génesis usa el objetivo base del génesis sin cambios.

---

*Esta documentación refleja la implementación de consenso PoCX a fecha de v31.3.1-pocx (diciembre de 2026).*

---

[← Anterior: Formato de parcelas](2-plot-format.md) | [📘 Tabla de contenidos](index.md) | [Siguiente: Asignaciones de forjado →](4-forging-assignments.md)
