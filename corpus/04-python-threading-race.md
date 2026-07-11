# Ejemplo 4: Python Threading — Race condition en variable compartida

> Dominio: Multithreading (Python)
> Capa alcanzada: 2
> Resultado: Contador corrupto por falta de lock + GIL no protege operaciones compuestas

---

## Síntoma
"Mi contador de requests debería ser 10000 después de 10 threads × 1000 incrementos, pero siempre da menos (9850-9970 varía cada ejecución)."

## Código del usuario
```python
import threading

counter = 0

def increment():
    global counter
    for _ in range(1000):
        counter += 1  # ← parece atómico pero no lo es

threads = [threading.Thread(target=increment) for _ in range(10)]
for t in threads: t.start()
for t in threads: t.join()
print(f"Counter: {counter}")  # espera 10000, obtiene ~9900
```

---

## Capa 1 — Estático

### Bug visible
`counter += 1` no está protegido por lock. Con múltiples threads, hay race condition.

### Suposición falsa del usuario
"Python tiene el GIL, así que solo un thread ejecuta a la vez → `counter += 1` es atómico"

---

## Capa 2 — Dinámico

### Source de CPython — ¿Qué hace `counter += 1` realmente?

Descompilando con `dis`:
```python
import dis
dis.dis(compile('counter += 1', '', 'exec'))
```
```
LOAD_GLOBAL    counter    # 1. leer valor actual
LOAD_CONST     1          # 2. cargar 1
BINARY_ADD                # 3. sumar
STORE_GLOBAL   counter    # 4. guardar resultado
```

**4 bytecodes, no 1.** El GIL puede liberar entre CUALQUIERA de estos pasos.

### Simulación (interleaving)

```
Thread A                    Thread B                  counter real
─────────────────────────────────────────────────────────────────
LOAD_GLOBAL (lee 42)                                  42
                            LOAD_GLOBAL (lee 42)      42
LOAD_CONST 1                                          42
BINARY_ADD (42+1=43)                                  42
                            LOAD_CONST 1              42
                            BINARY_ADD (42+1=43)      42
STORE_GLOBAL (guarda 43)                              43
                            STORE_GLOBAL (guarda 43)  43 ← ¡debería ser 44!
```

**Resultado:** 2 incrementos ejecutados pero counter solo subió 1. Se "perdió" un incremento.

### Fix
```python
lock = threading.Lock()

def increment():
    global counter
    for _ in range(1000):
        with lock:
            counter += 1
```

O mejor (sin lock explícito):
```python
from collections import Counter
# o usar queue.Queue, o threading.atomic (Python 3.13+)
```

### Resultado: ✅ Resuelto en Capa 2

---

## Cadena Causal

```
CAUSA: `counter += 1` se compila a 4 bytecodes, no es atómico
   ↓
MECANISMO: GIL se libera entre LOAD y STORE → otro thread lee valor desactualizado
   ↓
EFECTO: Ambos threads leen el mismo valor, ambos guardan valor+1 → 1 incremento perdido
   ↓
SÍNTOMA: Contador final < esperado (varía por ejecución = no determinista)
```

## Lección clave
La suposición "el GIL hace todo thread-safe" es FALSA para operaciones compuestas. Un análisis superficial diría "usa lock". Un análisis profundo explica POR QUÉ: 4 bytecodes con posible interleaving entre ellos. Sin entender el mecanismo, no sabes CUÁLES operaciones necesitan lock y cuáles no.
