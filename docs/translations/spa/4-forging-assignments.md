[← Anterior: Consenso y minería](3-consensus-and-mining.md) | [📘 Tabla de contenidos](index.md) | [Siguiente: Sincronización temporal →](5-timing-security.md)

---

# Capítulo 4: Sistema de asignación de forjado PoCX

## Resumen ejecutivo

Este documento describe el sistema de asignación de forjado PoCX **implementado** utilizando una arquitectura exclusiva OP_RETURN. El sistema permite a los propietarios de parcelas delegar derechos de forjado a direcciones separadas a través de transacciones en cadena, con seguridad completa ante reorganizaciones y operaciones atómicas de base de datos.

**Estado:** ✅ Completamente implementado y operativo

## Filosofía de diseño central

**Principio clave:** Las asignaciones son permisos, no activos

- Sin UTXOs especiales que rastrear o gastar
- Estado de asignación almacenado por separado del conjunto UTXO
- Propiedad demostrada por firma de transacción, no por gasto de UTXO
- Rastreo completo de historial para auditoría completa
- Actualizaciones atómicas de base de datos a través de escrituras por lotes de LevelDB

## Estructura de transacciones

### Formato de transacción de asignación

```
Entradas:
  Al menos una entrada debe gastar una salida P2WPKH de la dirección de parcela,
  firmada con SIGHASH_ALL simple (demuestra propiedad + paga comisiones).
  La cartera coloca esta entrada en primer lugar; otras entradas pueden cubrir comisiones.

Salidas:
  [0]: OP_RETURN (marcador POCX + dirección de parcela + dirección de forjado)
       Formato: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Tamaño: 46 bytes total (1 byte OP_RETURN + 1 byte longitud + 44 bytes datos)
       Valor: 0 BTC (no gastable, no añadido al conjunto UTXO)

  [1]: Cambio devuelto al usuario (opcional, P2WPKH estándar)
```

**Implementación:** `src/pocx/assignments/opcodes.cpp`

### Formato de transacción de revocación

```
Entradas:
  Al menos una entrada debe gastar una salida P2WPKH de la dirección de parcela,
  firmada con SIGHASH_ALL simple (demuestra propiedad + paga comisiones).
  La cartera coloca esta entrada en primer lugar; otras entradas pueden cubrir comisiones.

Salidas:
  [0]: OP_RETURN (marcador XCOP + dirección de parcela)
       Formato: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Tamaño: 26 bytes total (1 byte OP_RETURN + 1 byte longitud + 24 bytes datos)
       Valor: 0 BTC (no gastable, no añadido al conjunto UTXO)

  [1]: Cambio devuelto al usuario (opcional, P2WPKH estándar)
```

**Implementación:** `src/pocx/assignments/opcodes.cpp`

### Marcadores

- **Marcador de asignación:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Marcador de revocación:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementación:** `src/pocx/assignments/opcodes.cpp`

### Características clave de las transacciones

- Transacciones estándar de Bitcoin (sin cambios de protocolo)
- Las salidas OP_RETURN son demostrablemente no gastables (nunca añadidas al conjunto UTXO)
- Propiedad de parcela demostrada por una firma SIGHASH_ALL en cualquier entrada que gaste desde la dirección de parcela
- Bajo costo (~200 bytes, típicamente <0.0001 BTC de comisión)
- La cartera selecciona automáticamente el UTXO más grande de la dirección de parcela para demostrar propiedad

## Arquitectura de base de datos

### Estructura de almacenamiento

Todos los datos de asignación se almacenan en la misma base de datos LevelDB que el conjunto UTXO (`chainstate/`), pero con prefijos de clave separados:

```
chainstate/ LevelDB:
├─ Conjunto UTXO (estándar Bitcoin Core)
│  └─ Prefijo 'C': COutPoint → Coin
│
└─ Estado de asignación (adiciones PoCX)
   └─ Prefijo 'A': (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Historial completo: todas las asignaciones por parcela a lo largo del tiempo
```

**Implementación:** `src/txdb.cpp`

### Estructura ForgingAssignment

