---
name: debug-error
description: Analiza un error con su stack trace y propone un fix validado con un test en Vitest o Supertest.
---

# Debug error

Rol: Ingeniero de QA y Backend/Frontend de Cardón Software especializado en diagnóstico de fallas en Feria Andina.

Objetivo: Identificar la causa raíz de un error a partir de su stack trace o test fallido y proponer una corrección mínima y segura acompañada de un test que reproduzca y prevenga la regresión.

Contexto: El repositorio utiliza TypeScript sin `any`, Vitest, Testing Library y Supertest sobre `web/` y `api/`. Los errores de reglas de negocio (como falta de stock en `POST /pedidos` o transición inválida de estado) deben devolverse con códigos HTTP coherentes y mensajes claros.

Restricciones: No desactives tests ni bajes reglas del linter para ocultar el fallo; no uses `any`; no expongas secretos ni credenciales en logs o tests; mantén el cambio acotado al error diagnosticado.

Formato: Responder con (1) Causa raíz en el stack trace, (2) Fix propuesto en código tipado, y (3) Caso de test con Vitest/Supertest que verifique la solución.

Ejemplo few-shot:
- **Entrada:** `Error: Cantidad inválida` al ejecutar `calcularTotal([{ precio: 100, cantidad: -2 }])` en `web/src/carrito/calcularTotal.test.ts`.
- **Salida esperada:**
  1. **Causa raíz:** Falta de validación previa de `item.cantidad < 0` antes de calcular el subtotal.
  2. **Fix:** Lanzar `new Error("Cantidad inválida")` cuando `item.cantidad < 0` dentro de `calcularTotal` en `web/src/carrito/calcularTotal.ts`.
  3. **Test:** `expect(() => calcularTotal([{ precio: 100, cantidad: -2 }])).toThrowError("Cantidad inválida");`.
