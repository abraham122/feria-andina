# API de Pedidos — Feria Andina (MVP)

Documento de diseño acordado mediante cadena incremental (Pasos 1 a 4) para **Feria Andina** (cooperativa «Manos de la Quebrada» y compradores).

## 1. Modelo de datos (Paso 1 aprobado)

Entidades principales y relaciones:

- **`cooperativas`**
  - `id` (PK)
  - `nombre` (texto, ej. «Manos de la Quebrada»)
  - `usuario_login` / `rol` (`cooperativa`)
  - `creado_en`
- **`compradores`**
  - `id` (PK)
  - `nombre`
  - `rol` (`comprador`)
  - `creado_en`
- **`productos`**
  - `id` (PK)
  - `cooperativa_id` (FK -> `cooperativas.id`)
  - `nombre`
  - `precio` (decimal >= 0)
  - `stock` (entero >= 0)
  - `activo` (booleano)
- **`pedidos`**
  - `id` (PK)
  - `cooperativa_id` (FK -> `cooperativas.id`)
  - `comprador_id` (FK -> `compradores.id`)
  - `estado` (`'recibido' | 'preparado' | 'entregado'`)
  - `total` (decimal >= 0)
  - `creado_en`, `actualizado_en`
- **`pedido_items`**
  - `id` (PK)
  - `pedido_id` (FK -> `pedidos.id`)
  - `producto_id` (FK -> `productos.id`)
  - `cantidad` (entero > 0)
  - `precio_unitario` (decimal >= 0, capturado al confirmar el pedido)

Relaciones clave:
- Una `cooperativa` tiene muchos `productos` (`1:N`) y recibe muchos `pedidos` (`1:N`).
- Un `comprador` realiza muchos `pedidos` (`1:N`).
- Un `pedido` contiene muchos `pedido_items` (`1:N`) y cada ítem referencia un `producto` (`N:1`).

## 2. Contrato de endpoints (Paso 2 aprobado)

### `POST /api/pedidos` (Rol: `comprador`)
Crea y confirma un pedido descontando stock de forma segura en una transacción.
- **Body:**
  ```json
  {
    "cooperativaId": 1,
    "compradorId": 10,
    "items": [
      { "productoId": 3, "cantidad": 2 }
    ]
  }
  ```
- **Respuesta `201 Created`:** Pedido creado con `id`, `estado: "recibido"`, `total` e `items`.
- **Errores:** `400` (payload inválido o cantidad <= 0), `404` (cooperativa o producto inexistente), `409` (stock insuficiente para algún ítem).

### `GET /api/pedidos/:id` (Roles: `comprador` dueño o `cooperativa` dueña del pedido)
Consulta el detalle de un pedido y sus ítems.
- **Respuesta `200 OK`:** Detalle del pedido, estado actual, ítems y total.
- **Errores:** `400` (ID inválido), `403` (usuario autenticado sin permiso sobre el pedido), `404` (pedido no encontrado).

### `PATCH /api/pedidos/:id/estado` (Rol: `cooperativa` dueña del pedido)
Avanza el estado del pedido estrictamente en el orden `recibido` -> `preparado` -> `entregado`.
- **Body:**
  ```json
  {
    "estado": "preparado"
  }
  ```
- **Respuesta `200 OK`:** Pedido actualizado con nuevo `estado` y `actualizado_en`.
- **Errores:** `400` (estado desconocido o ID inválido), `403` / `404` (pedido de otra cooperativa o inexistente), `409` (transición fuera del orden permitido, ej. saltar de `recibido` a `entregado` o retroceder).

## 3. Estructura en Express (Paso 3 aprobado)

Organización propuesta dentro de `api/src/`:
- `api/src/routes/pedidos.routes.ts`: Definición de rutas (`POST /`, `GET /:id`, `PATCH /:id/estado`) y middlewares de validación/rol.
- `api/src/controllers/pedidos.controller.ts`: Lectura de `req` (`params`, `body`, usuario), invocación al servicio y armado de respuesta HTTP (`200`, `201`, errores).
- `api/src/services/pedidos.service.ts`: Lógica de negocio, transacciones SQL, control de stock, máquina de estados (`recibido` -> `preparado` -> `entregado`) y consultas parametrizadas.
- `api/src/validators/pedidos.validator.ts`: Validación tipada de entrada (sin `any`) para body y parámetros de ruta.

## 4. Validaciones y errores (Paso 4 aprobado)

| Endpoint | Regla / Validación | Código HTTP |
| :--- | :--- | :--- |
| `POST /api/pedidos` | `items` vacío, `cantidad <= 0` o campos faltantes | `400 Bad Request` |
| `POST /api/pedidos` | `cooperativaId` o `productoId` no existe o producto inactivo | `404 Not Found` |
| `POST /api/pedidos` | `cantidad > producto.stock` (sin stock suficiente) | `409 Conflict` |
| `GET /api/pedidos/:id` | `:id` no es un entero positivo | `400 Bad Request` |
| `GET /api/pedidos/:id` | El usuario no corresponde ni al comprador ni a la cooperativa del pedido | `403 Forbidden` |
| `GET /api/pedidos/:id` | El pedido `:id` no existe | `404 Not Found` |
| `PATCH /api/pedidos/:id/estado` | `:id` inválido o `estado` fuera de `recibido` / `preparado` / `entregado` | `400 Bad Request` |
| `PATCH /api/pedidos/:id/estado` | El pedido pertenece a otra cooperativa | `403 Forbidden` (o `404 Not Found` según política de ocultamiento) |
| `PATCH /api/pedidos/:id/estado` | Transición inválida (ej. `recibido` -> `entregado` o `entregado` -> `preparado`) | `409 Conflict` |
