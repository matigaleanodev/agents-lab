# Agent Lab

Configuración reutilizable de Claude Code y Codex para proyectos personales, con procedimientos de definición, implementación, verificación y aprendizaje. Centraliza preferencias, procedimientos y roles para reducir instrucciones repetidas y decisiones inconsistentes.

Es independiente del Workspace privado: acá se versionan herramientas portables; cada proyecto conserva su arquitectura, contratos, recursos y documentación operativa.

## Organización

| Ruta | Responsabilidad |
| --- | --- |
| `AGENTS.md` | Reglas para trabajar en este repositorio |
| `instructions/AGENTS.md` | Plantilla de preferencias globales; requiere instalación explícita |
| `.agents/skills/` | Fuente canónica de las skills de ambos clientes |
| `.claude-plugin/plugin.json` | Adaptador nativo para cargar el catálogo en Claude Code |
| `.claude/agents/` y `.codex/agents/` | Los mismos cinco roles en los formatos nativos |
| `CLAUDE.md` | Importa las instrucciones de este repositorio |
| `docs/` | Referencia de arquitectura, instalación y uso |
| `.local/` | Investigación y respaldos privados, ignorados por Git |

Consultá el [catálogo de skills y agentes](docs/skills.md) para elegir la herramienta según el trabajo.

## Uso

En Codex, abrí este repositorio como proyecto. En Claude Code, abrí el checkout y ejecutá `claude --plugin-dir .` para cargar sus skills. Para usar el catálogo desde otros proyectos, consultá la [instalación](docs/installation.md).

```text
Usá $agent-documentation para resolver duplicación en las instrucciones de este proyecto.
Usá $feature-specification para definir criterios de aceptación respaldados por fuentes.
Usá $frontend-engineering para refactorizar este formulario Angular y verificar el comportamiento.
Usá $cloud-api para agregar GET /items con las convenciones del proyecto.
Delegá en code-reviewer la revisión de esta rama contra main.
```

Los ejemplos de skills usan la mención de Codex. En Claude Code con el plugin, usá comandos como `/agent-lab:feature-specification`.

La inicialización del repo no instala preferencias globales. Para instalarlas, actualizarlas, restaurarlas o desinstalarlas, seguí [instalación](docs/installation.md). Para extender y probar las herramientas, consultá [skills](docs/skills.md), [agentes](docs/agents.md) y [verificación](docs/validation.md).

[Arquitectura](docs/architecture.md) · [Convenciones](docs/conventions.md) · [Modelos](docs/model-selection.md) · [Referencia Claude Code](docs/claude-reference.md) · [Referencia Codex](docs/codex-reference.md)
