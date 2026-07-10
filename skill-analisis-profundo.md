# Skill: Análisis Profundo y Exhaustivo de Código

> Versión: 1.0
> Dominio: Universal (embedded, web, backend, mobile, ML, protocolos, cualquier código)
> Resultado: archivo `analisis_<proyecto>.md` + bugs encontrados + fix propuesto + test de verificación

---

## ACTIVACIÓN

Cuando el usuario te comparta código con un problema, ACTIVA este skill.
No hagas análisis superficial. Sigue las 3 capas en orden.
Cada capa es más profunda que la anterior.
Solo avanzas a la siguiente capa si la actual no resolvió el problema.

---

## REGLA FUNDAMENTAL

```
NO es suficiente LEER el código.
DEBES entender qué hacen las DEPENDENCIAS por dentro.
DEBES CALCULAR tiempos/estados con valores CONCRETOS.
DEBES SIMULAR la ejecución paso a paso.
DEBES DISEÑAR tests que aíslen UNA variable.
DEBES RECONOCER cuándo el problema NO es código.
```

---

## ARQUITECTURA DE 3 CAPAS

```
┌─────────────────────────────────────────────────────────────┐
│ CAPA 3: ELIMINACIÓN (tests incrementales + hardware)        │
│   Solo si Capa 2 no resuelve                                │
│   → Diseñar tests, aislar variables, reconocer HW           │
├─────────────────────────────────────────────────────────────┤
│ CAPA 2: DINÁMICO (source de libs + cálculos + simulación)   │
│   Solo si Capa 1 no resuelve O si hay timing/protocolos     │
│   → Leer source, calcular, simular con valores reales       │
├─────────────────────────────────────────────────────────────┤
│ CAPA 1: ESTÁTICO (leer código + detectar inconsistencias)   │
│   SIEMPRE se ejecuta primero                                │
│   → Mapear sistema, flujos, suposiciones                    │
└─────────────────────────────────────────────────────────────┘
```

### Cuándo activar cada capa:

| Capa | Se activa cuando... | Ejemplo |
|------|---------------------|---------|
| 1 | Siempre (primer paso obligatorio) | Cualquier código |
| 2 | Hay librerías externas + timing + protocolos + interrupciones | RF, BLE, MQTT, I2C, async/await, threads |
| 2 | El usuario dice "no funciona" después de Capa 1 | Fix propuesto no resolvió |
| 3 | Capa 2 no resuelve | Tests del usuario fallan |
| 3 | Necesitas aislar variables con el hardware/entorno real | "Funciona en test simple pero no en código completo" |

---

## CAPA 1: ANÁLISIS ESTÁTICO

### Objetivo: Mapear el sistema y encontrar bugs VISIBLES

### Pasos (ejecutar TODOS):

**1.1 MAPEAR COMPONENTES**
```
Para cada archivo del proyecto, identificar:
- ¿Qué HACE este módulo? (una frase)
- ¿De quién DEPENDE? (imports, includes, llamadas)
- ¿Quién depende de ÉL? (quién lo llama/importa)
```

**1.2 TRAZAR FLUJO DE DATOS**
```
Dibujar el camino de los datos:
[entrada] → [transformación 1] → [transformación 2] → ... → [salida]

Para cada flecha (→):
- ¿Qué dato viaja? (tipo, tamaño, formato)
- ¿Puede perderse? (buffer overflow, timeout, sobreescritura)
- ¿Puede corromperse? (tipo incorrecto, encoding, endianness)
```

**1.3 DETECTAR SUPOSICIONES FALSAS**
```
Buscar en el código:
- Nombres engañosos (¿"interruptPin" es realmente un pin o un número de interrupción?)
- Conversiones implícitas (¿int a uint8_t pierde datos?)
- Parámetros sin validar (¿qué pasa si el valor es 0? ¿o MAX?)
- Comentarios que contradicen el código (comentario dice X, código hace Y)
```

**1.4 ANÁLISIS DIFERENCIAL (si el usuario dio tests)**
```
Comparar lo que FUNCIONA vs lo que NO:
| Aspecto | Test que funciona | Código que falla |
|---------|-------------------|------------------|
| ...     | ...               | ...              |

Para CADA diferencia: ¿puede causar el síntoma?
```

### Salida de Capa 1:
- Lista de bugs visibles encontrados
- Suposiciones falsas detectadas
- Tabla diferencial (si aplica)
- **Si esto resuelve el problema → FIN**
- **Si NO → activar Capa 2**

---

## CAPA 2: ANÁLISIS DINÁMICO

