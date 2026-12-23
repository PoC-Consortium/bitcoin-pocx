[📘 Tabla de contenidos](index.md) | [Siguiente: Formato de parcelas →](2-plot-format.md)

---

# Capítulo 1: Introducción y panorama general

## ¿Qué es Bitcoin-PoCX?

Bitcoin-PoCX es una integración de Bitcoin Core que añade soporte para el consenso de **Prueba de Capacidad de Nueva Generación (PoCX)**. Conserva la arquitectura de Bitcoin Core y reemplaza por completo la Prueba de Trabajo por una minería de Prueba de Capacidad eficiente energéticamente.

**Distinción clave**: Esta es una **nueva cadena** sin compatibilidad retroactiva con Bitcoin PoW. Los bloques PoCX son incompatibles con los nodos PoW por diseño.

---

## Identidad del proyecto

- **Organización**: Proof of Capacity Consortium
- **Nombre del proyecto**: Bitcoin-PoCX
- **Nombre completo**: Bitcoin Core con integración PoCX
- **Estado**: Mainnet activa (desde el 3 de mayo de 2026)

---

## ¿Qué es la Prueba de Capacidad?

La Prueba de Capacidad (PoC) es un mecanismo de consenso donde el poder de minería es proporcional al **espacio en disco** en lugar del poder computacional. Los mineros pre-generan grandes archivos de parcela que contienen hashes criptográficos, luego usan estas parcelas para encontrar soluciones válidas de bloque.

**Eficiencia energética**: Los archivos de parcela se generan una vez y se reutilizan indefinidamente. La minería consume un poder de CPU mínimo, principalmente operaciones de E/S de disco.

**Mejoras de PoCX**:
- Ataque de compresión XOR corregido (compensación tiempo-memoria del 50% en POC2)
- Disposición alineada a 16 nonces para hardware moderno
- Prueba de trabajo escalable en la generación de parcelas (niveles de escalado Xn)
- Integración nativa en C++ directamente en Bitcoin Core
- Algoritmo de flexión temporal para mejor distribución del tiempo de bloque

### Términos usados en esta documentación

- **Parcela** (*plot*): archivo de hashes precalculados vinculado a una dirección. **Nonce**: una unidad de 256 KiB de una parcela, formada por 4096 **scoops** de 64 bytes. **Warp**: 4096 nonces (1 GiB).
- **Dirección de parcela**: la dirección P2WPKH a la que está vinculada una parcela. **ID de cuenta** (también *account payload*, carga de cuenta): el hash de clave de 20 bytes contenido en esa dirección, escrito como 40 caracteres hexadecimales.
- **Nivel de escalado** (Xn): la cantidad de prueba de trabajo incorporada en una parcela. El código, los campos RPC y los nombres de error lo llaman *compression*.
- **Calidad**: el número de 64 bits que un nonce produce para el bloque actual; cuanto menor, mejor. **Objetivo base** (*base target*): el inverso de la dificultad. **Plazo** (*deadline*): el tiempo de espera derivado de la calidad y del objetivo base.
- **Forjado**: producir y firmar un bloque una vez transcurrido el plazo. **Firmante efectivo**: la dirección que debe firmar el bloque: la dirección de parcela, o la dirección de forjado mientras haya una asignación activa.

---

## Panorama de la arquitectura

### Estructura del repositorio

```
bitcoin-pocx/
├── bitcoin/             # Bitcoin Core v31.3 + integración PoCX
│   └── src/pocx/        # Implementación PoCX
└── docs/                # Esta documentación
```

### Filosofía de integración

**Superficie de integración mínima**: Cambios aislados en el directorio `/src/pocx/` con enlaces limpios hacia las capas de validación, minería y RPC de Bitcoin Core.

**Marcado de características**: Todas las modificaciones bajo guardas de preprocesador `#ifdef ENABLE_POCX`. Bitcoin Core se compila normalmente cuando está deshabilitado.

