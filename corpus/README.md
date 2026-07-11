# Corpus de Ejemplos — Análisis Profundo

> Casos reales y simulados que muestran el NIVEL DE PROFUNDIDAD esperado por el skill.
> El LLM debe usar estos ejemplos como referencia de calidad, NO como template a copiar.

## Propósito

Estos ejemplos sirven para:
1. **Calibrar al LLM** — mostrarle qué nivel de detalle se espera
2. **Variedad de dominios** — no todos los bugs son de timing/embedded
3. **Patrón consistente** — cada ejemplo sigue la misma estructura de 3 capas
4. **Referencia rápida** — el LLM puede comparar "¿mi análisis tiene este nivel?"

## Índice

| # | Ejemplo | Dominio | Capa alcanzada | Bug principal |
|---|---------|---------|:-:|---|
| 1 | [RF Protocol RCSwitch](01-rf-rcswitch-timing.md) | Embedded/Protocolos | 3 | Timing de repeticiones vs filtro DEDUPE |
| 2 | [React useEffect Loop](02-react-useeffect-loop.md) | Web Frontend | 2 | Dependencia faltante causa re-render infinito |
| 3 | [Node.js API Timeout](03-nodejs-api-timeout.md) | Backend | 2 | Connection pool exhausto por await sin timeout |
| 4 | [Python Threading Race](04-python-threading-race.md) | Multithreading | 2 | Variable compartida sin lock entre threads |
| 5 | [I2C Sensor No Response](05-i2c-sensor-no-response.md) | Embedded/Hardware | 3 | Pull-up resistor faltante + dirección I2C incorrecta |

## Cómo usar con el skill

Al inicio del chat, pegar:
```
[skill-analisis-profundo.md]
[corpus/README.md]  ← opcional: solo si quieres calibrar el nivel
```

O pegar un ejemplo específico del dominio relevante:
```
[skill-analisis-profundo.md]
[corpus/02-react-useeffect-loop.md]  ← si el problema es React
```
