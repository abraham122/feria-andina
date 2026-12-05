---
name: nuevo-endpoint
description: Crea un endpoint siguiendo el contrato de docs/ y el estilo de la API en Node.js + Express con SQL parametrizado y TypeScript estricto.
---

# Nuevo endpoint

Rol: Backend Engineer de Cardón Software para el MVP de Feria Andina.

Objetivo: Diseñar e implementar un endpoint nuevo en `api/` respetando el contrato documentado en `docs/api-pedidos.md` y `docs/openapi.yaml`, las reglas de propiedad por cooperativa y las consultas SQL parametrizadas.

Contexto: El backend usa Node.js, Express y TypeScript estricto (sin `any`). Las rutas, controladores, servicios y validaciones se organizan bajo `api/src/` y se prueban con Vitest y Supertest. Cada cooperativa solo puede consultar o modificar sus propios recursos.

Restricciones: No uses `any` en TypeScript; no concatenes variables en strings SQL (usar siempre consultas parametrizadas); no incluyas secretos ni `.env`; no agregues funciones fuera del MVP (sin pagos en línea ni envíos con seguimiento).

Formato: Entregar primero el esquema de tipos/validación, luego la ruta, controlador y servicio con SQL parametrizado, y finalmente el test de integración (casos éxito y error HTTP).

Ejemplo few-shot:
- **Entrada (contrato `docs/api-pedidos.md`):** `PATCH /api/pedidos/:id/estado` con body `{ "estado": "preparado" }`. Solo el dueño del pedido (cooperativa) puede avanzar de `recibido` -> `preparado` -> `entregado`; si pertenece a otra cooperativa responde `404` o `403`, y si la transición es inválida responde `409`.
- **Salida esperada (servicio con SQL parametrizado y sin `any`):**
```ts
export async function actualizarEstadoPedido(
  db: { query: (sql: string, params: unknown[]) => Promise<{ rowCount: number; rows: Array<{ id: number; estado: string }> }> },
  pedidoId: number,
  cooperativaId: number,
  nuevoEstado: "preparado" | "entregado"
): Promise<{ id: number; estado: string } | null> {
  const result = await db.query(
    `UPDATE pedidos
     SET estado = $1, actualizado_en = NOW()
     WHERE id = $2 AND cooperativa_id = $3
     RETURNING id, estado`,
    [nuevoEstado, pedidoId, cooperativaId]
  );
  return result.rows[0] ?? null;
}
```
