# Agentes

Cada responsabilidad tiene un perfil TOML en `.codex/agents/` y uno Markdown con frontmatter en `.claude/agents/`. Los nombres son iguales y se registran mediante las rutas nativas. La [política de modelos](model-selection.md) define qué modelo y esfuerzo debe usar cada responsabilidad.

| Rol | Resultado esperado | Edición |
| --- | --- | --- |
| `architect` | Recomendación con restricciones, alternativas, riesgos y plan | Solo si se pide explícitamente |
| `implementer` | Cambio delimitado y verificación relevante | Dentro de la tarea autorizada |
| `code-reviewer` | Hallazgos por gravedad, archivo, condición e impacto | Solo con autorización explícita |
| `security-reviewer` | Riesgos de seguridad con evidencia, impacto y corrección proporcionada | Sin ediciones |
| `test-engineer` | Estrategia y evaluación de pruebas priorizadas por riesgo; tests si se autorizan | Solo pruebas dentro del alcance autorizado |

Delegá solo cuando lo autoricen el pedido o las instrucciones aplicables. Cada rol devuelve el resultado al agente principal. Para una tarea pequeña, el agente principal puede resolverla directamente. Si se delega, pasá objetivo, alcance de edición, fuentes y verificación esperada. Para revisión independiente, pasá criterios, diff y referencias mínimas en un contexto nuevo.

`architect` compara opciones técnicas cuando el objetivo exige análisis delegado. Las preguntas de requisitos y los criterios de aceptación pueden trabajarse directamente con `requirements-review` y `feature-specification`.

`code-reviewer` conserva la revisión general. Reservá `security-reviewer` para auditorías o cambios en autenticación, autorización, IAM y configuración sensible; no ejecutes ambos por defecto. Revisa aplicaciones, AWS y CI según la evidencia, sin pruebas ofensivas sobre sistemas reales ni acceso innecesario a secretos.

El agente principal o `implementer` eligen los procedimientos técnicos y las verificaciones proporcionales al cambio. `implementer` sigue escribiendo los tests normales de una funcionalidad. Usá `test-engineer` para estrategia, regresiones complejas, cobertura crítica, tests inestables o contratos relevantes. Reutiliza el framework existente y puede aplicar `api-contract-testing` si está disponible; no requiere instalarla ni modifica código productivo para hacer pasar tests.

`security-reviewer` trabaja sin editar ni consultar valores secretos. `code-reviewer` tampoco hace commits, pushes o despliegues. Para roles que admiten cambios, la autorización sigue limitada a la tarea y a las operaciones expresamente habilitadas. Su disponibilidad depende del soporte y la confianza del cliente; las skills se usan solo cuando correspondan.

```text
Delegá en architect el análisis de cómo dividir estos handlers, sin editar archivos.
Delegá en implementer el cambio aprobado en GET /items, preservando el contrato.
Delegá en code-reviewer la revisión del diff contra main; priorizá regresiones.
Delegá en security-reviewer la revisión de autorización de estos endpoints, sin editar ni consultar secretos.
Delegá en test-engineer el análisis de esta suite inestable y una propuesta de casos, sin editar.
```

En Codex, elegí el sandbox y las aprobaciones del padre según el trabajo autorizado. En Claude Code, los perfiles retiran la herramienta `Agent`; `security-reviewer` dispone solo de `Read`, `Grep` y `Glob`. En los otros roles de Claude Code, los permisos efectivos siguen dependiendo del entorno y del alcance de la delegación.

## Agregar o ajustar un agente

Mantené un perfil por responsabilidad en cada cliente. Hacé coincidir el nombre de archivo y `name`. Si cambia un límite, un resultado o la condición de activación, actualizá ambos perfiles en el mismo cambio.

Comprobá sintaxis TOML, frontmatter YAML, paridad de los roles y descubrimiento con los clientes instalados. Validá comportamiento en una tarea acotada cuando se autorice delegación; verificá resultado y ausencia de efectos fuera de alcance.

Si el cliente no reconoce estos archivos, conservá el rol como referencia e incluí sus instrucciones manualmente en la tarea principal. No afirmes que un rol referenciado manualmente fue cargado como agente. No actualices el cliente ni agregues configuraciones antiguas por suposición.
