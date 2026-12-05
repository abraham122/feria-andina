# AGENTS.md — Feria Andina (Cardón Software)

## Contexto y stack
Proyecto MVP para **Feria Andina** (cooperativa «Manos de la Quebrada» y compradores).
- **Frontend (`web/`):** React + TypeScript + Redux Toolkit. Uso mobile-first (celulares en feria).
- **Backend (`api/`):** Node.js + Express con SQL parametrizado.
- **Testing y CI:** Vitest, Testing Library, Supertest y GitHub Actions.
- **Documentación:** `docs/plan.md`, `docs/openapi.yaml`, `docs/comparativa-m1.md`, `docs/api-pedidos.md`, `docs/bitacora-m2.md` y bitácora de uso de IA.

## Comandos habituales
- Instalar dependencias: `npm install` (o por subproyecto en `web/` y `api/`).
- Ejecutar tests unitarios/integración: `npm test` (o `npx vitest run`).
- Ejecutar linter: `npm run lint`.
- Levantar servidor/app en desarrollo: `npm run dev`.

## Convenciones
- **TypeScript:** Tipado estricto; **no usar `any`**.
- **SQL y seguridad:** Usar siempre consultas parametrizadas. Nunca guardar secretos, credenciales ni archivos `.env` en el repositorio.
- **API y contratos:** Respetar y actualizar `docs/openapi.yaml` y `docs/api-pedidos.md` cuando cambien rutas, parámetros o respuestas.
- **Git:** Trabajar en ramas por historia/tarea (`feature/...` o `feat/...`) y hacer commits pequeños y claros (preferentemente Conventional Commits).
- **Alcance:** No inventar funcionalidades fuera del brief/MVP (pagos en línea, envíos con seguimiento, notificaciones push ni app nativa).

## Qué NO debe hacer la IA
- No modificar `.gitignore` para incluir secretos ni commitear archivos `.env` o tokens.
- No desactivar tests ni bajar reglas del linter para que pase el pipeline en rojo.
- No introducir `any` en TypeScript ni concatenar variables directamente en strings SQL.
- No agregar dependencias ni features no solicitadas sin indicación explícita.
