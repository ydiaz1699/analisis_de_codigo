# Guía: Crecimiento de Código — De Prototipo a Producción

> Patrón universal para hacer crecer cualquier código básico de forma metódica,
> sin romperlo en el proceso.

---

## El Problema

Tienes un código básico que **funciona**. Quieres hacerlo más robusto, más completo, más profesional. Le agregas cosas y **deja de funcionar**. ¿Por qué?

Porque cada nivel de complejidad requiere entender una **capa más profunda** del sistema. Si subes de nivel sin entender esa capa, el código se rompe de formas invisibles.

---

## Los 3 Niveles de Todo Código

```
┌─────────────────────────────────────────────────────────────┐
│ NIVEL 3: CALIBRADO CON EL SISTEMA REAL                       │
│   Parámetros ajustados, source de libs leído, tests reales  │
│   "Funciona de forma predecible y confiable"                 │
├─────────────────────────────────────────────────────────────┤
│ NIVEL 2: ROBUSTO (estructura + integridad + errores)         │
│   Protocolos, FSM, CRC, timeouts, retry, validación         │
│   "Diseñado para ser profesional" (pero puede no funcionar) │
├─────────────────────────────────────────────────────────────┤
│ NIVEL 1: FUNCIONAL MÍNIMO                                    │
│   Código simple, hardcoded, sin estructura                   │
│   "Funciona para probar que el hardware/API/librería existe" │
└─────────────────────────────────────────────────────────────┘
```

---

## Nivel 1 → Nivel 2: Qué agregar

### Checklist de crecimiento (aplicar en orden)

```
□ ESTRUCTURA
  - [ ] Separar en módulos/clases/funciones con responsabilidad única
  - [ ] Definir tipos de datos (structs, enums, interfaces)
  - [ ] Usar constantes con nombre (no magic numbers)
  - [ ] Máquina de estados si hay flujo complejo (FSM con enum + switch)

□ INTEGRIDAD
  - [ ] Validar datos de entrada (rangos, tipos, null)
  - [ ] CRC/checksum si hay comunicación (verificar que llegó correctamente)
  - [ ] Número de secuencia si hay mensajes (detectar duplicados/pérdidas)
  - [ ] Formato definido (JSON schema, struct empaquetado, header+payload)

□ ERRORES Y RECUPERACIÓN
  - [ ] Timeouts en toda operación que espera algo (nunca esperar infinito)
  - [ ] Reintentos con backoff si algo falla (no loop infinito)
  - [ ] Estado "error" en la FSM (no quedarse colgado)
  - [ ] Logging/debug que se pueda activar/desactivar

□ DEDUPLICACIÓN Y FILTRADO
  - [ ] Filtrar repeticiones (por ID, por tiempo, por valor)
  - [ ] Debounce en entradas físicas (botones, sensores)
  - [ ] Rate limiting en salidas (no saturar un bus/API/display)

□ BAJO CONSUMO (si aplica)
  - [ ] Sleep modes cuando no hay actividad
  - [ ] Wake por interrupción (no polling)
  - [ ] Desactivar periféricos no usados
```

### ⚠️ RIESGO del Nivel 2

Puedes diseñar todo esto **correctamente en papel** y que no funcione porque:
- No entiendes cómo la LIBRERÍA funciona por dentro
- Los TIEMPOS que asumiste no son los reales
- Hay INTERACCIONES entre componentes que no consideraste

**Esto es normal.** Significa que necesitas Nivel 3.

---

## Nivel 2 → Nivel 3: Qué calibrar

### Checklist de calibración

```
□ LEER SOURCE DE DEPENDENCIAS
  - [ ] Para cada librería: ¿qué hace REALMENTE cada función?
  - [ ] ¿Los parámetros son lo que parecen? (pin vs interrupción, ms vs µs)
  - [ ] ¿Hay estado oculto? (variables static, buffers compartidos)
  - [ ] ¿Hay requisitos no documentados? (llamar N veces, timing mínimo)

□ CALCULAR TIEMPOS REALES
  - [ ] ¿Cuánto tarda cada operación? (no estimar: CALCULAR con constantes del source)
  - [ ] ¿Los timeouts son suficientes? (timeout > tiempo real de operación)
  - [ ] ¿Los filtros son correctos? (ventana > intervalo entre repeticiones)
  - [ ] ¿Hay dependencias entre tiempos? (si A cambia, B debe cambiar)

□ PROBAR CON HARDWARE/ENTORNO REAL
  - [ ] Test base mínimo (confirmar que la librería/API funciona en aislamiento)
  - [ ] Tests incrementales (agregar UN componente a la vez)
  - [ ] Medir tiempos reales (Serial + timestamps, no asumir)
  - [ ] Probar edge cases (¿qué pasa al límite? ¿con carga? ¿con ruido?)

□ AJUSTAR PARÁMETROS
  - [ ] Valores calibrados con evidencia (no "al ojo")
  - [ ] Documentar POR QUÉ ese valor (fórmula, medición, test que lo demostró)
  - [ ] Documentar qué pasa si se cambia (columna "Si ↑ / Si ↓")
```

---

## Ejemplo Real: El caso RF 433MHz

### Nivel 1 (código inicial del usuario)
```cpp
// TX
mySwitch.send(1234567, 24);
delay(1000);

// RX
if (radio.available()) {
  Serial.print(radio.getReceivedValue());
  radio.resetAvailable();
}
```
✅ Funciona. Imprime números. Hardware verificado.

