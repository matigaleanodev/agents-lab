# Referencia de Claude Code

Verificación documental del **11 de diciembre de 2026**. Se describe el cliente local. Las superficies cloud y las políticas administradas tienen sus propios alcances.

## Instrucciones y configuración

Claude Code carga instrucciones administradas, personales y del proyecto. Los `CLAUDE.md` del árbol se combinan y los más cercanos aportan contexto específico; las instrucciones de subdirectorios pueden cargarse al acceder a esos archivos. `@ruta` importa un archivo con ruta relativa al documento que lo importa. El `CLAUDE.md` de Agent Lab importa `@AGENTS.md` desde la raíz. Para preferencias personales, reutilizá la fuente portable con la [guía de instalación](installation.md). [Memoria e imports](https://code.claude.com/docs/en/memory) · [Precedencia de configuración](https://code.claude.com/docs/en/settings)

## Skills

Claude Code busca skills personales en `~/.claude/skills/` y locales en `.claude/skills/`. La ruta canónica del laboratorio se carga mediante el manifiesto nativo y `claude --plugin-dir .` desde la raíz. La descripción se usa para seleccionar el procedimiento. Al usarlo se carga el cuerpo, que enlaza archivos de referencia para las variantes pertinentes. `agents/openai.yaml` conserva la interfaz de Codex; las skills de Claude se describen en el frontmatter de `SKILL.md`. [Skills](https://code.claude.com/docs/en/skills) · [Manifiesto y rutas](https://code.claude.com/docs/en/plugins/manifest-reference)

## Agentes

Los agentes Markdown locales viven en `.claude/agents/` y los personales en `~/.claude/agents/`. Una definición del proyecto gana sobre la personal del mismo nombre, salvo overrides de mayor prioridad, como definiciones administradas o `--agents`. Los perfiles usan campos nativos para modelo, esfuerzo y alcance de herramientas. El manifiesto publica las skills; los perfiles conservan los nombres sin prefijo al instalarlos en las rutas nativas de agentes. [Agentes, prioridades y herramientas](https://code.claude.com/docs/en/sub-agents) · [Política de modelos](model-selection.md)
