# Análisis de Código: code_RF_procc

> Fecha: 2025-07-09
> Capa alcanzada: 3
> Estado: RESUELTO (multi-capa)
> Archivos analizados: transmisor/src/main.cpp, receptor/src/main.cpp, */lib/RFProtocol/*, platformio.ini ×2

---

## Resumen Ejecutivo

El receptor no recibía paquetes del protocolo empaquetado a pesar de que la comunicación RCSwitch cruda funcionaba. Se encontraron 3 capas de problemas: (1) confusión pin/interrupción en enableReceive(), (2) timing incompatible entre repeticiones de RCSwitch y filtro DEDUPE del receptor, (3) pin físico del módulo RX cambiado respecto a los tests originales.

---

## 7. Cadena Causal (del bug principal)

```
CAUSA: setRepeatTransmit=10 (default) genera reportes cada 89.6ms
   ↓
MECANISMO: DEDUPE_MS=50ms < 89.6ms → segundo reporte del MISMO código pasa el filtro
   ↓
EFECTO: handleCode() recibe 0xAA0101 en estado WAIT_HEADER2 → b0=0xAA=170 > MAX_PAYLOAD
   ↓
SÍNTOMA: FSM hace RESET → los códigos siguientes llegan en WAIT_SYNC → no son 0xAA → ignorados → "no recibe nada"
```

---

## 3. Dependencias Externas — Análisis de Source

### RCSwitch v2.6.4 (sui77/rc-switch)

| Función | Parámetro REAL | ¿Bloqueante? | Duración | Estado interno | Quirks |
|---------|---------------|:---:|----------|----------------|--------|
| enableReceive(int) | Nº de INTERRUPCIÓN (no pin) | No | — | nReceiverInterrupt | Llama attachInterrupt() directo |
| send(code, 24) | unsigned long + bit length | SÍ | 3×44.8ms=134ms | Deshabilita RX durante TX | nRepeatTransmit determina duración |
| available() | — | No | — | return nReceivedValue != 0 | nReceivedValue es STATIC global |
| resetAvailable() | — | No | — | nReceivedValue = 0 | — |
| handleInterrupt() | — (ISR interna) | — | — | repeatCount, timings[] | Solo reporta si repeatCount==2 |

**Hallazgos del source:**
- handleInterrupt() incrementa repeatCount cuando detecta un gap > nSeparationLimit(4300µs)
- Solo cuando repeatCount==2 llama a receiveProtocol() y setea nReceivedValue
- Después de reportar: repeatCount=0 → necesita OTRAS 2 transmisiones para re-reportar
- Con setRepeatTransmit(2): solo 1 gap → repeatCount nunca llega a 2 → NUNCA reporta
- Con setRepeatTransmit(3): 2 gaps → reporta exactamente 1 vez → FUNCIONA

**Cálculos:**
- pulseLength=350µs (protocolo 1)
- 1 bit = (3+1)×350 = 1400µs
- sync = (1+31)×350 = 11200µs
- 1 código completo = 24×1400 + 11200 = 44800µs = 44.8ms
- rc.send() con N reps = N × 44.8ms (bloqueante)
- Intervalo entre reportes del RX = 2 × 44.8ms = 89.6ms

---

## 4. Timing y Constantes Críticas

| Constante | Valor final | Fórmula | Si ↑ | Si ↓ | Depende de |
|-----------|-------------|---------|------|------|------------|
| setRepeatTransmit | 3 | Mínimo para repeatCount==2 | Más fiable, más lento | Con 2: nunca valida | — |
| CODE_GAP_MS | 150ms | > DEDUPE_MS para separar códigos | ↑ latencia total | RX confunde con repetición | DEDUPE_MS |
| DEDUPE_MS | 200ms | > intervalo re-reporte (89.6ms con 3 reps) | Filtra códigos legítimos | Pasan repeticiones | setRepeatTransmit, pulseLength |
| REPEAT_GAP_MS | 300ms | Separación entre tramas completas | ↑ latencia | Tramas se solapan | CODE_GAP_MS |

---

## 8. Tests Incrementales

| # | Test | Qué cambió | Resultado | Conclusión |
|---|------|-----------|-----------|------------|
| 4 | setRepeatTransmit(2) + debug RX | reps=2 | ❌ RX no recibe NADA | 2 reps insuficiente para RCSwitch |
| 5 | setRepeatTransmit(3) + debug RX | reps=3 | ✅ PKT OK: ON | 3 = mínimo funcional |
| 6 | default(10) + dedupe por valor | reps=10, filtro=valor | ✅ Funciona (con noSYNC espurio) | 10 también OK con filtro correcto |
| 7 | Copia EXACTA del Test 3 original | Código idéntico al que funcionó | ❌ No recibe | ¡HARDWARE cambió! |

---

## 12. Nivel de Análisis Alcanzado

| Capa | Descripción | ✓ | Hallazgos |
|------|-------------|:-:|-----------|
| 1 | Estático | ✅ | enableReceive(pin) vs enableReceive(interrupt) |
| 2 | Dinámico | ✅ | repeatCount==2, 89.6ms entre reportes, DEDUPE_MS insuficiente |
| 3 | Eliminación | ✅ | setRepeatTransmit(3) mínimo, pin físico cambiado en hardware |

**Conclusión:** Problema multi-capa. Bug de código (Capa 1-2) + hardware cambiado (Capa 3).
