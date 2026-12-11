# Catálogo

La fase orienta la elección según el objetivo de la sesión. Usá una skill por mención explícita o por coincidencia con su descripción. Codex usa `$nombre`. Claude Code usa `/agent-lab:nombre` con el plugin o `/nombre` cuando la carpeta se instala en su ruta de skills. El catálogo inicial expone metadatos; el cuerpo y las referencias se consultan cuando aportan al pedido. Los agentes se invocan por delegación autorizada. Consultá [arquitectura](architecture.md) para las reglas de composición.

| Herramienta | Tipo | Estado | Responsabilidad | Activación |
| --- | --- | --- | --- | --- |
| `requirements-review` | Skill | Nueva | Contrastar requisitos con sus fuentes y abrir decisiones pendientes | Requisitos ambiguos con impacto en alcance, contrato o restricciones |
| `feature-specification` | Skill | Nueva | Separar reglas confirmadas de propuestas y definir aceptación trazable | Cambio definido con varios contratos, componentes o estados |
| `frontend-engineering` | Skill | Modificada | Implementar, corregir, refactorizar y validar frontend con foco en Angular | Cambios acotados, adaptados al stack y al runtime; excluir erratas y upgrades |
| `cloud-api` | Skill | Modificada | Implementar y mantener APIs AWS CDK | API nueva o cambio concreto en API serverless con CDK |
| `api-migration` | Skill | Modificada | Preservar contratos, convivencia y recuperación al migrar a CDK | Fase autorizada de una migración existente |
| `technical-spike` | Skill | Nueva | Probar hipótesis técnicas con código descartable | Experimento local cuando inspeccionar fuentes no alcanza |
| `github-actions` | Skill | Modificada | Crear, revisar y diagnosticar workflows | Cambio o diagnóstico de un pipeline, permisos o artefactos |
| `api-contract-testing` | Skill | Conservada | Verificar HTTP y comparar implementaciones | Contrato HTTP afectado o verificación de paridad |
| `agent-documentation` | Skill | Nueva | Resolver duplicación y contradicciones con cambios mínimos | Crear o auditar documentación operativa para agentes |
| `workspace-management` | Skill | Modificada | Actualizar seguimiento y handoffs en un workspace existente | Seguimiento operativo significativo, con acceso y escritura autorizada |
| `engineering-retrospective` | Skill | Nueva | Convertir aprendizajes en propuestas comprobables | Funcionalidad o experimento terminado con aprendizajes relevantes |
| `architect` | Agente | Conservado | Recomendar alternativas arquitectónicas con evidencia | Delegación de una decisión compleja |
| `implementer` | Agente | Conservado | Entregar un cambio delimitado y verificado | Delegación de una unidad implementable |
| `code-reviewer` | Agente | Conservado | Detectar regresiones, bugs y contratos rotos | Delegación de revisión sobre un cambio concreto |
| `security-reviewer` | Agente | Conservado | Analizar riesgos de seguridad con evidencia | Delegación de una auditoría o revisión sensible |
| `test-engineer` | Agente | Conservado | Diseñar o evaluar pruebas críticas | Delegación de estrategia, regresiones complejas o suites inestables |
| `domain-modeling.md` | Referencia | Nueva | Vocabulario, invariantes y transiciones | Desde `feature-specification` cuando el comportamiento depende de estados o relaciones complejas |
| `tickets.md` | Referencia | Nueva | Unidades ejecutables y criterios de cierre | Desde `feature-specification` si se pide descomponer el trabajo |
| `mobile.md` | Referencia | Extraída | Ionic y Angular Native | Desde `frontend-engineering` para esos runtimes |
| `aws-operations.md` | Referencia | Extraída | Preparar operaciones AWS con alcance autorizado | Desde `cloud-api` si la tarea incluye operaciones AWS |
| `aws-oidc.md` | Referencia | Extraída | Identidad y permisos AWS desde CI | Desde `github-actions` cuando el workflow autentica contra AWS |

## Decisiones del catálogo

- `frontend-engineering` comprueba el stack del módulo. Ofrece convenciones específicas para Angular y una referencia móvil para Ionic y Angular Native. Las variantes de AWS de `cloud-api` y `github-actions` también tienen referencias propias.
- `api-migration` mantiene la secuencia propia de una migración, con `cloud-api` para implementar y `api-contract-testing` como opción para paridad. Esta última también se usa en cambios HTTP sin migración.
- `workspace-management` sigue sirviendo a otros workspaces que tienen reglas administrativas propias. Esas reglas deciden el destino. El handoff conserva un procedimiento acotado dentro de la skill; `engineering-retrospective` trata el aprendizaje después de una entrega.
- `requirements-review` identifica qué decisiones faltan. `feature-specification` convierte las reglas confirmadas en criterios y deja visibles los puntos abiertos. El modelado y la descomposición de tareas se consultan como referencias cuando cambian el trabajo.
- La propuesta `implement` queda cubierta por el agente principal o `implementer` cuando se delega, más la skill técnica relevante. `code-review` duplicaría la revisión existente y su rol independiente. Aplicá TDD según el comportamiento que se modifica y las convenciones del proyecto; la estrategia compleja puede delegarse a `test-engineer`.
- `technical-spike` separa el experimento descartable de la implementación entregable. `agent-documentation` revisa lo que guía al agente y complementa el seguimiento operativo.

## Descubrimiento e instalación parcial

Usá el selector de skills del cliente o una mención explícita. Ante entradas omitidas del catálogo inicial, comprobá el selector y la ruta de la copia activa. Reiniciá la sesión si el cliente conserva el catálogo anterior.

La fuente de ambos clientes está en `.agents/skills/`. El manifiesto de Claude Code lee esas carpetas directamente y `agents/openai.yaml` sigue siendo específico de Codex. Las referencias dentro de una skill viajan con su carpeta. El enlace de `api-migration` a `cloud-api` funciona cuando ambas carpetas son hermanas. Si se distribuye solo la primera o se instalan en alcances diferentes, buscá la skill por nombre entre las disponibles, o seguí el procedimiento autónomo de migración y la documentación del proyecto. Ningún enlace activa otra skill por sí mismo.

## Crear y actualizar

Usá `$skill-creator` con un procedimiento concreto, un alcance y ejemplos reales. Guardá el resultado en `.agents/skills/NAME/`. El formato mínimo es:

```yaml
---
name: example-skill
description: Procedimiento concreto y condición de uso.
---
```

Después escribí instrucciones útiles y proporcionadas. Usá `references/`, `assets/` o `scripts/` únicamente cuando resuelvan una necesidad; no copies manuales ni agregues scaffolding sin uso. `agents/openai.yaml` es opcional y sus campos deben coincidir con la skill. Los helpers oficiales de `skill-creator` pueden inicializarlo o generarlo.

Antes de actualizar una skill instalada, compará su contenido con la fuente, respaldá la copia y verificá que no tenga ajustes propios. Seguí [instalación](installation.md) y [verificación](validation.md). El validador oficial comprueba formato; las decisiones se evalúan con tareas representativas.

[Formato y mecanismos oficiales](https://learn.chatgpt.com/docs/build-skills).
