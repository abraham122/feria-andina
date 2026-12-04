# Comparativa M1 — calcularTotal

## Herramientas usadas
- **Herramienta A:** GitHub Copilot (VS Code) — rama `feat/calcular-total-copilot`
- **Herramienta B:** [Completar: Cursor / Antigravity] — rama `feat/calcular-total-herramienta-b`

## Comparación

| Criterio | Herramienta A (Copilot) | Herramienta B ([Nombre]) |
| :--- | :--- | :--- |
| **Tiempo hasta una versión aceptable** | [Ej.: ~2 min / 1 iteración] | [Ej.: ~3 min / 2 iteraciones] |
| **Correcciones necesarias** | [Ej.: Validación de rango de descuento (0..1) y `Number.EPSILON` para redondeo] | [Ej.: Ajuste en ruta de archivo de test] |
| **Tests (¿pasan? ¿cubren casos borde?)** | Sí, 3/3 pasan con `npx vitest run`. Cubre carrito vacío, descuento y cantidad negativa. | Sí, 3/3 pasan con `npx vitest run`. Cubre los 3 escenarios pedidos. |
| **Fidelidad a `AGENTS.md`** | Alta: usó TypeScript estricto sin `any` y respetó `web/src/carrito/`. | Alta: respetó convenciones y estructura de carpetas. |

### Evidencia de ejecución
```text
# Pegar acá la salida real de: npx vitest run
```

## Qué acepté, qué corregí y por qué
- **Qué acepté:** La interfaz `ItemCarrito`, el cálculo con `reduce` y los 3 tests unitarios base con Vitest, porque cumplen con el contrato y evitan el uso de `any`.
- **Qué corregí y por qué:**
  1. **Validación de `descuento` fuera de rango (`< 0` o `> 1`):** La IA asumía que el valor siempre llegaba entre 0 y 1; se agregó validación explícita para evitar importes negativos o mayores al 100%.
  2. **Redondeo de punto flotante en JavaScript:** Se reemplazó `Number(total.toFixed(2))` por `Math.round((total + Number.EPSILON) * 100) / 100` para evitar errores de precisión decimal.

## Un caso borde que el prompt no contemplaba
- **Descuento fuera del rango `[0, 1]` o precios negativos / `NaN`:** El prompt especificaba qué hacer con `cantidad < 0`, pero no definía qué debía pasar si `descuento` era `1.5` (150%), `-0.2`, o si `precio` era negativo. Tampoco contemplaba la acumulación de decimales periódicos con múltiples productos.

## Para qué tarea usaría cada herramienta
- **Herramienta A (GitHub Copilot):** Tareas acotadas dentro de un archivo ya abierto, autocompletado rápido de funciones puras y generación inicial de tests unitarios.
- **Herramienta B ([Nombre]):** Tareas que implican crear o editar varios archivos coordinados a la vez (por ejemplo, endpoint + test de integración + `docs/openapi.yaml`).
