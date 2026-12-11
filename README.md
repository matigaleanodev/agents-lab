# Agent Lab

Configuración reutilizable de Codex para proyectos personales, con procedimientos de definición, implementación, verificación y aprendizaje. Centraliza preferencias, procedimientos y roles para reducir instrucciones repetidas y decisiones inconsistentes.

Es independiente del Workspace privado: acá se versionan herramientas portables; cada proyecto conserva su arquitectura, contratos, recursos y documentación operativa.

## Organización

| Ruta | Responsabilidad |
| --- | --- |
| `AGENTS.md` | Reglas para trabajar en este repositorio |
| `instructions/AGENTS.md` | Plantilla de preferencias globales; requiere instalación explícita |
| `.agents/skills/` | Skills reconocibles dentro de este repo |
| `.codex/agents/` | Agentes locales, según soporte y confianza del cliente |
| `docs/` | Referencia de arquitectura, instalación y uso |
| `.local/` | Investigación y respaldos privados, ignorados por Git |

Consultá el [catálogo de skills y agentes](docs/skills.md) para elegir la herramienta según el trabajo.

## Uso

Abrí este repositorio como proyecto de Codex. Las skills de otro repo requieren [instalación](docs/installation.md).

```text
Usá $writing-for-agents para revisar las instrucciones de este proyecto.
Usá $to-spec para definir el comportamiento y la aceptación de este cambio.
Usá $cloud-api para agregar GET /items con las convenciones del proyecto.
Delegá en code-reviewer la revisión de esta rama contra main.
```

La inicialización del repo no instala preferencias globales. Para instalarlas, actualizarlas, restaurarlas o desinstalarlas, seguí [instalación](docs/installation.md). Para extender y probar las herramientas, consultá [skills](docs/skills.md), [agentes](docs/agents.md) y [verificación](docs/validation.md).

[Arquitectura](docs/architecture.md) · [Convenciones](docs/conventions.md) · [Referencia oficial](docs/codex-reference.md)