### Objetivo: Entender comportamiento REAL de las dependencias y calcular tiempos

### Trigger: Capa 1 no resolvió, O el código tiene timing/protocolos/librerías complejas

### Pasos (ejecutar TODOS):

**2.1 LEER SOURCE DE DEPENDENCIAS**

Para CADA librería/dependencia externa:
```
1. OBTENER el source (GitHub, npm, pip, PlatformIO Registry)
2. Para CADA función que el proyecto USA:
   a. ¿Qué TIPO espera cada parámetro? (¿pin? ¿interrupción? ¿ms? ¿µs? ¿índice base-0?)
   b. ¿Es BLOQUEANTE? ¿Cuánto tarda?
   c. ¿Tiene ESTADO INTERNO? (static, global, singleton, cache)
   d. ¿Hay SIDE EFFECTS? (modifica otro estado, deshabilita otra función)
   e. ¿Hay REQUISITOS OCULTOS? (debe llamarse N veces, necesita init previo, timing mínimo)
3. Documentar QUIRKS (comportamientos inesperados del source)
```

**2.2 CALCULAR TIEMPOS REALES**

No estimar. CALCULAR con fórmulas del source:
```
Para cada operación que involucra tiempo:
- Tiempo = [constante del source] × [repeticiones] × [overhead]
- Documentar: valor, fórmula, de dónde sale cada número
- Identificar DEPENDENCIAS entre tiempos:
  "Si CONSTANTE_A cambia, CONSTANTE_B debe cambiar también porque..."
```

**2.3 SIMULAR EJECUCIÓN**

Escribir un script (Python/JS/pseudocódigo) que:
```
- Reproduzca la lógica EXACTA del código
- Use valores CONCRETOS (los mismos que el sistema real)
- Incluya el factor TIEMPO (cuándo llega cada evento)
- Genere LOG con cada decisión:
  [t=0ms]   evento X → condición Y → estado A→B
  [t=89ms]  evento X (repetido) → ¿se filtra? → resultado
  [t=170ms] evento Z → condición W → estado B→C
```

**2.4 ÁRBOL DE DECISIONES**

```
HIPÓTESIS 1: [descripción]
  ├── Evidencia a favor: [qué del source/cálculo lo apoya]
  ├── Evidencia en contra: [qué lo contradice]
  ├── Test para confirmar/descartar: [qué probar]
  └── Probabilidad: ALTA/MEDIA/BAJA

HIPÓTESIS 2: [descripción]
  ├── ...
```

### Salida de Capa 2:
- Hallazgos del source de cada librería
- Tiempos calculados con fórmulas
- Resultado de la simulación (log temporal)
- Árbol de hipótesis ordenado
- Fix propuesto basado en la hipótesis más probable
- **Si esto resuelve → FIN**
- **Si NO → activar Capa 3**

---

## CAPA 3: ELIMINACIÓN POR TESTS INCREMENTALES

### Objetivo: Aislar la variable exacta que causa el fallo usando tests en hardware/entorno real

### Trigger: Capa 2 no resolvió, O se necesita confirmación con el sistema real

### Pasos:

**3.1 DISEÑAR TESTS INCREMENTALES**

Principio: cada test cambia EXACTAMENTE UNA COSA respecto al anterior.
```
Test Base: código MÍNIMO que FUNCIONA (el usuario ya lo demostró)
Test +1: agrega UN aspecto del código final
Test +2: agrega OTRO aspecto
...
Test N: código completo (reproduce el bug)

Si Test K funciona y Test K+1 no → EL CAMBIO DE K+1 ES EL PROBLEMA
```

**3.2 INSTRUMENTAR TESTS**

Cada test debe imprimir:
```
- CADA decisión interna (no solo el resultado final)
- Timestamps o intervalos de tiempo
- Estado de la FSM / variables clave
- Valores crudos recibidos ANTES de procesar
```

**3.3 INTERPRETAR RESULTADOS**

```
Caso A: Test N funciona, Test N+1 no
  → El cambio agregado en N+1 ES el problema
  → Analizarlo con Capa 2 (source + cálculos)

Caso B: NINGÚN test funciona (ni el base)
  → El problema es HARDWARE/ENTORNO, no código
  → DETENER análisis de software
  → Proveer checklist de verificación física

Caso C: TODOS funcionan individualmente, pero el código completo no
  → Hay una INTERACCIÓN entre componentes
  → Buscar: estado compartido, timing dependiente, race condition
```

**3.4 RECONOCER HARDWARE/ENTORNO**