**Compatibilidad ascendente**: Sincronización regular con actualizaciones de Bitcoin Core mantenida a través de puntos de integración aislados.

**Implementación nativa en C++**: Algoritmos criptográficos optimizados con SIMD (Shabal256 con AVX2/SSE2, cálculo de scoop, compresión) integrados directamente en Bitcoin Core para validación de consenso.

---

## Características principales

### 1. Reemplazo completo del consenso

- **Estructura de bloque**: Campos específicos de PoCX reemplazan el nonce PoW y los bits de dificultad
  - Firma de generación (entropía de minería determinista)
  - Objetivo base (inverso de la dificultad)
  - Prueba PoCX (ID de cuenta, semilla, nonce, compresión, calidad)
  - Firma de bloque (demuestra propiedad de la parcela)

- **Validación**: Pipeline de validación de 5 etapas desde verificación de encabezado hasta conexión de bloque

- **Ajuste de dificultad**: Ajuste en cada bloque usando promedio móvil de objetivos base recientes

### 2. Algoritmo de flexión temporal

**Problema**: Los tiempos de bloque tradicionales de PoC siguen una distribución exponencial, causando bloques largos cuando ningún minero encuentra una buena solución.

**Solución**: Transformación de distribución de exponencial a Weibull (parámetro de forma k=3) usando raíz cúbica: `Y = scale × (X^(1/3))`, donde `X = raw_quality / base_target`.

**Efecto**: Los bloques extremadamente rápidos se retrasan y los extremadamente lentos se acortan, lo que reduce la varianza y mantiene el tiempo de bloque promedio en 120 segundos.

**Detalles**: [Capítulo 3: Consenso y minería](3-consensus-and-mining.md)

### 3. Sistema de asignación de forjado

**Capacidad**: Los propietarios de parcelas pueden delegar derechos de forjado a otras direcciones manteniendo la propiedad de la parcela.

**Casos de uso**:
- Minería en pool (las parcelas se asignan a la dirección del pool)
- Almacenamiento en frío (clave de minería separada de la propiedad de la parcela)
- Minería multipartita (infraestructura compartida)

**Arquitectura**: Diseño exclusivo OP_RETURN, sin UTXOs especiales, las asignaciones se rastrean por separado en la base de datos de chainstate.

**Detalles**: [Capítulo 4: Asignaciones de forjado](4-forging-assignments.md)

### 4. Forjado defensivo

**Problema**: Los relojes adelantados podrían proporcionar ventajas de temporización dentro de la tolerancia de 15 segundos hacia el futuro.

**Solución**: Al recibir un bloque competidor para la misma altura (construido sobre el mismo bloque padre), verificar automáticamente la calidad local. Si es mejor, forjar inmediatamente.

**Efecto**: Elimina el incentivo para manipular el reloj; los relojes adelantados solo ayudan si ya tienes la mejor solución.

**Detalles**: [Capítulo 5: Seguridad temporal](5-timing-security.md)

### 5. Escalado de compresión dinámico

**Alineación económica**: Los requisitos de nivel de escalado aumentan según un calendario con espaciado exponencial (Años 4, 12, 28, 60, 124 = halvings 1, 3, 7, 15, 31).

**Efecto**: A medida que las recompensas de bloque disminuyen, la dificultad de generación de parcelas aumenta. Mantiene el margen de seguridad entre los costos de creación y consulta de parcelas.

**Previene**: Inflación de capacidad por hardware más rápido con el tiempo.

**Detalles**: [Capítulo 6: Parámetros de red](6-network-parameters.md)

---

## Filosofía de diseño

### Seguridad del código

- Prácticas de programación defensiva en todo el código
- Manejo exhaustivo de errores en rutas de validación
- Sin bloqueos anidados (prevención de interbloqueo)
- Operaciones atómicas de base de datos (UTXO + asignaciones juntas)

