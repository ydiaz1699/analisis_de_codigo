# analisis_de_codigo

> Skill/Meta-Prompt para análisis exhaustivo y profundo de código — adaptable a CUALQUIER lenguaje, framework o dominio.

## Qué es

Un **skill reutilizable** que fuerza a cualquier LLM a hacer análisis de código al nivel más profundo posible: leyendo source de dependencias, calculando tiempos reales, simulando ejecución, diseñando tests incrementales, y reconociendo cuándo el problema es hardware/entorno (no software).

## Por qué existe

Porque la mayoría de LLMs hacen análisis **superficial**: leen el código, repiten lo que "parece hacer", y encuentran solo bugs visibles. Este skill fuerza un análisis **forense** que encuentra bugs de interacción, timing, y comportamiento oculto de dependencias.

## Cómo usar

### Opción 1: Pegar en un nuevo chat
Copia el contenido de `skill-analisis-profundo.md` al inicio de tu chat con cualquier LLM.

### Opción 2: Como archivo de contexto
Adjunta `skill-analisis-profundo.md` como archivo al inicio de la conversación.

### Opción 3: Referencia desde otro proyecto
En tu proyecto, referencia este skill:
```markdown
Para análisis de código, usar: https://github.com/ydiaz1699/analisis_de_codigo
```

## Archivos

| Archivo | Propósito |
|---------|-----------|
| `skill-analisis-profundo.md` | El skill completo (pegar en chat para activar) |
| `ejemplo-analisis-rf.md` | Ejemplo real de cómo se aplicó (caso RCSwitch 433MHz) |
| `plantilla-analisis.md` | Template vacío del archivo de salida `analisis_<proyecto>.md` |

## Origen

Extraído de una sesión real de debugging donde:
- Un LLM superficial encontró 1 bug (ya documentado)
- Este skill encontró 3 capas de bugs + reconoció un problema de hardware
- La diferencia: leer el source de RCSwitch, calcular 44.8ms×repeticiones, simular la FSM, y diseñar 7 tests incrementales

## Licencia

MIT