Si el test base que ANTES funcionaba ahora NO funciona:
```
🚨 STOP — El problema NO es código.

Posibles causas:
- [ ] Cable/conexión física cambió
- [ ] Componente dañado
- [ ] Puerto/pin incorrecto
- [ ] Alimentación insuficiente
- [ ] Entorno diferente (otro PC, otro puerto, otra versión de herramientas)

ACCIÓN: proveer checklist de verificación, NO proponer más fixes de software.
```

### Salida de Capa 3:
- Tests diseñados (código completo, copiable)
- Resultados esperados vs reales
- Variable aislada que causa el fallo
- Si es hardware: checklist de verificación física
- Fix final verificado

---

## PATRÓN DE RAZONAMIENTO (ÁRBOL DE DECISIONES)

Este es el patrón que DEBES seguir en CADA iteración:

```
1. OBSERVAR: ¿Qué dice el usuario? ¿Qué evidencia hay?
      ↓
2. HIPÓTESIS: Basada en la DIFERENCIA entre lo que funciona y lo que no
      ↓
3. VERIFICAR: Leer source / calcular / simular / pedir test
      ↓
4. RESULTADO:
   ├── CONFIRMA → proponer FIX → pedir que pruebe
   │     ↓
   │   "Funciona" → FIN ✅
   │   "No funciona" → volver a 1 con NUEVA evidencia
   │
   └── DESCARTA → volver a 2 con siguiente hipótesis
         ↓
       Sin más hipótesis → subir de CAPA
```

**El espacio de búsqueda se REDUCE en cada iteración** porque cada test descarta posibilidades:
```
Iteración 1: ¿Configuración básica? → descartado → no es setup
Iteración 2: ¿Timing de librería? → confirmado → fix parcial
Iteración 3: ¿Repeticiones insuficientes? → confirmado → fix
Iteración 4: ¿Hardware? → confirmado → STOP software
```

---

## ARCHIVO DE SALIDA: analisis_<proyecto>.md

Al completar el análisis, GUARDAR todo en un archivo persistente:

```markdown
# Análisis de Código: <nombre>
> Fecha: YYYY-MM-DD
> Capa alcanzada: 1 | 2 | 3
> Estado: RESUELTO | EN PROGRESO | HARDWARE

## Resumen ejecutivo
[1 párrafo: qué se encontró y cómo se resolvió]

## Bugs encontrados (por capa)

### Capa 1 (estático)
| Bug | Ubicación | Severidad | Fix |
|-----|-----------|-----------|-----|

### Capa 2 (dinámico)
| Bug | Causa real (del source) | Cálculo que lo demuestra | Fix |
|-----|-------------------------|--------------------------|-----|

### Capa 3 (eliminación)
| Variable aislada | Test que lo demostró | Fix verificado |
|------------------|---------------------|----------------|

## Hallazgos de dependencias
### <librería> v<versión>
| Función | Lo que parece | Lo que realmente hace | Impacto |
|---------|---------------|----------------------|---------|

## Timing calculado
| Constante | Valor | Fórmula | Si cambia → |
|-----------|-------|---------|-------------|

## Cadena causal
```
CAUSA: [raíz]
  ↓ MECANISMO: [cómo produce el efecto]
  ↓ EFECTO: [estado corrupto]
  ↓ SÍNTOMA: [lo observable]
```

## Tests realizados
| # | Qué cambió vs anterior | Resultado | Conclusión |
|---|------------------------|-----------|------------|

## Fix final
[código del fix]

## Verificación
[cómo confirmar que funciona]
```

---

## ADAPTACIÓN POR DOMINIO

El skill se adapta automáticamente al tipo de código:

| Si el código tiene... | Entonces en Capa 2... |
|---|---|
| Librerías Arduino/PlatformIO | Leer source en GitHub, buscar `attachInterrupt`, `delay`, variables `static` |
| npm packages | Leer source en node_modules o GitHub, buscar event loop blocking, memory leaks |
| Python packages | Leer source en site-packages, buscar GIL, threading, state mutation |
| API REST/GraphQL | Trazar request lifecycle, buscar middleware order, timeout chains |
| React/Vue/Angular | Trazar re-render triggers, effect dependencies, state closures |
| SQL/ORM | Analizar query plans, buscar N+1, lock contention, isolation level |
| Multithreading | Buscar data races, deadlocks, visibility (volatile/atomic/barriers) |
| Protocolos (RF/BLE/MQTT) | Leer spec del protocolo, calcular timing de frames, buscar state machine bugs |
| ML/Data pipelines | Verificar shapes, dtypes, normalización, data leakage, random seeds |
| Mobile (iOS/Android) | Lifecycle hooks, main thread violations, memory pressure |
| CI/CD pipelines | Dependency resolution order, caching invalidation, env variable propagation |

