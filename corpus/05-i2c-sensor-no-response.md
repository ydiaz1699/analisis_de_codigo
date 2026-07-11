# Ejemplo 5: I2C Sensor — No responde en ESP32

> Dominio: Embedded / Hardware (I2C)
> Capa alcanzada: 3
> Resultado: Pull-up faltante + dirección I2C incorrecta (0x76 vs 0x77)

---

## Síntoma
"Mi sensor BME280 no responde por I2C en ESP32. El scanner I2C no detecta nada. Con Arduino Uno SÍ funcionaba."

## Tests del usuario
- Con Arduino Uno + BME280: ✅ Funciona (dirección 0x76 detectada)
- Con ESP32 + BME280: ❌ Scanner I2C no detecta nada
- Con ESP32 + otro sensor I2C (OLED SSD1306): ✅ Funciona en 0x3C

---

## Capa 1 — Estático

### Análisis diferencial
| Aspecto | Uno (funciona) | ESP32 (falla) |
|---------|----------------|---------------|
| Voltaje lógico | 5V | 3.3V |
| Pull-ups I2C | Internos del Uno (activados) | NO tiene internos por defecto |
| Pines I2C | A4(SDA), A5(SCL) fijos | GPIO21(SDA), GPIO22(SCL) configurables |
| BME280 funciona | ✅ | ❌ |
| OLED funciona | — | ✅ |

### Hipótesis
1. ¿Voltaje? → BME280 opera a 1.71-3.6V → 3.3V está bien ✓
2. ¿Pull-ups? → Si OLED funciona sin pull-ups externos → ¿los tiene el breakout del OLED?
3. ¿Dirección? → BME280 puede ser 0x76 o 0x77 según pin SDO

---

## Capa 2 — Dinámico

### Source / Datasheet BME280
- Pin SDO: si conectado a GND → dirección 0x76. Si a VCC → 0x77.
- El breakout del usuario tiene SDO flotante (sin pull-up/down)
- En Uno (5V): la corriente de fuga del pin SDO tiende a LOW → 0x76
- En ESP32 (3.3V): corriente de fuga diferente → SDO queda indeterminado

### Datasheet — requisitos I2C
- BME280 requiere pull-ups de 4.7kΩ en SDA y SCL
- Muchos breakouts INCLUYEN pull-ups onboard (pero no todos)
- El breakout del OLED SSD1306 típicamente incluye pull-ups de 10kΩ onboard

### Por qué OLED funciona y BME280 no:
- El OLED tiene pull-ups onboard → cuando está conectado, provee pull-ups para todo el bus
- Si desconectas el OLED y solo dejas BME280 → NO hay pull-ups → bus I2C no funciona
- El usuario probó BME280 SOLO (sin OLED) → sin pull-ups → falla

### Cálculo
- Bus I2C a 3.3V con cables de 10cm → capacitancia ~30pF
- Rise time con 4.7kΩ pull-up: τ = RC = 4700×30×10⁻¹² = 141ns → OK para 400kHz
- Sin pull-ups: líneas flotan → no hay transiciones definidas → NAK en todo

---

## Capa 3 — Eliminación

### Tests incrementales

| # | Test | Resultado | Conclusión |
|---|------|-----------|------------|
| 1 | ESP32 + BME280 solo | ❌ No detecta | Sin pull-ups = bus muerto |
| 2 | ESP32 + BME280 + OLED | ✅ Detecta 0x3C y 0x76 | OLED provee pull-ups |
| 3 | ESP32 + BME280 + 4.7kΩ pull-ups externos | ✅ Detecta 0x76 | Confirmado: faltaban pull-ups |
| 4 | ESP32 + BME280 + pull-ups + dirección forzada 0x77 | ❌ No responde | Dirección es 0x76, no 0x77 |
| 5 | ESP32 + BME280 + pull-ups + SDO a GND | ✅ Siempre 0x76 | SDO debe estar definido |

### Fix final
1. Agregar resistencias 4.7kΩ de SDA→3.3V y SCL→3.3V
2. Conectar pin SDO del BME280 a GND (forzar dirección 0x76)
3. En código: usar dirección 0x76 explícitamente

---

## Cadena Causal

```
CAUSA: Breakout BME280 sin pull-ups onboard + SDO flotante
   ↓
MECANISMO: Sin pull-ups las líneas I2C no tienen nivel HIGH definido → todo es NAK
   ↓
EFECTO: Scanner I2C no detecta ningún dispositivo
   ↓
SÍNTOMA: "No responde" / "Scanner no detecta nada"

Sub-causa: funcionaba en Uno porque el OLED (que tenía pull-ups) estaba conectado al mismo bus
```

## Lección clave
- "Funciona en Uno pero no en ESP32" generalmente es un problema de VOLTAJE o PULL-UPS (Uno tiene internos, ESP32 no)
- "Funciona con OLED pero no solo" → el OLED provee los pull-ups que el bus necesita
- Un análisis superficial diría "revisa las conexiones". Un análisis profundo calcula la impedancia del bus y verifica los datasheets de AMBOS breakouts para saber cuál tiene pull-ups y cuál no.
