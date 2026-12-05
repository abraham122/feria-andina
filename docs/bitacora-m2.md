# Bitácora M2 — Diseño de la API de pedidos

## Herramienta usada
- Asistente de IA utilizado para el diseño incremental y skills en el repositorio de **Feria Andina** (sin incluir credenciales ni archivos `.env`).

## Cadena de prompts

### Paso 1: Modelo de datos
- **Prompt:** Diseñar las tablas (`cooperativas`, `compradores`, `productos`, `pedidos`, `pedido_items`) y relaciones para soportar RF1 a RF4 del MVP de Feria Andina.
- **Qué revisé:** Que el modelo contemplara `stock` en `productos`, `estado` secuencial (`recibido`, `preparado`, `entregado`) y la captura del `precio_unitario` en `pedido_items`.
- **Qué corregí y por qué:** Se incorporó `precio_unitario` en `pedido_items` para que el historial de ventas y el total del pedido no cambien si luego se edita el precio del producto en el catálogo.

### Paso 2: Contrato de endpoints
- **Prompt:** Definir método, ruta, body, respuestas y códigos de error para crear un pedido (`POST /api/pedidos`), consultarlo (`GET /api/pedidos/:id`) y cambiar su estado (`PATCH /api/pedidos/:id/estado`) a partir del modelo aprobado.
- **Qué revisé:** Coherencia de nombres de campos (`cooperativaId`, `compradorId`, `items`) y códigos de error (`400`, `403`, `404`, `409`).
- **Qué corregí y por qué:** Se separó explícitamente `409 Conflict` para falta de stock o salto de estado inválido frente a `400 Bad Request` para datos mal formados.

### Paso 3: Estructura en Express
- **Prompt:** Organizar la capa backend en `api/src/` separando rutas, controladores, servicios y validaciones sobre el contrato del Paso 2.
- **Qué revisé:** Que las reglas de negocio y el SQL parametrizado quedaran en `services/` y no en `controllers/` ni `routes/`.
- **Qué corregí y por qué:** Se definió `validators/` separado para validar tipos de entrada sin usar `any` antes de ejecutar lógica de negocio o consultas SQL.

### Paso 4: Validaciones y errores
- **Prompt:** Consolidar las reglas de validación y códigos HTTP de cada endpoint en una matriz coherente con el MVP.
- **Qué revisé:** Casos borde como `:id` inválido, pedidos de otra cooperativa y transiciones de estado no secuenciales.
- **Qué corregí y por qué:** Se explicitó que un cambio de estado que salte etapas o retroceda devuelve `409 Conflict` manteniendo el orden `recibido` -> `preparado` -> `entregado`.

## Una decisión que tomó el equipo (y no la IA)
- **Alcance estricto del MVP y orden de estados:** El equipo decidió mantener el flujo de estados acotado a `recibido` -> `preparado` -> `entregado` sin agregar pagos en línea, envíos con seguimiento ni notificaciones, priorizando un recorrido completo confiable para la feria y la demo.

## Qué skill usaría más y por qué
- **`nuevo-endpoint`:** Porque en el MVP de Feria Andina se repiten endpoints con el mismo patrón (validación tipada, control de pertenencia por cooperativa, consultas SQL parametrizadas y respuesta con códigos HTTP claros), lo que permite acelerar la implementación manteniendo consistencia en todo el backend.
