# Arquitectura

Agent Lab administra archivos declarativos. No contiene aplicación, servicio, infraestructura desplegable ni herramientas de build.

## Separación

- `AGENTS.md`: mantenimiento del laboratorio.
- `instructions/AGENTS.md`: preferencias portables para integrar, con autorización, en el home de Codex.
- `.agents/skills/*/SKILL.md`: procedimientos especializados, con carga bajo demanda.
- `.codex/agents/*.toml`: roles con `name`, `description` y `developer_instructions`.
- `docs/`: referencia pública; `.local/`: evidencia privada y descartable.

Las rutas nativas permiten descubrimiento local sin duplicar archivos en `skills/` o `agents/`. La instalación personal copia archivos; no requiere enlaces simbólicos. El Workspace privado sigue siendo dueño de sus proyectos y de la operación de sus entornos.

## Alcance

Las instrucciones globales aportan preferencias; las de cada repositorio precisan contratos y procedimientos. Una skill describe cómo trabajar. Un agente define un rol delegado. El modelo y su esfuerzo son configuración del cliente, no una skill ni un reemplazo de permisos.

Los roles no fijan modelo, proveedor ni esfuerzo: heredan los del padre. Sus restricciones de edición son instrucciones de comportamiento, no un sandbox independiente. No se altera la configuración de seguridad para instalarlos.

No hay delegación automática ni promesas de ahorro de tokens. Cada agente añade su propio trabajo y contexto; usalo ante una necesidad concreta y con delegación solicitada por el usuario o por instrucciones aplicables.

Los contratos, nombres de recursos, regiones, cuentas y permisos se resuelven en el proyecto destino. No se transporta configuración operativa del Workspace.

## Elegir qué cargar

1. Aplicá las instrucciones del entorno y leé solo las fuentes del proyecto que gobiernan el cambio. El contrato vigente y el código o pruebas observados sirven para distintos tipos de evidencia; registrá discrepancias antes de cambiar su significado.
2. Usá el trabajo directo para un cambio claro y acotado. Si una tarea necesita un procedimiento reusable, elegí el que produzca el resultado pedido.
3. Abrí una referencia local solo cuando su condición de lectura se cumpla. Un resultado puede alimentar otro procedimiento por decisión del agente principal o mención del usuario. La selección de una skill no encadena las demás.
4. Delegá una responsabilidad acotada cuando esté autorizada y aporte pericia o revisión independiente. Pasá objetivo, límites, fuentes necesarias y resultado esperado.

| Objetivo | Opciones representativas |
| --- | --- |
| Exploración y definición | `grill-with-docs` si falta una decisión; `to-spec` para describir comportamiento verificable |
| Implementación | Skill técnica según proyecto; `prototype` para una hipótesis descartable |
| Verificación | `api-contract-testing` para HTTP; roles de revisión o pruebas cuando se deleguen |
| Continuidad y aprendizaje | `workspace-management` para seguimiento; `retro` para aprendizaje; `writing-for-agents` para mejorar instrucciones |
| Referencias especializadas | Modelado, tickets y variantes técnicas dentro de la skill dueña |

Una errata puede cerrarse con la revisión del diff. Una migración puede requerir aclarar una discrepancia, definir paridad y usar las skills técnicas de implementación y verificación en las fases correspondientes.

## Mantenimiento

Agregá una skill cuando exista un procedimiento repetido; agregá un agente cuando exista una responsabilidad delegable distinta. No crees placeholders para herramientas futuras. Las nuevas capacidades deben incluir instrucciones, alcance y una forma de verificación proporcional.

Las rutas y formatos se apoyan en la [referencia oficial](codex-reference.md). No se usan tablas antiguas de registro de agentes ni campos de sandbox dentro de los roles.