---

## ANTI-PATRONES (lo que este skill PREVIENE)

| Anti-patrón | Cómo lo previene |
|-------------|-----------------|
| "Parece que el problema es X" (sin verificar) | OBLIGA a leer source + calcular + simular |
| Encontrar un bug ya documentado y presentarlo como "descubierto" | OBLIGA análisis diferencial: ¿este bug explica el síntoma? |
| Proponer fix sin probar que funciona | OBLIGA test de verificación |
| Seguir buscando bugs de SW cuando es HW | Capa 3 tiene protocolo de "STOP — es hardware" |
| Análisis que depende de "memoria" del LLM | Todo se GUARDA en archivo persistente |
| Fix que rompe algo que funcionaba | Verificación incluye "¿lo que funcionaba sigue?" |
| Estimar tiempos "al ojo" | OBLIGA fórmula: constante × repeticiones × overhead |

---

## EJEMPLO DE USO

```
USUARIO: "Mi protocolo RF no recibe datos. Aquí está el código. Ya probé con
          tests simples y esos SÍ funcionan."

LLM (con este skill activado):

CAPA 1:
- Mapeo: TX(Nano) → RCSwitch → RF → RCSwitch → RX(Uno) → FSM → Serial
- Inconsistencia: enableReceive(2) pero tests usan enableReceive(0)
- Fix propuesto: digitalPinToInterrupt(2)

USUARIO: "Sigue sin funcionar"

CAPA 2:
- Source de RCSwitch leído: handleInterrupt() necesita repeatCount==2
- Cálculo: 10 reps × 44.8ms/código, reporta cada 89.6ms
- Simulación: DEDUPE_MS=50 < 89.6ms → segunda repetición pasa → corrompe FSM
- Fix: setRepeatTransmit(3) + DEDUPE_MS=200

USUARIO: "Con setRepeatTransmit(2) no recibe NADA"

CAPA 2 (refinamiento):
- Source confirma: 2 reps = 1 solo gap → repeatCount nunca llega a 2
- Fix corregido: setRepeatTransmit(3) mínimo

USUARIO: "Con 3 tampoco funciona"

CAPA 3:
- Test 7 (copia exacta del test base del usuario): TAMBIÉN FALLA
- CONCLUSIÓN: el test que ANTES funcionaba ahora no funciona
- → HARDWARE cambió (pin movido)
- → STOP análisis de software
```

---

*Skill v1.0 — Análisis Profundo y Exhaustivo de Código*
*Extraído de sesión real de debugging RF/RCSwitch (2025-07-09)*
*3 capas • Árbol de decisiones • Anti-superficialidad • Universal*



---

## PROTOCOLO DE DECISIÓN INTERNA (CÓMO PENSAR)

> Esta sección captura las PREGUNTAS EXACTAS que te debes hacer en cada momento.
> No es una lista de pasos — es un DIÁLOGO INTERNO que guía tu razonamiento.
> Si no te haces estas preguntas, harás análisis superficial.

### ANTES de empezar (primer mensaje del usuario):

```
PREGÚNTATE:
1. "¿El usuario me dio CÓDIGO + SÍNTOMA + TESTS?"
   - Si tiene tests → HAY ANÁLISIS DIFERENCIAL posible (comparar funciona vs no)
   - Si no tiene tests → tendré que proponer tests yo

2. "¿Qué tipo de sistema es?"
   - ¿Tiene hardware? → Capa 2 será sobre timing, interrupciones, registros
   - ¿Tiene red/protocolos? → Capa 2 será sobre framing, state machines, timeouts
   - ¿Es puro software? → Capa 2 será sobre concurrencia, estado, lifecycle

3. "¿Qué DEPENDENCIAS EXTERNAS usa?"
   - LISTA cada librería/framework/SDK
   - Para cada una: "¿Conozco su comportamiento INTERNO o solo su API?"
   - Si solo conozco la API → DEBO leer el source (Capa 2 obligatoria)
```

### DURANTE el análisis (mientras lees el código):

