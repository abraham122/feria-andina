# GitHub Copilot Instructions — Feria Andina

Seguí las mismas reglas que en `AGENTS.md`:

- **Stack:** React + TypeScript + Redux Toolkit en `web/`, Node.js + Express con SQL parametrizado en `api/`, y Vitest / Testing Library / Supertest en tests.
- **Calidad y tipos:** Escribí TypeScript limpio sin usar `any`. Mantener `docs/openapi.yaml` y `docs/api-pedidos.md` sincronizados si se agregan o modifican endpoints.
- **Seguridad:** Usá siempre consultas parametrizadas en SQL y nunca sugieras ni incluyas secretos, claves o archivos `.env`.
- **Alcance y tests:** Implementá solo lo pedido en cada tarea/historia, con tests claros (incluyendo casos borde) y sin debilitar tests ni linters existentes.