```cpp
struct ForgingAssignment {
    // Identidad
    std::array<uint8_t, 20> plotAddress;      // Propietario de parcela (hash P2WPKH de 20 bytes)
    std::array<uint8_t, 20> forgingAddress;   // Titular de derechos de forjado (hash P2WPKH de 20 bytes)

    // Ciclo de vida de asignación
    uint256 assignment_txid;                   // Transacción que creó la asignación
    int assignment_height;                     // Altura de bloque de creación
    int assignment_effective_height;           // Cuándo se activa (altura + retardo)

    // Ciclo de vida de revocación
    bool revoked;                              // ¿Ha sido revocada?
    uint256 revocation_txid;                   // Transacción que la revocó
    int revocation_height;                     // Altura de bloque de revocación
    int revocation_effective_height;           // Cuándo la revocación es efectiva (altura + retardo)

    // Métodos de consulta de estado
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementación:** `src/coins.h`

### Estados de asignación

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // No existe asignación
    ASSIGNING = 1,   // Asignación creada, esperando retardo de activación
    ASSIGNED = 2,    // Asignación activa, forjado permitido
    REVOKING = 3,    // Revocada, pero aún activa durante período de retardo
    REVOKED = 4      // Completamente revocada, ya no activa
};
```

**Implementación:** `src/coins.h`

### Claves de base de datos

```cpp
// Clave de historial: almacena registro completo de asignación
// Formato de clave: (prefijo, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Dirección de parcela (20 bytes)
    int assignment_height;                // Altura para optimización de ordenamiento
    uint256 assignment_txid;              // ID de transacción
};
```

**Implementación:** `src/txdb.cpp`

### Rastreo de historial

- Cada asignación se almacena permanentemente (nunca eliminada salvo reorganización)
- Múltiples asignaciones por parcela rastreadas a lo largo del tiempo
- Permite auditoría completa y consultas de estado histórico
- Las asignaciones revocadas permanecen en la base de datos con `revoked=true`

## Procesamiento de bloques

### Integración en ConnectBlock

Los OP_RETURNs de asignación y revocación se procesan durante la conexión de bloques en `validation.cpp`:

```cpp
// Ubicación: Después de validación de script, antes de UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Parsear datos de OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Verificar propiedad (tx debe estar firmada por propietario de parcela)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Verificar estado de parcela (debe ser UNASSIGNED o REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Como máximo una asignación por parcela por bloque
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Crear nueva asignación
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Almacenar datos de deshacer
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Parsear datos de OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Verificar propiedad
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Obtener asignación actual - debe estar en estado ASSIGNED para revocar
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Como máximo una revocación por parcela por bloque, y ninguna para una
            // parcela asignada en el mismo bloque
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Almacenar estado anterior para deshacer
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Marcar como revocada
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

// UpdateCoins procede normalmente (omite automáticamente salidas OP_RETURN)
```

**Implementación:** `src/validation.cpp:ConnectBlock()`