### Nivel 2 (protocolo empaquetado, sugerido por LLM)
```cpp
// TX
Packet p = {seq, TYPE_BUTTON, 2, "ON"};
rf.sendPacket(p, 3);  // fragmenta en 3 códigos de 24-bit con CRC

// RX (FSM)
rf.update();  // SYNC → HEADER → PAYLOAD → CRC check → available
if (rf.available()) {
  Packet p = rf.read();  // dedup por seq
}
```
❌ No funciona. El diseño es correcto en papel pero:
- `enableReceive(2)` pasa pin, no interrupción
- RCSwitch repite 10× → genera 5 reportes por código → FSM se corrompe
- DEDUPE_MS=50 < intervalo real de 89.6ms entre reportes

### Nivel 3 (calibrado con source + tests)
```cpp
// TX
_rc.setRepeatTransmit(3);  // mínimo real (source: necesita 2 gaps)
delay(150);                 // calculado: 134ms send + margen

// RX
_rc.enableReceive(digitalPinToInterrupt(pin));  // correcto para cualquier placa
DEDUPE_MS = 200;  // > 89.6ms (intervalo calculado del source)
```
✅ Funciona. Parámetros basados en evidencia del source de RCSwitch.

---

## Patrón Universal por Dominio

### Embedded (Arduino, ESP32, STM32)

| Nivel 1 | Nivel 2 | Nivel 3 |
|---------|---------|---------|
| `analogRead(pin)` | Promedio de N lecturas + filtro | Calibrar ADC con voltaje de referencia real |
| `digitalWrite(pin, HIGH)` | FSM con estados + debounce | Medir timing de transiciones con osciloscopio |
| `Serial.println(dato)` | Protocolo binario con CRC | Calcular baudrate vs buffer size vs frecuencia |
| `delay(1000)` | `millis()` no bloqueante | Calcular cuánto tarda realmente cada ciclo del loop |
| `WiFi.begin(ssid, pass)` | Reconexión automática + timeout | Medir RSSI, ajustar potencia TX, manejar interferencia |

### Web Frontend (React, Vue, Angular)

| Nivel 1 | Nivel 2 | Nivel 3 |
|---------|---------|---------|
| `useState + useEffect` | Custom hooks + error boundaries | Entender fiber, reconciliation, referencia vs valor |
| `fetch(url)` | Retry + cache + abort controller | Entender connection limits del browser, CORS preflight |
| `setInterval(fn, 1000)` | RequestAnimationFrame + cleanup | Entender event loop, microtasks vs macrotasks |
| `JSON.parse(data)` | Zod/Yup validation + error recovery | Entender streaming parsing, chunks, backpressure |

### Backend (Node.js, Python, Go)

| Nivel 1 | Nivel 2 | Nivel 3 |
|---------|---------|---------|
| `db.query("SELECT ...")` | Prepared statements + pool | Entender connection pool exhaustion, lock contention |
| `app.get("/", handler)` | Middleware chain + error handler | Entender event loop blocking, cluster mode, keep-alive |
| `await fetch(external_api)` | Timeout + retry + circuit breaker | Calcular throughput real, backpressure, rate limits |
| `console.log(data)` | Structured logging + levels | Entender log rotation, buffer flushing, async write |

### IoT / MQTT / BLE

| Nivel 1 | Nivel 2 | Nivel 3 |
|---------|---------|---------|
| `client.publish(topic, msg)` | QoS + LWT + retain + JSON schema | Entender broker queue limits, max inflight, buffer 256B |
| `BLE.advertise()` | Service + characteristics + notify | Entender MTU negotiation, connection interval, PHY |
| `LoRa.send(packet)` | Spreading factor + coding rate + CRC | Calcular time-on-air, duty cycle limits, link budget |

---

## El Error Más Común

```
"Mi código Nivel 1 funciona"
   → Le agrego todo el Nivel 2 de golpe
   → "Ya no funciona y no sé por qué"
   → Frustración → volver a Nivel 1 → no avanzar
```

### La solución:

```
"Mi código Nivel 1 funciona"
   → Agrego UNA cosa del Nivel 2 (ej: solo la FSM)
   → ¿Funciona? → SÍ → agrego la siguiente
   → ¿Funciona? → NO → el problema está en ESA cosa que agregué
   → Investigar con Capa 2 del skill (source + cálculos)
   → Calibrar (Nivel 3)
   → Funciona → continuar agregando
```

**Esto es exactamente lo que hicimos en los Tests 4-7:** agregar una cosa a la vez hasta encontrar cuál rompía.

---

## Cuándo Pedir Ayuda (LLM o humano)

| Situación | Qué necesitas | Herramienta |
|-----------|---------------|-------------|
| No sabes qué estructura darle | Diseño (Nivel 2) | LLM con synapse-v3 o arquitecto humano |
| Lo diseñaste pero no funciona | Análisis profundo (Nivel 3) | LLM con `skill-analisis-profundo.md` |
| Funciona pero es lento/frágil | Optimización | Profiling + métricas + tests de carga |
| No sabes si es hardware o software | Aislamiento | Tests incrementales (Capa 3 del skill) |

---

## Resumen en una frase

> **El código crece en 3 niveles: hacer que funcione → hacer que sea robusto → hacer que funcione con el sistema real. Cada nivel requiere entender una capa más profunda de tus dependencias.**

---

*Guía de Crecimiento v1.0 — Patrón extraído de la evolución RF 433MHz (básico → protocolo → calibrado)*
