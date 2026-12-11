# Selección de modelos

Fuentes oficiales verificadas el **11 de diciembre de 2026**. La asignación equipara tipos de trabajo entre clientes. Los niveles de esfuerzo pertenecen a cada modelo.

| Agente | Claude Code, alias configurado | Codex, ID configurado | Esfuerzo configurado |
| --- | --- | --- | --- |
| `architect` | `opus` | `gpt-6.2-astra` | `high` |
| `implementer` | `sonnet` | `gpt-6.2-sol` | `medium` |
| `code-reviewer` | `opus` | `gpt-6.2-astra` | `high` |
| `security-reviewer` | `opus` | `gpt-6.2-astra` | `high` |
| `test-engineer` | `sonnet` | `gpt-6.2-sol` | `medium` |

## Identificadores y precedencia

- **Claude Code.** Los perfiles usan `model` y `effort`. Con la API directa de Anthropic y un cliente actual, los alias resuelven a `claude-opus-5-5` y `claude-sonnet-5-5`. El proveedor, el cliente y los overrides de familia pueden cambiar la resolución. Opus 5.5 requiere 2.1.280 o posterior y Sonnet 5.5, 2.1.284 o posterior. Al delegar, un modelo explícito por invocación puede ganar sobre el perfil. Un override forzado de subagentes también puede cambiarlo. El esfuerzo explícito de la invocación prevalece sobre el campo del perfil; `CLAUDE_CODE_EFFORT_LEVEL` prevalece sobre ambos. El perfil configura el esfuerzo en la delegación. Para usar un perfil como sesión principal con `claude --agent`, indicá `--effort` si necesitás ese mismo nivel. Pueden aplicar límites del cliente u organización. [Configuración de modelos](https://code.claude.com/docs/en/model-config) · [Modelo y esfuerzo por agente](https://code.claude.com/docs/en/sub-agents#choose-a-model)
- **Codex.** Los perfiles usan `model` y `model_reasoning_effort`. No se encontró un alias público dinámico para Astra o Sol en Codex. Se declaran los IDs estables publicados. Los valores que el perfil declara prevalecen sobre los resueltos desde la invocación, los defaults de agentes o el padre, según el esquema vigente. El proveedor y los permisos siguen dependiendo del padre. [Modelos de Codex](https://learn.chatgpt.com/docs/models) · [Esquema de agentes](https://learn.chatgpt.com/docs/agent-configuration/subagents#custom-agent-file-schema) · [Configuración](https://learn.chatgpt.com/docs/config-file/config-reference)

Confirmá los modelos y niveles ofrecidos por tu proveedor y cuenta antes de delegar. La lista publicada y los catálogos de un cliente sin autenticar no acreditan acceso de la cuenta. Si coincide el catálogo, una ejecución acotada y autorizada puede confirmar qué modelo y esfuerzo llegaron al proveedor. [Catálogo del App Server](https://learn.chatgpt.com/docs/app-server#list-models-modellist)

## Fallback y escalamiento

Si falta el modelo asignado o se informa una sustitución, registrá el modelo solicitado, el realmente usado si consta y qué trabajo quedó pendiente. Considerá solo alternativas cuya disponibilidad esté verificada y devolvé la decisión al agente principal o al usuario. `implementer` y `test-engineer` también devuelven el control si el trabajo supera el encargo. Escalar requiere otra decisión del agente principal.

El laboratorio no configura una cadena de fallback. En este checkout, `.claude/settings.json` establece `switchModelsOnFlag: false` para que Claude Code consulte antes de un cambio por clasificación en la sesión principal; si un subagente no puede consultar, falla y devuelve el control. Una cadena `fallbackModel` configurada en otro alcance o un override de mayor prioridad puede cambiar el resultado. Al copiar perfiles a otro proyecto, revisá su configuración efectiva. En Codex, el perfil declara el modelo solicitado; no hay una garantía de bloqueo de sustituciones del proveedor desde estos TOML. Revisá avisos y metadata antes de atribuir una ejecución al modelo solicitado. [Fallback de Claude Code](https://code.claude.com/docs/en/model-config#fallback-model-chains) · [Precedencia de ajustes](https://code.claude.com/docs/en/settings)

## Actualizar versiones

1. Consultá la documentación del proveedor y el catálogo del cliente autenticado. Elegí la versión estable más reciente de la familia que la cuenta pueda usar. Si el alias de Claude apunta a una versión anterior y hay otra estable disponible, usá temporalmente el ID nativo verificado para ese proveedor.
2. Si cambia un ID fijo de Codex, actualizá todos los perfiles de esa familia en el mismo cambio y esta matriz. Si el alias de Claude resuelve a la versión correcta, conservá el alias y actualizá el dato de referencia y la fecha.
3. Validá sintaxis, descubrimiento, esfuerzo y disponibilidad. Para un experimento reproducible fijá un ID en un perfil descartable fuera del catálogo activo y registrá cliente, proveedor, modelo efectivo y esfuerzo. Esto evita cambiar los defaults del laboratorio.
