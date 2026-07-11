# Ejemplo 1: RF Protocol — Timing de RCSwitch destruye FSM del receptor

> Dominio: Embedded / Protocolos RF
> Capa alcanzada: 3
> Resultado: Bug multi-capa (código + timing + hardware)

---

## Síntoma
"El receptor no imprime nada cuando uso mi protocolo empaquetado, pero con RCSwitch crudo SÍ recibe."

## Tests del usuario
- Test 1 (RCSwitch crudo, 1 código): ✅ Funciona
- Test 2 (RCSwitch + sleep + botón): ✅ Funciona
- Test 3 (3 códigos secuenciales crudos): ✅ Funciona
- Protocolo completo (clase RFProtocolRx): ❌ No recibe NADA

---

## Capa 1 — Estático

### Análisis diferencial
| Aspecto | Tests (funcionan) | Protocolo (falla) |
|---------|-------------------|-------------------|
| enableReceive() | `enableReceive(0)` | `enableReceive(_interruptPin)` donde `_interruptPin=2` |
| Procesamiento | Inline simple | Clase con FSM |

### Bug encontrado
`enableReceive(2)` pasa el pin, pero la función espera el número de interrupción (0=D2 en Uno).

### Fix propuesto
```cpp
_rc.enableReceive(digitalPinToInterrupt(_interruptPin));
```

### Resultado: ❌ "Sigue sin funcionar"

---

## Capa 2 — Dinámico

### Source de RCSwitch leído

**handleInterrupt():**
```cpp
if (repeatCount == 2) {
    receiveProtocol(i, changeCount);  // solo aquí reporta
    repeatCount = 0;
}
```
→ Necesita ver el código **2 veces** (2 gaps de sync) antes de reportar.

**Cálculos:**
- 1 código (protocolo 1): 24×1400µs + 11200µs = 44.8ms
- Con setRepeatTransmit(10): rc.send() = 10×44.8ms = 448ms
- Reportes: cada 2 repeticiones = cada 89.6ms → ~5 reportes por código

**Simulación:**
```
t=0ms:    RX reporta 0xAA0101 → FSM: SYNC OK → state=WAIT_HEADER2
t=89.6ms: RX reporta 0xAA0101 OTRA VEZ (89.6 > DEDUPE_MS=50)
          → handleCode(0xAA0101) en WAIT_HEADER2
          → b0=0xAA=170 > MAX_PAYLOAD(16)
          → ¡LEN INVÁLIDO! → RESET a WAIT_SYNC 💥
```

### Bug encontrado
DEDUPE_MS=50ms es menor que el intervalo entre re-reportes (89.6ms), permitiendo que la segunda notificación del MISMO código corrompa la FSM.

### Fix propuesto
- TX: `setRepeatTransmit(2)` → 1 solo reporte
- RX: `DEDUPE_MS=120ms`

### Resultado: ❌ "Con setRepeatTransmit(2) no recibe NADA"

### Refinamiento (vuelta a Capa 2)
Source confirma: con 2 repeticiones solo hay 1 gap → repeatCount=1 → NUNCA llega a 2 → nunca reporta.

**Mínimo real:** `setRepeatTransmit(3)` = 2 gaps = repeatCount==2 ✓

### Fix corregido
- TX: `setRepeatTransmit(3)` + `CODE_GAP_MS=150`
- RX: `DEDUPE_MS=200`

### Resultado: ❌ "Con 3 tampoco funciona"

---

## Capa 3 — Eliminación

### Test 7: Copia EXACTA del test que funcionaba
Resultado: ❌ Tampoco funciona ahora

### Conclusión
El test base que ANTES funcionaba ya no funciona → **HARDWARE cambió**

### Verificación
Usuario descubrió que el pin DATA del módulo RX estaba en otro pin (no D2).

### Después de corregir hardware:
- Test 5 (setRepeatTransmit=3 + DEDUPE=200): ✅ `*** PKT OK: ON ***`
- Test 6 (default=10 + dedupe por valor): ✅ Funciona

---

## Cadena Causal Final

```
CAUSA PRIMARIA: Pin DATA del módulo RX no estaba en D2
CAUSA SECUNDARIA: setRepeatTransmit(10) genera 5 reportes por código
   ↓
MECANISMO: DEDUPE_MS=50 < 89.6ms (intervalo entre reportes)
   ↓
EFECTO: Segunda notificación del mismo código procesada en estado incorrecto
   ↓
SÍNTOMA: FSM hace RESET → códigos siguientes ignorados → "no recibe nada"
```

## Lección clave
El problema era MULTI-CAPA. Un análisis superficial hubiera encontrado solo el bug del pin (Capa 1) pero no el timing (Capa 2) ni el hardware (Capa 3). Los 3 debían corregirse para que funcionara.
