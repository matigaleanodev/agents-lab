---
name: to-spec
description: Especificar un cambio con objetivo definido que cruza contratos, estados o componentes y requiere criterios de aceptación. Usar antes de implementar; para cambios triviales basta el criterio de cierre del pedido.
---

# Especificar un cambio

1. Ubicá la fuente vigente y reutilizá decisiones, arquitectura y contratos existentes por referencia. Delimitá objetivo, alcance y exclusiones. Si una incertidumbre cambia el contrato o el alcance, dejala pendiente de decisión; podés usar `$grill-with-docs` si está disponible y hace falta aclararla.
2. Definí comportamiento observable, contratos y consumidores afectados, restricciones técnicas, errores, límites y compatibilidad. Para invariantes o transiciones complejas, consultá [modelado de dominio](references/domain-modeling.md).
3. Formulá criterios que indiquen condición, acción y resultado verificable, con evidencia esperada. Para un umbral, comprobá antes, en y después del límite. Incluí casos de fallo o recuperación si tienen impacto. Si una regla de negocio está pendiente, evitá fijar valores, estados o efectos sin respaldo. Separá riesgos, supuestos y preguntas del comportamiento acordado.
4. Entregá una especificación proporcional en la fuente autorizada o en la respuesta. Enlazá el plan vigente para evitar duplicarlo. Si se pide convertir la especificación en trabajo ejecutable, consultá [descomposición en tareas](references/tickets.md). Publicar issues o cambiar contratos requiere autorización aplicable.
