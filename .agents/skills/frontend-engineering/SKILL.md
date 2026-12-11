---
name: frontend-engineering
description: Implementar, corregir, refactorizar y validar cambios de frontend en un alcance acotado. Angular es el stack cubierto por las convenciones de esta skill. Omitir para erratas, backend aislado o migraciones de framework.
---

# Ingeniería de frontend

## Inspección y alcance

Identificá el stack y la versión que usa el módulo afectado a partir de sus instrucciones, dependencias, configuración y entrada real. Revisá navegación, estilos, consumidores y comandos de verificación pertinentes. Si el módulo no usa Angular, seguí sus convenciones y reutilizá la inspección y la verificación de esta skill, omitiendo las pautas Angular.

Para un cambio trivial, resolvé directamente con una comprobación específica. Delimitá el comportamiento que debe cambiar y el que debe preservarse. En refactorizaciones acotadas, comprobá que rutas, contratos, estado y estados de interfaz sigan funcionando para los mismos consumidores.

## Pautas para Angular

- Preferí componentes standalone y servicios con responsabilidades claras, respetando compatibilidad y arquitectura del proyecto.
- Preferí signals para estado, `computed()` para derivados e `inject()` para dependencias donde la versión y los patrones del módulo lo permitan. `readonly` protege la referencia de una signal y permite actualizar su valor si es writable.
- Usá `input()` y `output()` como `readonly` cuando la versión lo soporte. Reservá `private` para miembros internos que no necesite el template; evitá exponer estado mutable innecesariamente.
- Preferí `@if`, `@for`, `@switch` y `@let` cuando estén disponibles. Mantené templates simples, claves de seguimiento estables y pipes desde el template.
- En Angular web/Ionic, integrá APIs con `HttpClient`, tipos y manejo de errores coherentes con el repo. Evitá suscripciones manuales innecesarias y limpiá recursos según el ciclo de vida.
- Conservá el modelo de formularios y estado adoptado; usá formularios reactivos cuando correspondan, con validación, estados de carga/error y feedback accesible. Reutilizá servicios de página para coordinar flujos y servicios de dominio para validar/persistir cuando el proyecto ya los separe. Conservá rutas y contratos fuera del alcance.
- Para Ionic o Angular Native, consultá [runtimes móviles](references/mobile.md).

## Verificación y entrega

Usá el framework y comandos existentes; preferí Vitest si ya está adoptado. Verificá el comportamiento nuevo, corregido o preservado. Cubrí errores y límites relevantes sin mocks excesivos. Ejecutá primero el caso afectado y luego typecheck, lint o build según el impacto.

Si cambia la interfaz, revisá labels, semántica, foco, teclado y estados de carga/error. Diferenciá comprobaciones automáticas de las pruebas visuales o de dispositivo que realmente ejecutaste.

Revisá el diff para eliminar cambios ajenos al pedido. Informá qué cambió, verificaciones y límites pendientes; no afirmes funcionamiento sin evidencia.