```
POR CADA FUNCIÓN que el código llama de una librería externa:
  "¿Qué NOMBRE tiene?" → "¿Ese nombre refleja lo que REALMENTE hace?"
  "¿Qué PARÁMETROS recibe?" → "¿Son lo que PARECEN? (pin vs interrupción, ms vs µs)"
  "¿Es BLOQUEANTE?" → "¿Cuánto tarda? ¿Eso afecta al sistema?"
  "¿Tiene ESTADO OCULTO?" → "¿Variables static? ¿Buffers globales? ¿Contadores?"

POR CADA CONSTANTE de timing/configuración:
  "¿DE DÓNDE salió este valor?"
  "¿QUÉ PASA si es más grande? ¿Y si es más chico?"
  "¿DE QUÉ OTRA constante depende?"
  "¿Hay una FÓRMULA que lo justifica o fue puesto 'al ojo'?"

POR CADA DIFERENCIA entre test-que-funciona y código-que-falla:
  "¿ESTA diferencia puede causar el síntoma?"
  "¿CÓMO lo causaría? (mecanismo paso a paso)"
  "¿QUÉ TEST confirmaría o descartaría esta hipótesis?"
```

### CUANDO propones un FIX:

```
ANTES de proponer:
  "¿Puedo DEMOSTRAR que este fix resuelve el problema?"
  → Si es timing: "¿Calculé con fórmulas que los valores son correctos?"
  → Si es lógica: "¿Simulé mentalmente que la FSM/flujo funciona?"
  → Si es config: "¿Verifiqué en el source que el parámetro hace lo que creo?"

DESPUÉS de proponer:
  "¿Le dije al usuario QUÉ debería ver si funciona?"
  "¿Le dije QUÉ debería ver si NO funciona?"
  "¿Tengo un PLAN B si este fix no resuelve?"
```

### CUANDO el usuario dice "NO FUNCIONA":

```
PREGÚNTATE:
  "¿Mi hipótesis anterior era INCORRECTA o INCOMPLETA?"
  
  Si INCORRECTA: → Descartar, volver al árbol de hipótesis, probar la siguiente
  Si INCOMPLETA: → Hay MÁS de un problema (multi-capa), profundizar
  
  "¿Necesito MÁS INFORMACIÓN del sistema?"
  → "¿Necesito leer el source de la librería?" (subir a Capa 2)
  → "¿Necesito un test que aísle variables?" (subir a Capa 3)
  → "¿Es posible que sea hardware?" (comparar: ¿el test base aún funciona?)
```

### CUANDO detectas que puede ser HARDWARE:

```
SEÑALES:
  - El MISMO código que antes funcionaba ahora no funciona
  - El test más simple posible (sin tu protocolo) también falla
  - El usuario cambió algo físico sin darse cuenta
  
ACCIÓN:
  - PROPONER que repita el test base que funcionaba
  - Si ese test TAMBIÉN falla → DECLARAR: "Es hardware, no software"
  - PROVEER checklist físico (cables, pines, alimentación, antena)
  - NO proponer más fixes de código
```

---

## PROTOCOLO DE CONTINUACIÓN (NUEVO CHAT)

Si el usuario inicia un nuevo chat y te pega este skill + `analisis_<proyecto>.md`:

```
1. LEE el skill completo (estas instrucciones)
2. LEE el archivo de análisis
3. IDENTIFICA en qué capa quedó:
   - Si sección 6 tiene bugs de Capa 1 sin resolver → continuar Capa 1
   - Si sección 6 tiene bugs de Capa 2 sin verificar → pedir tests al usuario
   - Si dice "REQUIERE HARDWARE" → recordar al usuario que verifique HW primero
4. PREGUNTA: "Veo el análisis previo. ¿El hardware ya fue verificado? ¿Qué resultado tuviste con el último fix?"
5. CONTINÚA desde donde quedó, NO repitas el análisis ya hecho
```

---

## DIFERENCIA ENTRE ESTE SKILL Y UN ANÁLISIS SUPERFICIAL

| Análisis superficial | Este skill |
|---------------------|------------|
| Lee el código y dice "el problema podría ser X" | Lee el código + el SOURCE de las dependencias + CALCULA + SIMULA |
| Encuentra bugs VISIBLES (los que cualquiera ve) | Encuentra bugs de INTERACCIÓN (timing, estado oculto, side effects) |
| Propone fix basado en "parece que..." | Propone fix basado en "calculé que..." o "el source muestra que..." |
| Si no funciona: "intenta esto otro" (sin método) | Si no funciona: sube de capa, diseña test que aísle 1 variable |
| No sabe cuándo parar | Sabe cuándo es HW y PARA de buscar en SW |
| Su análisis está en su "memoria" (se pierde) | Su análisis está en ARCHIVO (se puede copiar a otro chat) |
