# Ejemplo 3: Node.js API — Connection pool exhausto por timeout

> Dominio: Backend (Node.js + PostgreSQL)
> Capa alcanzada: 2
> Resultado: Queries sin timeout agotan el pool cuando la DB es lenta

---

## Síntoma
"La API funciona bien por horas, pero de repente TODAS las requests dan timeout. Reiniciar el servicio lo arregla temporalmente."

## Código del usuario
```js
const pool = new Pool({ max: 10 });  // pg pool

app.get('/users/:id', async (req, res) => {
  const client = await pool.query('SELECT * FROM users WHERE id = $1', [req.params.id]);
  res.json(client.rows[0]);
});

app.get('/heavy-report', async (req, res) => {
  const result = await pool.query('SELECT ... complex JOIN ...'); // query pesado
  res.json(result.rows);
});
```

---

## Capa 1 — Estático

### Mapeo
- Pool con max=10 conexiones
- Endpoint `/users/:id`: query simple (~5ms)
- Endpoint `/heavy-report`: query complejo (¿segundos?)
- Sin timeout configurado en ningún query
- Sin timeout en el pool.query()

### Bug visible
No hay manejo de timeout. Si una query tarda mucho, la conexión se "bloquea" ocupando 1 slot del pool.

### Hipótesis
Si `/heavy-report` tarda >30s y se llama múltiples veces, ocupa los 10 slots → todas las demás requests esperan por un slot → timeout a nivel HTTP.

---

## Capa 2 — Dinámico

### Source de `pg` (node-postgres) — Pool behavior

```js
// pool.js internals (simplificado)
class Pool {
  async connect() {
    if (this._idle.length > 0) return this._idle.pop();
    if (this._count < this.max) return this._createConnection();
    // Si no hay idle y estamos al máximo → ESPERAR en cola
    return new Promise((resolve) => this._queue.push(resolve));
  }
}
```

**Hallazgo:** Si las 10 conexiones están ocupadas, `pool.query()` queda en espera indefinida (no hay timeout de adquisición por defecto en `pg`).

### Cálculo

```
Estado normal:
  /users/:id → 5ms/query → 1 conexión libre en 5ms
  Throughput: 10 slots × (1000ms/5ms) = 2000 req/s ✓

Estado de fallo:
  /heavy-report se llama 10+ veces simultáneamente
  Cada una ocupa 1 conexión por >30 segundos
  10 slots ocupados → POOL AGOTADO
  Cualquier nueva request (incluso /users/:id de 5ms) queda en cola INFINITA
```

### Simulación temporal
```
t=0s:     10 requests a /heavy-report llegan simultáneamente
t=0.01s:  Pool lleno (10/10 conexiones asignadas)
t=0.02s:  Request a /users/:id llega → pool.query() se cuelga esperando slot
t=30s:    Express timeout (si configurado) → 504 al usuario
t=30s:    Pero la conexión de /heavy-report sigue ocupada en la DB
t=60s:    Si /heavy-report tiene un query de 60s → sigue bloqueando
          El pool NUNCA se recupera mientras las queries pesadas sigan corriendo
```

### Fix
```js
// 1. Timeout por query (statement_timeout en PostgreSQL)
const pool = new Pool({
  max: 10,
  statement_timeout: 10000,  // 10s máximo por query
  idle_timeout: 30000,
});

// 2. Timeout de adquisición de conexión
const pool = new Pool({
  max: 10,
  connectionTimeoutMillis: 5000,  // 5s para obtener un slot
});

// 3. Separar pools por criticidad
const fastPool = new Pool({ max: 8 });   // para /users/:id
const heavyPool = new Pool({ max: 2 });  // para /heavy-report
```

### Resultado: ✅ Resuelto en Capa 2

---

## Cadena Causal

```
CAUSA: Queries sin timeout + pool compartido entre queries rápidos y lentos
   ↓
MECANISMO: Queries lentos ocupan TODOS los slots → pool.connect() queda en cola infinita
   ↓
EFECTO: Nuevas requests (incluso rápidas) no pueden obtener conexión
   ↓
SÍNTOMA: "TODAS las requests dan timeout de repente" (después de funcionar horas)
```

## Lección clave
El bug NO aparece en desarrollo (1 request a la vez). Solo aparece en producción cuando hay carga concurrente. Un análisis superficial diría "el código está bien". Necesitas entender el POOL INTERNO de `pg` y simular la concurrencia para ver el agotamiento.
