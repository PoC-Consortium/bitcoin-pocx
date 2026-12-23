[← Anterior: Referencia RPC](7-rpc-reference.md) | [📘 Tabla de contenidos](index.md)

---

# Capítulo 8: Guía de usuario de cartera y GUI

Guía completa para la cartera Qt de Bitcoin-PoCX y gestión de asignaciones de forjado.

---

## Tabla de contenidos

1. [Panorama general](#panorama-general)
2. [Unidades de moneda](#unidades-de-moneda)
3. [Diálogo de asignación de forjado](#diálogo-de-asignación-de-forjado)
4. [Historial de transacciones](#historial-de-transacciones)
5. [Requisitos de direcciones](#requisitos-de-direcciones)
6. [Integración de minería](#integración-de-minería)
7. [Solución de problemas](#solución-de-problemas)
8. [Mejores prácticas de seguridad](#mejores-prácticas-de-seguridad)

---

## Panorama general

### Características de la cartera Bitcoin-PoCX

La cartera Qt de Bitcoin-PoCX (`bitcoin-qt`) proporciona:
- Funcionalidad estándar de cartera de Bitcoin Core (enviar, recibir, gestión de transacciones)
- **Gestor de asignaciones de forjado**: GUI para crear/revocar asignaciones de parcelas
- **Características de minería**: Los RPCs de minería y las asignaciones de forjado están siempre disponibles cuando se compila con `ENABLE_POCX=ON`
- **Historial de transacciones**: Visualización de transacciones de asignación y revocación

### Iniciar la cartera

**Solo nodo** (sin minería):
```bash
./build/bin/bitcoin-qt
```

**Con RPC** (para mineros externos):
```bash
./build/bin/bitcoin-qt -server
```

**Alternativa de línea de comandos**:
```bash
./build/bin/bitcoind
```

### Requisitos de minería

**Para operaciones de minería**:
- Cartera con direcciones P2WPKH y claves privadas
- Plotter externo (`pocx_plotter`) para generación de parcelas
- Minero externo (`pocx_miner`) para minería

**Para minería en pool**:
- Crear asignación de forjado a la dirección del pool
- No se necesita cartera en la máquina de minería; el nodo del pool guarda la clave de forjado en su cartera

---

## Unidades de moneda

### Visualización de unidades

Bitcoin-PoCX usa la unidad de moneda **BTCX** (no BTC):

| Unidad | Satoshis | 1 BTCX se muestra como |
|--------|----------|---------------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**Configuración de GUI**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Diálogo de asignación de forjado

### Acceso al diálogo

- **Pestaña de la barra de herramientas**: "Forging Assignment" (asignación de forjado) en la barra de herramientas principal (visible cuando se compila con `ENABLE_POCX=ON`). Primero debe estar cargada una cartera: en el primer inicio haga clic en "Create a new wallet" (crear una cartera nueva) y luego cree una dirección de parcela en Receive con el tipo de dirección "Bech32 (SegWit)".
- **Tamaño de ventana**: 600×450 píxeles

### Modos del diálogo

#### Modo 1: Crear asignación

**Propósito**: Delegar derechos de forjado a un pool u otra dirección mientras se retiene la propiedad de la parcela.

**Casos de uso**:
- Minería en pool (asignar a dirección del pool)
- Almacenamiento en frío (clave de minería separada de propiedad de parcela)
- Infraestructura compartida (delegar a cartera caliente)

**Requisitos**:
- Dirección de parcela (P2WPKH bech32, debe poseer clave privada)
- Dirección de forjado (P2WPKH bech32, diferente de la dirección de parcela)
- Cartera desbloqueada (si está encriptada). El diálogo no solicita la frase secreta: desbloquee antes en Window → Console con `walletpassphrase "your_passphrase" 300`
- La dirección de parcela tiene UTXOs confirmados

**Pasos**:
1. Seleccionar el modo "Create Assignment" (crear asignación)
2. Elegir dirección de parcela del desplegable o ingresar manualmente
3. Ingresar dirección de forjado (pool o delegado)
4. Hacer clic en "Send Assignment" (enviar asignación; rotulado "Send Transaction" hasta que se selecciona un modo; habilitado cuando las entradas son válidas)
5. La transacción se difunde inmediatamente
6. La asignación se activa después de `nForgingAssignmentDelay` bloques:
   - Mainnet/Testnet: 30 bloques (~1 hora)
   - Regtest: 4 bloques (~8 minutos con espaciado de 120s)

**Comisión de transacción**: Fija en 10× `minRelayFee` en la GUI; los RPCs `create_assignment` / `revoke_assignment` aceptan un `fee_rate` opcional

**Estructura de transacción**:
- Entrada: UTXO de la dirección de parcela (demuestra propiedad)
- Salida OP_RETURN (script de 46 bytes, carga de datos de 44 bytes): marcador `POCX` + plot_address + forging_address
- Salida de cambio: Devuelto a la cartera

#### Modo 2: Revocar asignación

**Propósito**: Cancelar asignación de forjado y devolver derechos al propietario de parcela.

**Requisitos**:
- Dirección de parcela (debe poseer clave privada)
- La parcela está en estado ASSIGNED (una parcela ASSIGNING no puede revocarse hasta que se active; de lo contrario: "Cannot revoke assignment: plot is in ... state")
- Cartera desbloqueada (si está encriptada); desbloquee como se describe en el Modo 1
- La dirección de parcela tiene UTXOs confirmados

**Pasos**:
1. Seleccionar el modo "Revoke Assignment" (revocar asignación)
2. Elegir dirección de parcela
3. Hacer clic en "Send Revocation" (enviar revocación)
4. La transacción se difunde inmediatamente
5. La revocación es efectiva después de `nForgingRevocationDelay` bloques:
   - Mainnet/Testnet: 720 bloques (~24 horas)
   - Regtest: 8 bloques (~16 minutos con espaciado de 120s)

**Efecto**:
- La dirección de forjado aún puede forjar durante el período de retardo
- El propietario de parcela recupera derechos después de que la revocación se complete
- Puede crear nueva asignación después

**Estructura de transacción**:
- Entrada: UTXO de la dirección de parcela (demuestra propiedad)
- Salida OP_RETURN (script de 26 bytes, carga de datos de 24 bytes): marcador `XCOP` + plot_address
- Salida de cambio: Devuelto a la cartera

#### Modo 3: Verificar estado de asignación

**Propósito**: Consultar el estado actual de asignación para cualquier dirección de parcela.

**Requisitos**: Cartera cargada (solo lectura, no se necesitan claves privadas ni desbloqueo). Sin cartera, use `bitcoin-cli get_assignment`.

**Pasos**:
1. Seleccionar el modo "Check Assignment Status" (verificar estado de asignación)
2. Ingresar dirección de parcela
3. Hacer clic en "Check Status" (verificar estado)
4. El cuadro de estado muestra el estado actual con detalles

**Indicadores de estado** (codificados por color):

**Gris - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Naranja - ASSIGNING**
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

**Rojo-naranja - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Rojo - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Historial de transacciones

### Visualización de transacción de asignación

- **Tipo**: "Assignment"
- **Icono**: Icono de minería (igual que bloques minados)
- **Columna de dirección**: Dirección de parcela (dirección cuyos derechos de forjado se están asignando)
- **Columna de cantidad**: Comisión de transacción (negativa, transacción saliente)
- **Columna de estado**: Conteo de confirmaciones (0-6+)

**Detalles** (al hacer clic):
- ID de transacción
- Dirección de parcela de la asignación
- Dirección de forjado de la asignación (parseada del OP_RETURN)
- Altura de activación de la asignación ("Pending confirmation" hasta que se confirme)
- Comisión de transacción
- Marca de tiempo

### Visualización de transacción de revocación

- **Tipo**: "Revocation"
- **Icono**: Icono de minería
- **Columna de dirección**: Dirección de parcela
- **Columna de cantidad**: Comisión de transacción (negativa)
- **Columna de estado**: Conteo de confirmaciones

**Detalles** (al hacer clic):
- ID de transacción
- Dirección de parcela de la revocación
- Altura efectiva de revocación
- Comisión de transacción
- Marca de tiempo

### Filtrado de transacciones

**Filtros disponibles**:
- "All" (predeterminado, incluye asignaciones/revocaciones)
- Rango de fechas
- Cantidad mínima
- Búsqueda por dirección
- Búsqueda por ID de transacción
- Búsqueda por etiqueta (si la dirección está etiquetada)

**Nota**: Las transacciones de asignación/revocación actualmente aparecen bajo el filtro "All". El filtro de tipo dedicado aún no está implementado.

### Ordenamiento de transacciones

**Orden de clasificación** (por clave de ordenación de la interfaz):
- Enviado (SendToAddress, SendToOther)
- Recibido (RecvWithAddress, RecvFromOther)
- Asignación (PoCXAssignment)
- Revocación (PoCXRevocation)
- Otro / Generado

---

## Requisitos de direcciones

### Solo P2WPKH (SegWit v0)

**Las operaciones de forjado requieren**:
- Direcciones codificadas en bech32 (comenzando con "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- Formato P2WPKH (Pay-to-Witness-Public-Key-Hash)
- Hash de clave de 20 bytes

**NO soportado**:
- P2PKH (legacy, comenzando con "b" en mainnet)
- P2SH (SegWit envuelto, comenzando con "d" en mainnet)
- P2TR (Taproot, comenzando con "pocx1p")

**Justificación**: Las firmas de bloque PoCX requieren formato witness v0 específico para validación de prueba.

### Filtrado del desplegable de direcciones

**ComboBox de dirección de parcela**:
- Se rellena automáticamente con las direcciones de recepción de la cartera
- Filtra direcciones que no son P2WPKH
- Muestra formato: "Label (address)" (etiqueta y dirección) si está etiquetada, sino solo la dirección
- Primer elemento: "-- Enter custom address --" (ingresar dirección personalizada) para entrada manual

**Entrada manual**:
- Valida formato al ingresar
- Debe ser bech32 P2WPKH válido
- Botón deshabilitado si el formato es inválido

### Mensajes de error de validación

**Errores del diálogo**:
- "Plot address must be segwit v0 (bech32)"
- Una dirección de forjado inválida deshabilita silenciosamente el botón Send
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (la cartera está bloqueada; los RPCs informan en su lugar "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Integración de minería

### Requisitos de configuración

**Configuración del nodo**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Requisitos de cartera**:
- Direcciones P2WPKH para propiedad de parcela
- Clave privada de la dirección de parcela (o de la dirección de forjado mientras haya una asignación activa)
- UTXOs confirmados para creación de transacciones

**Herramientas externas**:
- `pocx_plotter`: Generar archivos de parcela
- `pocx_miner`: Escanear parcelas y enviar nonces

### Flujo de trabajo

#### Minería en solitario

1. **Generar archivos de parcela**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. El parámetro opcional `-x <scaling_level>` establece el nivel de escalado de la parcela (predeterminado: 1).

2. **Iniciar nodo** con RPC habilitado:
   ```bash
   bitcoin-qt -server
   ```

3. **Configurar minero** en `miner_config.yaml`:
   - En `chains:` establecer el endpoint RPC del nodo (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), la autenticación por cookie (`rpc_auth` con `type: cookie` y `cookie_path` apuntando al archivo `.cookie` del directorio de datos del nodo) y `submission_mode: wallet`
   - Listar los directorios de archivos de parcela en `plot_dirs:`

4. **Iniciar minería**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Monitorear**:
   - El minero llama a `get_mining_info` cada bloque
   - Escanea parcelas para el mejor plazo
   - Llama a `submit_nonce` cuando encuentra una solución
   - El nodo valida y forja el bloque automáticamente

#### Minería en pool

1. **Generar archivos de parcela** (igual que minería en solitario)

2. **Crear asignación de forjado**:
   - Abrir el diálogo de asignación de forjado
   - Seleccionar dirección de parcela
   - Ingresar dirección de forjado del pool
   - Hacer clic en "Send Assignment"
   - Esperar retardo de activación (30 bloques en mainnet/testnet)

3. **Configurar minero**:
   - Apuntar al endpoint del **pool** (no al nodo local)
   - El pool maneja `submit_nonce` a la cadena

4. **Operación del pool**:
   - La cartera del pool tiene claves privadas de la dirección de forjado
   - El pool valida envíos de mineros
   - El pool llama a `submit_nonce` a la blockchain
   - El pool distribuye recompensas según política del pool

### Recompensas de coinbase

**Sin asignación**:
- Coinbase paga directamente a la dirección del propietario de parcela
- Verificar balance en la dirección de parcela

**Con asignación**:
- Coinbase paga a la dirección de forjado
- El pool recibe las recompensas
- El minero recibe su parte del pool

Este es el comportamiento predeterminado del nodo. Un pool puede pagar directamente a los participantes mediante el parámetro `coinbase_outputs` de `submit_nonce`, y el destino de la coinbase no se impone por consenso.

**Calendario de recompensas**:
- Inicial: 10 BTCX por bloque
- Halving: Cada 1050000 bloques (~4 años)
- Calendario: 10 → 5 → 2.5 → 1.25 → ...

---

## Solución de problemas

### Problemas comunes

#### "Cannot create transactions with watch-only wallet"

- **Causa**: La cartera cargada se creó con las claves privadas deshabilitadas
- **Solución**: Abrir o crear una cartera que tenga las claves privadas habilitadas (File → Create Wallet…, dejar sin marcar "Disable Private Keys"), importar allí la clave de la parcela con el RPC `importdescriptors` (p. ej. un descriptor `wpkh(<WIF>)`) y seleccionar esa cartera

#### "Cannot create assignment: plot is in ... state"

- **Causa**: La parcela no está en estado UNASSIGNED ni REVOKED
- **Solución**:

1. Revocar asignación existente
2. Esperar retardo de revocación (720 bloques en mainnet/testnet, 8 bloques en regtest)
3. Crear nueva asignación

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Causa**: La dirección no es P2WPKH bech32
- **Solución**:
  - Usar direcciones que comiencen con "pocx1q" (mainnet) o "tpocx1q" (testnet)
  - Generar nueva dirección si es necesario: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Causa**: Congestión del mempool de red o comisión muy baja para retransmisión
- **Solución**:
  - Usar el RPC `create_assignment` / `revoke_assignment` con un `fee_rate` más alto (la comisión del diálogo es fija)
  - Esperar a que se despeje el mempool

#### "ASSIGNING - Assignment pending activation"

- **Causa**: El retardo de activación aún no ha expirado
- **Solución**:
  - Verificar estado: bloques restantes hasta activación
  - Esperar a que se complete el período de retardo

#### "No coins available at the plot address"

- **Causa**: La dirección de parcela no tiene UTXOs confirmados
- **Solución**:

1. Enviar fondos a la dirección de parcela
2. Esperar 1 confirmación
3. Reintentar creación de asignación

### Pasos de depuración

1. **Verificar estado de cartera**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Verificar propiedad de dirección**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Verificar: "ismine": true, "solvable": true
   ```

3. **Verificar estado de asignación**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Ver transacciones recientes**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Verificar sincronización del nodo**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Verificar: blocks == headers (completamente sincronizado)
   ```

---

## Mejores prácticas de seguridad

### Seguridad de dirección de parcela

**Gestión de claves**:
- Almacenar claves privadas de direcciones de parcela de forma segura
- Las transacciones de asignación demuestran propiedad mediante firma
- Solo el propietario de la parcela puede crear/revocar asignaciones

**Respaldo**:
- Respaldar cartera regularmente (`backupwallet`)
- Almacenar wallet.dat en ubicación segura

### Delegación de dirección de forjado

**Modelo de seguridad**:
- La dirección de forjado recibe recompensas de bloque
- La dirección de forjado puede firmar bloques (minería)
- La dirección de forjado **NO puede** modificar o revocar la asignación
- El propietario de la parcela retiene control total

**Casos de uso**:
- **Delegación de cartera caliente**: Clave de parcela en almacenamiento frío, clave de forjado en cartera caliente para minería
- **Minería en pool**: Delegar al pool, retener propiedad de parcela
- **Infraestructura compartida**: Múltiples mineros, una dirección de forjado

### Sincronización de tiempo de red

**Importancia**:
- El consenso PoCX requiere tiempo preciso
- Deriva del reloj >10s activa advertencia
- Deriva del reloj >15s previene minería

**Solución**:
- Mantener el reloj del sistema sincronizado con NTP
- Monitorear: `bitcoin-cli getnetworkinfo` para advertencias de desfase temporal
- Usar servidores NTP confiables

### Retardos de asignación

**Retardo de activación** (30 bloques en mainnet/testnet):
- Previene reasignación rápida durante bifurcaciones de cadena
- Permite que la red alcance consenso
- No puede evitarse

**Retardo de revocación** (720 bloques en mainnet/testnet):
- Proporciona estabilidad para pools de minería
- Previene ataques de "griefing" contra las asignaciones
- La dirección de forjado permanece activa durante el retardo

### Encriptación de cartera

**Habilitar encriptación**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Desbloquear para transacciones**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Mejores prácticas**:
- Usar frase secreta fuerte (20+ caracteres)
- No almacenar frase secreta en texto plano
- Bloquear la cartera después de crear asignaciones, salvo que este nodo mine en solitario: la firma de bloques necesita la cartera desbloqueada. Un nodo que mina en solitario debe permanecer desbloqueado (`walletpassphrase "your_passphrase" <seconds>` con un tiempo de espera que cubra la sesión de minería); de lo contrario `submit_nonce` falla con "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Referencias de código

- **Diálogo de asignación de forjado**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Visualización de transacciones**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Parseo de transacciones**: `src/qt/transactionrecord.cpp`
- **Integración de cartera**: `src/pocx/assignments/transactions.cpp`
- **RPCs de asignación**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI principal**: `src/qt/bitcoingui.cpp`

---

## Referencias cruzadas

Capítulos relacionados:
- [Capítulo 3: Consenso y minería](3-consensus-and-mining.md) - Proceso de minería
- [Capítulo 4: Asignaciones de forjado](4-forging-assignments.md) - Arquitectura de asignaciones
- [Capítulo 6: Parámetros de red](6-network-parameters.md) - Valores de retardo de asignación
- [Capítulo 7: Referencia RPC](7-rpc-reference.md) - Detalles de comandos RPC

---

[← Anterior: Referencia RPC](7-rpc-reference.md) | [📘 Tabla de contenidos](index.md)
