# Ejemplo 2: React useEffect — Loop infinito de re-renders

> Dominio: Web Frontend (React)
> Capa alcanzada: 2
> Resultado: Dependencia de efecto faltante + objeto recreado en cada render

---

## Síntoma
"Mi componente se re-renderiza infinitamente. El navegador se congela. Si quito el useEffect funciona."

## Código del usuario
```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const config = { headers: { Authorization: `Bearer ${token}` } };

  useEffect(() => {
    fetchUser(userId, config).then(setUser);
  }, [userId, config]);  // ← dependencia problemática

  return <div>{user?.name}</div>;
}
```

---

## Capa 1 — Estático

### Mapeo
- `config` se crea DENTRO del componente (cada render = nuevo objeto)
- `useEffect` tiene `[userId, config]` como dependencias
- React compara dependencias por REFERENCIA, no por valor

### Bug encontrado
`config` es un objeto nuevo en cada render → `config !== prevConfig` siempre → useEffect se dispara → fetchUser → setUser → re-render → nuevo config → loop ∞

### Fix propuesto
```jsx
// Opción 1: useMemo
const config = useMemo(() => ({ headers: { Authorization: `Bearer ${token}` } }), [token]);

// Opción 2: mover fuera del efecto
useEffect(() => {
  const config = { headers: { Authorization: `Bearer ${token}` } };
  fetchUser(userId, config).then(setUser);
}, [userId, token]);
```

### Resultado: ✅ Resuelto en Capa 1

---

## Capa 2 — Dinámico (análisis adicional para robustez)

### Source de React (useEffect dependency comparison)
React usa `Object.is()` para comparar cada dependencia:
- Primitivos (string, number): compara por valor ✓
- Objetos/arrays: compara por REFERENCIA → `{} !== {}` siempre

### Simulación mental
```
Render 1: config = {headers: {...}} (ref: 0x001)
  → useEffect compara: [userId, 0x001] vs [undefined, undefined] → DIFERENTE → ejecuta
  → fetch → setUser → trigger re-render

Render 2: config = {headers: {...}} (ref: 0x002) ← NUEVO objeto
  → useEffect compara: [userId, 0x002] vs [userId, 0x001] → DIFERENTE (0x002≠0x001) → ejecuta
  → fetch → setUser → trigger re-render

Render 3: ... loop infinito
```

### Patrón general (aplicable a otros casos)
Todo objeto/array/función creado dentro del cuerpo del componente tiene nueva referencia en cada render. Si se usa como dependencia de useEffect/useMemo/useCallback → loop o ejecución innecesaria.

---

## Cadena Causal

```
CAUSA: Objeto `config` creado en el cuerpo del componente (nueva ref cada render)
   ↓
MECANISMO: React compara deps por referencia → siempre "diferente" → ejecuta efecto
   ↓
EFECTO: useEffect dispara fetch → setUser → re-render → nueva ref → repite
   ↓
SÍNTOMA: Loop infinito, navegador congelado
```

## Lección clave
El bug es INVISIBLE si solo lees el código superficialmente ("config no cambia, ¿por qué se re-ejecuta?"). Necesitas entender el MECANISMO INTERNO de React (comparación por referencia) — exactamente lo que Capa 2 fuerza a investigar.