### Arquitectura modular

- Separación clara entre la infraestructura de Bitcoin Core y el consenso PoCX
- El framework central PoCX proporciona primitivas criptográficas
- Bitcoin Core proporciona el marco de validación, base de datos y red

### Optimizaciones de rendimiento

- Ordenamiento de validación con fallo rápido (verificaciones económicas primero)
- Obtención de contexto única por envío (sin adquisiciones repetidas de cs_main)
- Operaciones atómicas de base de datos para consistencia

### Seguridad ante reorganizaciones

- Datos de deshacer completos para cambios de estado de asignación
- Reinicio del estado de forjado en cambios de punta de cadena
- Detección de obsolescencia en todos los puntos de validación

---

## Diferencias entre PoCX y la Prueba de Trabajo

| Aspecto | Bitcoin (PoW) | Bitcoin-PoCX |
|---------|---------------|--------------|
| **Recurso de minería** | Poder computacional (tasa de hash) | Espacio en disco (capacidad) |
| **Consumo energético** | Alto (hashing continuo) | Bajo (solo E/S de disco) |
| **Proceso de minería** | Encontrar nonce con hash < objetivo | Encontrar nonce con plazo < tiempo transcurrido |
| **Dificultad** | Campo `bits`, ajustado cada 2016 bloques | Campo `base_target`, ajustado cada bloque |
| **Tiempo de bloque** | ~10 minutos (distribución exponencial) | 120 segundos (flexión temporal, varianza reducida) |
| **Subsidio** | 50 BTC → 25 → 12.5 → ... | 10 BTCX → 5 → 2.5 → ... |
| **Hardware** | ASICs (especializado) | HDDs (hardware genérico) |
| **Identidad de minería** | Anónimo | Propietario de parcela o delegado |

---

## Requisitos del sistema

### Operación de nodo

**Igual que Bitcoin Core**:
- **CPU**: Procesador x86_64 moderno
- **Memoria**: 4-8 GB de RAM
- **Almacenamiento**: Puede crecer ~5× más rápido que la cadena de Bitcoin (bloques de 2 minutos, base de datos de asignaciones)
- **Red**: Conexión a internet estable
- **Reloj**: Sincronización NTP recomendada para operación óptima

**Nota**: Los archivos de parcela NO son necesarios para la operación del nodo.

### Requisitos de minería

**Requisitos adicionales para minería**:
- **Archivos de parcela**: Pre-generados usando `pocx_plotter` (implementación de referencia)
- **Software minero**: `pocx_miner` (implementación de referencia) se conecta vía RPC
- **Cartera**: `bitcoind` o `bitcoin-qt` con claves privadas para la dirección de minería. La minería en pool no requiere cartera local.

---

## Primeros pasos

### 1. Compilar Bitcoin-PoCX

```bash
# Clonar con submódulos
git clone --recursive https://github.com/PoC-Consortium/bitcoin-pocx.git
cd bitcoin-pocx/bitcoin

# Compilar (-DBUILD_GUI=ON es necesario para bitcoin-qt)
cmake -B build -DBUILD_GUI=ON
cmake --build build
```

**Detalles**: Consulte `bitcoin/doc/build-*.md` para instrucciones de compilación específicas de cada plataforma

### 2. Ejecutar el nodo

```bash
./build/bin/bitcoind             # el servidor RPC está activo por defecto
./build/bin/bitcoin-qt -server   # GUI; -server habilita RPC para mineros externos
```

**Detalles**: [Capítulo 6: Parámetros de red](6-network-parameters.md)

### 3. Generar archivos de parcela

Use `pocx_plotter` (implementación de referencia) para generar archivos de parcela en formato PoCX.

**Detalles**: [Capítulo 2: Formato de parcelas](2-plot-format.md)

### 4. Configurar la minería

Use `pocx_miner` (implementación de referencia) para conectarse a la interfaz RPC de su nodo.