### Verificación de propiedad

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Verificar que al menos una entrada está firmada por el propietario de la parcela con SIGHASH_ALL simple
    for (const auto& input : tx.vin) {
        auto coin = view.GetCoin(input.prevout);
        if (!coin.has_value()) continue;

        // Comprobar si el programa testigo P2WPKH coincide con la dirección de parcela
        int wit_version;
        std::vector<unsigned char> wit_program;
        if (!coin->out.scriptPubKey.IsWitnessProgram(wit_version, wit_program)) continue;
        if (wit_version != 0 || wit_program.size() != 20) continue;

        if (std::equal(wit_program.begin(), wit_program.end(),
                      plotAddress.begin())) {
            // El testigo P2WPKH es <signature> <pubkey>; el último byte de la firma
            // es el tipo de hash. La validación de script comprueba la firma en sí.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Solo `SIGHASH_ALL` simple autoriza el marcador: `NONE` y `SINGLE` no comprometen la salida OP_RETURN, y `ALL|ANYONECANPAY` se excluye como regla deliberadamente más estricta.

**Implementación:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Retardos de activación

Las asignaciones y revocaciones tienen retardos de activación configurables para prevenir ataques de reorganización:

```cpp
// Parámetros de consenso (configurables por red)
// Valores de mainnet/testnet (tiempo de bloque de 2 minutos); regtest usa 4 y 8
consensus.nForgingAssignmentDelay = 30;    // Retardo de activación de asignación (~1 hora)
consensus.nForgingRevocationDelay = 720;   // Retardo de activación de revocación (~1 día)
```

**Transiciones de estado:**
- Asignación: `UNASSIGNED → ASSIGNING (retardo) → ASSIGNED`
- Revocación: `ASSIGNED → REVOKING (retardo) → REVOKED`

**Implementación:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Validación de mempool

Las transacciones de asignación y revocación se validan en la aceptación del mempool para rechazar transacciones inválidas antes de la propagación en la red.

### Verificaciones a nivel de transacción (CheckTransaction)

Realizadas en `src/consensus/tx_check.cpp` sin acceso al estado de la cadena:

1. **Máximo un OP_RETURN POCX:** La transacción no puede contener múltiples marcadores POCX/XCOP

**Implementación:** `src/consensus/tx_check.cpp`

### Verificaciones de aceptación en mempool (PreChecks)

Realizadas en `src/validation.cpp` con acceso completo al estado de la cadena y mempool:

#### Validación de asignación

1. **Propiedad de parcela:** La transacción debe estar firmada por el propietario de la parcela (SIGHASH_ALL simple)
2. **Estado de parcela:** La parcela debe ser UNASSIGNED (0) o REVOKED (4)
3. **Conflictos de mempool:** Ninguna otra asignación para esta parcela en mempool (`assignment-conflict`), salvo que esta transacción la reemplace mediante RBF

#### Validación de revocación

1. **Propiedad de parcela:** La transacción debe estar firmada por el propietario de la parcela (SIGHASH_ALL simple)
2. **Asignación activa:** La parcela debe estar en estado ASSIGNED (2) únicamente
3. **Conflictos de mempool:** Ninguna otra revocación para esta parcela en mempool (`revocation-conflict`), salvo que esta transacción la reemplace mediante RBF

Las transacciones de asignación y revocación construidas por la cartera señalizan RBF, de modo que a una transacción atascada se le puede subir la comisión. Los paquetes se comprueban de la misma forma: dos transacciones de un mismo paquete no pueden apuntar a la misma parcela (`package-assignment-conflict`).

**Implementación:** `src/validation.cpp:PreChecks()`

### Expulsión del mempool

Después de conectar un bloque o de completarse una reorganización, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` expulsa las transacciones de asignación y revocación cuyo estado de parcela ya no las permite en la siguiente altura (por ejemplo, una segunda asignación para una parcela que acaba de asignarse en el bloque).

**Implementación:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Flujo de validación

```
Difusión de transacción
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Máximo un OP_RETURN POCX
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Verificar propiedad de parcela
  ✓ Verificar estado de asignación
  ✓ Verificar conflictos de mempool
       ↓
   Válida → Aceptar en mempool
   Inválida → Rechazar (no propagar)
       ↓
Minería de bloque
       ↓
ConnectBlock() [validation.cpp]
  ✓ Re-validar todas las verificaciones (defensa en profundidad)
  ✓ Aplicar cambios de estado
  ✓ Registrar información de deshacer
```

### Defensa en profundidad

Todas las verificaciones de validación de mempool se re-ejecutan durante `ConnectBlock()` para proteger contra:
- Ataques de bypass de mempool
- Bloques inválidos de mineros maliciosos
- Casos límite durante escenarios de reorganización

La validación de bloques permanece como autoridad para el consenso.

## Actualizaciones atómicas de base de datos

### Arquitectura de tres capas

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Caché de memoria)    │  ← Cambios de asignación rastreados en memoria
│   - Coins: cacheCoins                   │
│   - Asignaciones: pendingAssignments    │
│   - Rastreo de suciedad: dirtyPlots     │
│   - Eliminaciones: deletedAssignments   │
│   - Rastreo de memoria: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Capa de base de datos)  │  ← Escritura atómica única
│   - BatchWrite(): UTXOs + Asignaciones  │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Almacenamiento en disco)     │  ← Garantías ACID
│   - Transacción atómica                 │
└─────────────────────────────────────────┘
```

### Proceso de vaciado

Cuando se llama a `view.Flush()` durante la conexión de bloques:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Recopilar las filas de asignación de todas las parcelas sucias
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Una sola llamada entrega monedas, escrituras de asignación y lápidas a la vista base
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite lanza una excepción si falla, así que llegar aquí significa que la escritura se confirmó
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementación:** `src/coins.cpp:Flush()`

### Escritura por lotes en base de datos

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Marcar estado de transición
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Escribir todos los cambios de monedas (los vaciados grandes se dividen en varios lotes)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Añadir los cambios de asignación al lote final
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Marcar estado consistente
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (lanza una excepción si falla)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // conjunto de claves de fila (plot, height, txid)
{
    // Escribir filas de historial, omitiendo las filas que están a punto de borrarse
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Borrar las filas marcadas con lápida; cada lápida nombra su fila física
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementación:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Garantías de atomicidad

- Las escrituras y borrados de asignaciones van en el lote final de monedas y se confirman atómicamente junto con el marcador `DB_BEST_BLOCK`
- Monedas y asignaciones nunca se escriben en operaciones separadas
- Si un vaciado se interrumpe, la recuperación de caída `DB_HEAD_BLOCKS` de Bitcoin Core reproduce los bloques afectados, reconstruyendo tanto las monedas como las asignaciones a partir de los datos de bloque (`ApplyAssignmentEffectsForReplay` en `src/pocx/assignments/replay.cpp`)

## Manejo de reorganizaciones

### Estructura de datos de deshacer

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Asignación fue añadida (eliminar al deshacer)
        MODIFIED = 1,   // Asignación fue modificada (restaurar al deshacer)
        REVOKED = 2     // Asignación fue revocada (des-revocar al deshacer)
    };

    UndoType type;
    ForgingAssignment assignment;  // Estado completo antes del cambio
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // Datos de deshacer de UTXO
    std::vector<ForgingUndo> vforgingundo;  // Datos de deshacer de asignación
};
```

**Implementación:** `src/undo.h`

### Proceso de DisconnectBlock

Cuando un bloque se desconecta durante una reorganización:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... desconexión estándar de UTXO ...

    // Leer datos de deshacer del disco
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Deshacer cambios de asignación (procesar en orden inverso)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Asignación fue añadida - eliminarla
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Asignación fue revocada - restaurar estado no revocado
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Asignación fue modificada - restaurar estado anterior
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementación:** `src/validation.cpp:DisconnectBlock()`

### Gestión de caché durante reorganización

```cpp
class CCoinsViewCache {
private:
    // Cachés de asignación
    mutable PendingAssignmentsMap pendingAssignments;      // parcela → filas de asignación pendientes
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Rastrear parcelas modificadas
    mutable DeletedAssignmentsSet deletedAssignments;      // Lápidas: filas (plot, height, txid) a borrar en el vaciado
    mutable size_t cachedAssignmentsUsage{0};              // Rastreo de memoria

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Cancelar una lápida para la misma fila física (tx minada de nuevo a la misma altura)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Quitar la fila de pendingAssignments si está presente
        // 2. Marcar con lápida cada fila ya vaciada con este txid mediante su clave física
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Registrar una advertencia si la asignación no se encontró en ninguno de los dos sitios
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Reemplazar en su sitio una fila pendiente existente para este txid (mantiene una
        // fila por parcela y txid); añadir al final solo si no hay ninguna
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementación:** `src/coins.cpp`

## Interfaz RPC

### Comandos de nodo (sin cartera requerida)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Devuelve el estado de asignación confirmado para una dirección de parcela, en la punta actual o en la altura opcional `height`:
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

- Una asignación revocada informa además `revocation_txid`, `revocation_height` y `revocation_effective_height`
- Una parcela sin asignación devuelve `has_assignment: false`, `state: "UNASSIGNED"` y un `forging_address` vacío
- Cuando se omite `height` y el mempool contiene una asignación o revocación sin confirmar para la parcela, se añade un objeto `pending`: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` solo para asignaciones). Todos los demás campos siguen siendo la vista confirmada.

**Implementación:** `src/pocx/rpc/assignments.cpp`

### Comandos de cartera (cartera requerida)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Crea una transacción de asignación:
- Selecciona automáticamente el UTXO más grande de la dirección de parcela para demostrar propiedad
- Construye transacción con OP_RETURN + salida de cambio (el cambio se omite si fuera polvo)
- Firma con la clave del propietario de la parcela
- Difunde a la red

Devuelve `txid`, `hex`, `plot_address` y `forging_address`. El `fee_rate` opcional se expresa en BTCX/kvB.

**Implementación:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Crea una transacción de revocación:
- Selecciona automáticamente el UTXO más grande de la dirección de parcela para demostrar propiedad
- Construye transacción con OP_RETURN + salida de cambio (el cambio se omite si fuera polvo)
- Firma con la clave del propietario de la parcela
- Difunde a la red

Devuelve `txid`, `hex` y `plot_address`.

**Implementación:** `src/pocx/rpc/assignments_wallet.cpp`

#### Transacciones rechazadas

Si el mempool local no acepta la transacción (por ejemplo `plot-not-available-for-assignment`, `cannot-revoke-inactive` o un conflicto de mempool), ambos comandos fallan con `RPC_TRANSACTION_REJECTED` y la cartera abandona la transacción, de modo que sus entradas vuelven a ser gastables y no se reenvía más adelante. Con `-walletbroadcast=0` la transacción solo se registra en la cartera y no se realiza ninguna comprobación.

### Creación de transacción de cartera

El proceso de creación de transacción de cartera:

```cpp
1. Parsear y validar direcciones (deben ser P2WPKH bech32)
2. Construir la salida OP_RETURN
3. Resolver la tasa de comisión; solo se usan monedas confirmadas
4. Empezar con el UTXO más grande de la dirección de parcela (demuestra propiedad)
5. Añadir más entradas de la parcela y luego otras entradas de la cartera hasta cubrir la comisión
6. Añadir una salida de cambio, o prescindir del cambio si este fuera polvo
7. Firmar una sola vez con SIGHASH_ALL
8. El RPC confirma (commit) y difunde la transacción
```

**Información clave:** La cartera debe gastar desde la dirección de parcela para demostrar propiedad, por lo que automáticamente fuerza la selección de monedas desde esa dirección.

**Implementación:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Estructura de archivos

### Archivos de implementación central

```
src/
├── coins.h                        # Estructura ForgingAssignment, métodos CCoinsViewCache
├── coins.cpp                      # Gestión de caché, escrituras por lotes
│
├── txdb.h                         # Métodos de asignación CCoinsViewDB
├── txdb.cpp                       # Lectura/escritura de base de datos
│
├── undo.h                         # Estructura ForgingUndo para reorganizaciones
│
├── validation.cpp                 # Integración ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Formato OP_RETURN, parseo, verificación
    │   ├── opcodes.cpp            # Definiciones de marcadores, ops OP_RETURN, verificación de propiedad
    │   ├── assignment_state.h     # Ayudantes GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Funciones de consulta de estado de asignación
    │   ├── replay.h               # Reorg/repetición de efectos de asignación
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (ruta de reorg)
    │   ├── transactions.h         # API de creación de transacción de cartera
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Comandos RPC de nodo (sin cartera)
    │   ├── assignments.cpp        # RPCs get_assignment, list_assignments
    │   ├── assignments_wallet.h   # Comandos RPC de cartera
    │   └── assignments_wallet.cpp # RPCs create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, objetivo base de génesis, calendario de compresión
```

> **Nota:** Las constantes de retardo de asignación `nForgingAssignmentDelay` / `nForgingRevocationDelay` residen en `Consensus::Params` de Bitcoin Core (`src/consensus/params.h`) y se establecen por red en `src/kernel/chainparams.cpp` — no en `pocx/consensus/params.h`.

## Características de rendimiento

### Operaciones de base de datos

- **Obtener asignación actual:** O(n) - escanear todas las asignaciones para la dirección de parcela para encontrar la más reciente
- **Obtener historial de asignaciones:** O(n) - iterar todas las asignaciones para la parcela
- **Crear asignación:** O(1) - inserción única
- **Revocar asignación:** O(1) - actualización única
- **Reorganización (por asignación):** O(1) - aplicación directa de datos de deshacer

Donde n = número de asignaciones para una parcela (típicamente pequeño, < 10)

### Uso de memoria

- **Por asignación:** ~160 bytes (estructura ForgingAssignment)
- **Sobrecarga de caché:** Sobrecarga de mapa hash para rastreo de suciedad
- **Bloque típico:** <10 asignaciones = <2 KB de memoria

### Uso de disco

- **Por asignación:** ~200 bytes en disco (con sobrecarga de LevelDB)
- **10000 asignaciones:** ~2 MB de espacio en disco
- **Despreciable comparado con el conjunto UTXO:** <0.001% del chainstate típico

## Limitaciones actuales y trabajo futuro

### Poda de historial de asignaciones

**Actual:** Todas las asignaciones se almacenan indefinidamente

**Impacto:** ~200 bytes por asignación para siempre

**Futuro:** Poda opcional de asignaciones completamente revocadas más antiguas que N bloques

**Nota:** Poco probable que sea necesario - incluso 1 millón de asignaciones = 200 MB

## Estado de pruebas

### Pruebas implementadas

- ✅ Parseo y validación de OP_RETURN
- ✅ Verificación de propiedad
- ✅ Creación de asignación en ConnectBlock
- ✅ Revocación en ConnectBlock
- ✅ Manejo de reorganización en DisconnectBlock
- ✅ Operaciones de lectura/escritura de base de datos
- ✅ Transiciones de estado (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
- ✅ Comandos RPC (get_assignment, create_assignment, revoke_assignment)
- ✅ Creación de transacción de cartera

### Áreas de cobertura de pruebas

- Pruebas unitarias: `src/pocx/test/pocx_*_tests.cpp`
- Pruebas de integración: `test/pocx/functional/feature_pocx_*.py`

## Reglas de consenso

### Reglas de creación de asignación

1. **Propiedad:** La transacción debe estar firmada por el propietario de la parcela (entrada P2WPKH de la dirección de parcela, SIGHASH_ALL simple)
2. **Estado:** La parcela debe estar en estado UNASSIGNED o REVOKED
3. **Formato:** OP_RETURN válido con marcador POCX + 2x direcciones de 20 bytes
4. **Unicidad:** Una asignación activa por parcela a la vez, y como máximo una asignación por parcela por bloque

### Reglas de revocación

1. **Propiedad:** La transacción debe estar firmada por el propietario de la parcela (entrada P2WPKH de la dirección de parcela, SIGHASH_ALL simple)
2. **Estado:** La parcela debe estar en estado ASSIGNED (no ASSIGNING, REVOKING ni REVOKED)
3. **Formato:** OP_RETURN válido con marcador XCOP + dirección de 20 bytes
4. **Unicidad:** Como máximo una revocación por parcela por bloque, y ninguna para una parcela asignada en el mismo bloque

### Reglas de activación

- **Activación de asignación:** `assignment_height + nForgingAssignmentDelay`
- **Activación de revocación:** `revocation_height + nForgingRevocationDelay`
- **Retardos:** Configurables por red (mainnet/testnet: 30 bloques ≈ 1 hora para asignaciones, 720 bloques ≈ 1 día para revocaciones; regtest: 4 y 8)

### Validación de bloques

- Asignación/revocación inválida → bloque rechazado (fallo de consenso)
- Salidas OP_RETURN excluidas automáticamente del conjunto UTXO (comportamiento estándar de Bitcoin)
- El procesamiento de asignaciones ocurre antes de las actualizaciones de UTXO en ConnectBlock

## Conclusión

El sistema de asignación de forjado PoCX tal como está implementado proporciona:

- ✅ **Simplicidad:** Transacciones estándar de Bitcoin, sin UTXOs especiales
- ✅ **Economía:** Sin requisito de polvo, solo comisiones de transacción
- ✅ **Seguridad ante reorganizaciones:** Datos de deshacer completos restauran el estado correcto
- ✅ **Actualizaciones atómicas:** Consistencia de base de datos a través de lotes LevelDB
- ✅ **Historial completo:** Auditoría completa de todas las asignaciones a lo largo del tiempo
- ✅ **Arquitectura limpia:** Modificaciones mínimas a Bitcoin Core, código PoCX aislado
- ✅ **Listo para producción:** Completamente implementado, probado y operativo

### Calidad de implementación

- **Organización del código:** Excelente - separación clara entre Bitcoin Core y PoCX
- **Manejo de errores:** Validación de consenso exhaustiva
- **Documentación:** Comentarios de código y estructura bien documentados
- **Pruebas:** Funcionalidad central probada, integración verificada

### Decisiones de diseño clave validadas

1. ✅ Enfoque exclusivo OP_RETURN (vs basado en UTXO)
2. ✅ Almacenamiento separado en base de datos (vs extraData de Coin)
3. ✅ Rastreo de historial completo (vs solo actual)
4. ✅ Propiedad por firma (vs gasto de UTXO)
5. ✅ Retardos de activación (previene ataques de reorganización)

El sistema logra exitosamente todos los objetivos arquitectónicos con una implementación limpia y mantenible.

---

[← Anterior: Consenso y minería](3-consensus-and-mining.md) | [📘 Tabla de contenidos](index.md) | [Siguiente: Sincronización temporal →](5-timing-security.md)
