---
name: feature-specification
description: Especificar cambios en contratos, estados o componentes con criterios de aceptación trazables. Usar cuando el objetivo está definido y el comportamiento requiere un acuerdo explícito.
---

# Especificar una funcionalidad

1. Delimitá objetivo, alcance y consumidores. Enlazá las fuentes vigentes que determinan el comportamiento. Usá el código y las pruebas como evidencia del estado observado y registrá las discrepancias con el contrato. Consultá [modelado de dominio](references/domain-modeling.md) cuando haya estados o relaciones que cambien las reglas.
2. Armá un registro breve con una fila por regla o decisión, estado y fuente. Cada afirmación aparece una sola vez. Usá estos estados:
   - **Requisito confirmado** — regla que consta en una fuente vigente o decisión aprobada. Indicá la fuente exacta de cada condición y efecto.
   - **Decisión propuesta** — cambio concreto que requiere aprobación, con su impacto observable.
   - **Supuesto sin validar** — dato inferido o faltante. Indicá de qué depende.
   - **Contradicción** — enunciados incompatibles y sus fuentes. Mantené visible la regla vigente y la alternativa sin decidir. Si hace falta aclararlas, usá `requirements-review` cuando esté disponible.
   - **Pregunta pendiente** — decisión o evidencia necesaria para cerrar un punto. Identificá qué criterio quedaría bloqueado.
3. Antes de redactar cada criterio, comprobá que todas sus condiciones, acciones y efectos estén en el registro de requisitos confirmados. Al probar esa trazabilidad, citá la frase que establece cada condición relevante, no solo el nombre del archivo. Si depende de una propuesta, de un supuesto o de una contradicción, marcalo como pendiente y excluilo de los criterios definitivos. Conservá errores, compatibilidad y efectos en la medida en que las fuentes los establezcan.
4. Cuando haya estados o plazos, verificá cada operación por separado. Por ejemplo, cancelación manual y expiración automática tienen disparadores y estados elegibles propios. En un plazo, asentá por separado el evento que inicia el reloj, la duración y el operador del límite. Describí casos antes, en y después cuando el umbral completo esté definido. Si la fuente solo da duración e inclusión y omite el evento inicial, preguntá qué inicia el reloj. Dejá pendiente toda aceptación que fije el instante de expiración. Tampoco uses el evento inferido en invariantes, escenarios o subtareas. Podés confirmar por separado qué estados son elegibles y cuáles se excluyen.
5. Entregá alcance, registro y criterios definitivos en la respuesta o en el documento autorizado. Al revisar el borrador, quitá de los criterios toda condición que figure como pendiente en el registro. Vinculá el plan vigente cuando exista. Si se pide dividir el trabajo, consultá [descomposición en tareas](references/tickets.md). Los cambios de contrato y la publicación de tareas requieren autorización propia.
