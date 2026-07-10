# Análisis de Código: <NOMBRE_DEL_PROYECTO>

> Fecha: YYYY-MM-DD
> Capa alcanzada: 1 | 2 | 3
> Estado: RESUELTO | EN PROGRESO | REQUIERE HARDWARE | REQUIERE USUARIO
> Archivos analizados: <lista>

---

## Resumen Ejecutivo

[1-2 oraciones: qué se encontró y cómo se resolvió (o qué falta)]

---

## 1. Mapa del Sistema

### Componentes
| Componente | Tipo | Archivo(s) | Responsabilidad |
|------------|------|-----------|-----------------|
| | | | |

### Flujo de datos
```
[entrada] → [comp A] → [comp B] → ... → [salida]
```

### Suposiciones implícitas detectadas
| # | Suposición del código | ¿Es verdad? | Consecuencia si es falsa |
|---|----------------------|:-----------:|--------------------------|
| | | | |

---

## 2. Análisis Diferencial (si hay tests)

| Aspecto | Test que funciona | Código que falla |
|---------|-------------------|------------------|
| | | |

Hipótesis derivadas de las diferencias:
1. 
2. 
3. 

---

## 3. Dependencias Externas — Análisis de Source

### <librería_1> v<versión>

| Función usada | Parámetro REAL (no lo que parece) | ¿Bloqueante? | Duración | Estado interno | Quirks |
|---------------|-----------------------------------|:---:|----------|----------------|--------|
| | | | | | |

**Hallazgos del source:**
- 
- 

**Cálculos derivados:**
- 

### <librería_2> v<versión>
(repetir estructura)

---

## 4. Timing y Constantes Críticas

| Constante | Valor | Ubicación | Fórmula | Si ↑ | Si ↓ | Depende de |
|-----------|-------|-----------|---------|------|------|------------|
| | | | | | | |

**Tiempos calculados del sistema:**
- Operación A: Xms = [fórmula]
- Intervalo entre eventos: Yms = [fórmula]
- Timeout Z: ¿es > Y? ¿es < X?

**Dependencias entre constantes:**
- Si [A] cambia → [B] debe cambiar porque...

---

## 5. Simulación (si se ejecutó)

```
[t=0ms]    evento → decisión → estado
[t=Xms]   evento → decisión → estado
...
```

Resultado: [¿la simulación reproduce el bug? ¿lo explica?]

---

## 6. Bugs Encontrados

### Capa 1 (estático — visibles al leer)
| # | Bug | Ubicación | Severidad | Fix propuesto | ¿Resolvió? |
|---|-----|-----------|-----------|---------------|:-----------:|
| | | | | | |

### Capa 2 (dinámico — encontrados en source/cálculos)
| # | Bug | Causa real (del source) | Cálculo que lo demuestra | Fix | ¿Resolvió? |
|---|-----|-------------------------|--------------------------|-----|:-----------:|
| | | | | | |

### Capa 3 (eliminación — aislados por tests)
| # | Variable aislada | Test que lo demostró | Fix verificado | ¿Resolvió? |
|---|------------------|---------------------|----------------|:-----------:|
| | | | | |

---

## 7. Cadena Causal (del bug principal)

```
CAUSA: [la raíz — configuración/timing/parámetro incorrecto]
   ↓
MECANISMO: [cómo la causa produce el efecto internamente]
   ↓
EFECTO INTERNO: [estado/variable que queda corrupto]
   ↓
SÍNTOMA OBSERVABLE: [lo que el usuario ve]
```

---

## 8. Tests Incrementales (si se diseñaron)

| # | Test | Qué cambió vs anterior | Resultado | Conclusión |
|---|------|------------------------|-----------|------------|
| Base | [descripción] | — | ✅ Funciona | Línea base OK |
| +1 | [descripción] | [UN cambio] | ✅/❌ | [qué se aprendió] |
| +2 | [descripción] | [UN cambio] | ✅/❌ | [qué se aprendió] |

---

## 9. Fix Final

```
[código del fix — copiable directamente]
```

**Justificación:** [por qué este fix ataca la causa raíz]

---

## 10. Verificación

**Test de confirmación:**
```
[código o comando para verificar que el fix funciona]
```

**Resultado esperado:**
```
[output exacto que debería verse]
```

**¿Lo que funcionaba antes sigue funcionando?** SÍ / NO / [VERIFICAR]

---

## 11. Pendientes [VERIFICAR]

| # | Dato faltante | Necesario para | Pregunta para el usuario |
|---|---------------|----------------|--------------------------|
| | | | |

---

## 12. Nivel de Análisis Alcanzado

| Capa | Descripción | ¿Completado? | Hallazgos principales |
|------|-------------|:---:|------|
| 1. Estático | Leer código, mapear, detectar inconsistencias | | |
| 2. Dinámico | Source de libs, cálculos de timing, simulación | | |
| 3. Eliminación | Tests incrementales, aislamiento de variables | | |

**Conclusión final:** [resumen en 1-2 líneas]