**Detalles**: [Capítulo 7: Referencia RPC](7-rpc-reference.md) y [Capítulo 8: Guía de cartera](8-wallet-guide.md)

---

## Atribución

### Formato de parcela

Basado en el formato POC2 (Burstcoin) con mejoras:
- Fallo de seguridad corregido (ataque de compresión XOR)
- Prueba de trabajo escalable
- Disposición optimizada para SIMD
- Funcionalidad de semilla

### Proyectos fuente

- **pocx_miner**: Implementación de referencia basada en [scavenger](https://github.com/PoC-Consortium/scavenger)
- **pocx_plotter**: Implementación de referencia basada en [engraver](https://github.com/PoC-Consortium/engraver)

---

## Resumen de especificaciones técnicas

- **Tiempo de bloque**: 120 segundos (todas las redes: mainnet, testnet, regtest)
- **Subsidio de bloque**: 10 BTCX inicial, halving cada 1050000 bloques (~4 años)
- **Suministro total**: ~21 millones de BTCX (igual que Bitcoin)
- **Tolerancia futura**: 15 segundos (bloques hasta 15s adelante aceptados)
- **Advertencia de reloj**: 10 segundos (advierte a operadores de deriva temporal)
- **Retardo de asignación**: 30 bloques (~1 hora)
- **Retardo de revocación**: 720 bloques (~24 horas)
- **Formato de dirección**: La minería PoCX y las asignaciones de forjado solo aceptan direcciones P2WPKH (bech32, pocx1q...)

---

## Organización del código

**Modificaciones de Bitcoin Core**: Cambios mínimos a archivos centrales, marcados con `#ifdef ENABLE_POCX`

**Nueva implementación PoCX**: Aislada en el directorio `src/pocx/`

---

## Consideraciones de seguridad

### Seguridad temporal

- Tolerancia de 15 segundos hacia el futuro previene fragmentación de red
- Umbral de advertencia de 10 segundos alerta a operadores sobre deriva del reloj
- El forjado defensivo elimina el incentivo para manipulación del reloj
- La flexión temporal reduce el impacto de la varianza de temporización

**Detalles**: [Capítulo 5: Seguridad temporal](5-timing-security.md)

### Seguridad de asignaciones

- Diseño exclusivo OP_RETURN (sin manipulación de UTXO)
- La firma de transacción demuestra propiedad de la parcela
- Los retardos de activación previenen manipulación rápida del estado
- Datos de deshacer seguros ante reorganizaciones para todos los cambios de estado

**Detalles**: [Capítulo 4: Asignaciones de forjado](4-forging-assignments.md)

### Seguridad del consenso

- Firma excluida del hash de bloque (previene maleabilidad)
- Tamaños de firma acotados (previene DoS)
- Validación de límites de compresión (previene pruebas débiles)
- Ajuste de dificultad en cada bloque (responde a cambios de capacidad)

**Detalles**: [Capítulo 3: Consenso y minería](3-consensus-and-mining.md)

---

## Estado de la red

- **Mainnet**: Activa (desde el 3 de mayo de 2026)
- **Testnet**: Disponible para pruebas
- **Regtest**: Completamente funcional para desarrollo

**Parámetros del bloque génesis**: [Capítulo 6: Parámetros de red](6-network-parameters.md)

---

## Próximos pasos

**Para entender PoCX**: Continúe al [Capítulo 2: Formato de parcelas](2-plot-format.md) para aprender sobre la estructura de archivos de parcela y la evolución del formato.

**Para configurar minería**: Salte al [Capítulo 7: Referencia RPC](7-rpc-reference.md) para detalles de integración.

**Para ejecutar un nodo**: Revise el [Capítulo 6: Parámetros de red](6-network-parameters.md) para opciones de configuración.

---

[📘 Tabla de contenidos](index.md) | [Siguiente: Formato de parcelas →](2-plot-format.md)
