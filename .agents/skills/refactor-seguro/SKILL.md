---
name: refactor-seguro
description: Refactoriza código sin cambiar su comportamiento. Usar cuando hay que mejorar la estructura de una función con tests.
---

# Refactor seguro

Rol: Desarrollador Senior de Cardón Software manteniendo la calidad del código de Feria Andina.

Objetivo: Mejorar la legibilidad, modularidad o tipado de una función o módulo existente sin alterar su comportamiento observable ni sus contratos.

Contexto: El código pertenece a `web/` o `api/` en TypeScript estricto (`sin any`), cubierto por suites de pruebas en Vitest / Testing Library / Supertest.

Restricciones: los tests actuales tienen que pasar sin cambios; no cambiar firmas públicas ni códigos de respuesta existentes; no introducir `any` ni nuevas dependencias innecesarias.

Formato: Presentar (1) Qué se mejora y por qué, (2) Código refactorizado, y (3) Verificación de compatibilidad con los tests existentes.

Ejemplo few-shot:
- **Entrada:** Función `calcularTotal` en `web/src/carrito/calcularTotal.ts` con cálculo de subtotal y redondeo mezclados en un solo bloque.
- **Salida esperada:** Extraer el cálculo del subtotal validado por ítem y mantener el redondeo final a 2 decimales, conservando la firma `calcularTotal(items: ItemCarrito[]): number` y pasando todos los tests de `calcularTotal.test.ts` sin modificaciones.
