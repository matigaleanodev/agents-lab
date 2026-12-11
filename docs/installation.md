# Instalación

Estos pasos modifican configuración fuera del repo: ejecutalos solo después de autorizar la instalación. La inicialización del laboratorio no los ejecuta. No hay instalador automático ni dependencias globales.

## Elegir alcance y host

| Contenido | Codex personal / proyecto | Claude Code personal / proyecto |
| --- | --- | --- |
| Skills de `.agents/skills/` | `~/.agents/skills/` / `.agents/skills/` | `~/.claude/skills/` / `.claude/skills/` |
| Perfiles nativos | `$CODEX_HOME/agents/` / `.codex/agents/` | `~/.claude/agents/` / `.claude/agents/` |
| Preferencias de `instructions/AGENTS.md` | Integración manual en `$CODEX_HOME/AGENTS.md` | Importación en `~/.claude/CLAUDE.md` |

`CODEX_HOME` usa `~/.codex` por defecto. Si `CLAUDE_CONFIG_DIR` está definido, usá ese directorio para los destinos personales de Claude Code. Elegí el host que ejecuta el cliente. En Windows, `~` suele corresponder a `$env:USERPROFILE`. En WSL, corresponde al home Linux, aunque abras el checkout desde Windows.

## Cargar el checkout sin copiar skills

Codex descubre las skills y los roles en el checkout. En Claude Code, ejecutá `claude --plugin-dir .` desde la raíz, en PowerShell o en WSL. Invocá una skill con `/agent-lab:nombre`. Para usar la misma fuente desde otro proyecto, pasá la ruta del checkout con `claude --plugin-dir RUTA`. Eso carga las skills del laboratorio para esa sesión. Instalá los perfiles de agente de forma separada en la ruta nativa si querés usarlos desde otro proyecto. Las instrucciones del proyecto siguen siendo las del directorio donde iniciás la sesión.

Para una instalación parcial, copiá las carpetas elegidas completas, con sus referencias. Si usás `api-migration` junto con `cloud-api`, ubicá ambas en la misma raíz. La [guía de skills](skills.md#descubrimiento-e-instalación-parcial) explica el modo autónomo. Elegí plugin o copia para evitar nombres duplicados en una misma sesión.

## Preparar y simular en PowerShell

Desde la raíz de Agent Lab, calculá las rutas sin escribir archivos:

```powershell
$labRoot = (Get-Location).ProviderPath
$labClient = "codex" # codex o claude
$labUserRoot = [Environment]::GetFolderPath([Environment+SpecialFolder]::UserProfile)
$labCodexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $labUserRoot '.codex' }
$labClaudeHome = if ($env:CLAUDE_CONFIG_DIR) { $env:CLAUDE_CONFIG_DIR } else { Join-Path $labUserRoot '.claude' }
if ($labClient -eq 'codex') {
    $labSkillRoot = Join-Path $labUserRoot '.agents/skills'
    $labAgentRoot = Join-Path $labCodexHome 'agents'
    $labAgentSource = '.codex/agents'
    $labAgentPattern = '*.toml'
} elseif ($labClient -eq 'claude') {
    $labSkillRoot = Join-Path $labClaudeHome 'skills'
    $labAgentRoot = Join-Path $labClaudeHome 'agents'
    $labAgentSource = '.claude/agents'
    $labAgentPattern = '*.md'
} else {
    throw "Cliente no reconocido: $labClient"
}
$labSkills = @(Get-ChildItem -LiteralPath (Join-Path $labRoot '.agents/skills') -Directory -ErrorAction Stop |
    Where-Object { Test-Path -LiteralPath (Join-Path $_.FullName 'SKILL.md') -PathType Leaf } |
    Sort-Object Name)
$labAgents = @(Get-ChildItem -LiteralPath (Join-Path $labRoot $labAgentSource) -Filter $labAgentPattern -File -ErrorAction Stop |
    Sort-Object Name)
if (!$labSkills.Count -or !$labAgents.Count) { throw 'No se encontraron herramientas; revisá la raíz del repo.' }

# Revisá todas las colisiones antes de copiar.
foreach ($labSkill in $labSkills) {
    $labTarget = Join-Path $labSkillRoot $labSkill.Name
    if (Test-Path -LiteralPath $labTarget) { throw "Ya existe: $labTarget; compará y respaldá antes de actualizar." }
}
foreach ($labFile in $labAgents) {
    $labTarget = Join-Path $labAgentRoot $labFile.Name
    if (Test-Path -LiteralPath $labTarget) { throw "Ya existe: $labTarget; compará y respaldá antes de actualizar." }
}

New-Item -ItemType Directory -Path $labSkillRoot,$labAgentRoot -Force -WhatIf -ErrorAction Stop
foreach ($labSkill in $labSkills) {
    Copy-Item -LiteralPath $labSkill.FullName -Destination (Join-Path $labSkillRoot $labSkill.Name) -Recurse -WhatIf -ErrorAction Stop
}
$labAgents |
    ForEach-Object { Copy-Item -LiteralPath $_.FullName -Destination (Join-Path $labAgentRoot $_.Name) -WhatIf -ErrorAction Stop }
```

Con autorización y colisiones resueltas, repetí el bloque sin `-WhatIf`. La simulación muestra destinos; no prueba permisos efectivos ni valida el contenido. Se copian carpetas que contienen `SKILL.md` y archivos de agente del formato elegido; no hace falta mantener una lista de nombres. Las comprobaciones de colisión anteceden a toda escritura. Reejecutalas al instalar; no uses `-Force` en las copias para resolver diferencias.

Para una instalación por proyecto, sustituí los dos destinos del bloque por las rutas locales de la tabla y comprobá colisiones. En WSL podés seguir los mismos pasos con `pwsh` si está disponible o hacerlo con Bash: elegí las rutas de la tabla, comprobá todos los destinos con `test -e` y `test -L`, creá solo los directorios necesarios con `mkdir -p` y copiá cada carpeta autorizada con `cp -R` y cada perfil con `cp`. Si alguno ya existe, compará y respaldá antes de escribir. Para Claude Code, copiá los Markdown de agente y revisá [la política de fallback](model-selection.md#fallback-y-escalamiento) en la configuración del proyecto receptor.

## Instrucciones globales

Para Claude Code, importá con `@ruta` una copia autorizada de la plantilla portable desde el `CLAUDE.md` personal. Conservá el archivo existente y usá una ruta relativa a ese archivo o una ruta absoluta del host. Para un destino por proyecto que mantenga reglas compartidas en `AGENTS.md`, `@AGENTS.md` desde `CLAUDE.md` evita dos textos. Los pasos de abajo corresponden a la integración personal de Codex.


Antes de editar `AGENTS.md`, revisá también `AGENTS.override.md`: puede tener prioridad. Respaldá el archivo global existente fuera del contenido publicable y compará con `instructions/AGENTS.md`. Integrá las preferencias manualmente sin duplicar reglas ni quitar restricciones existentes.

Si no existe el archivo, podés copiar la plantilla después de comprobar la ruta. No copies el `AGENTS.md` raíz del laboratorio como instrucciones globales: contiene reglas de mantenimiento propias del repo.

No hace falta reemplazar `config.toml`, fijar un modelo o habilitar permisos para estas herramientas. Si el cliente no soporta agentes independientes, seguí la alternativa de [agentes](agents.md).

## Actualizar

Obtené la revisión deseada del repo sin publicar cambios. Descubrí las fuentes con `$labSkills` y `$labAgents` del bloque anterior; compará contenido y hashes con las copias instaladas. Si coinciden, no hace falta reemplazarlas. Revisá el diff antes de sincronizar; la copia instalada puede tener modificaciones propias. Guardá un respaldo de cada ruta que vayas a reemplazar en un directorio privado, conservando la misma estructura, y anotá origen/destino en un registro local de instalación.

Con autorización para reemplazar, copiá las carpetas de skills completas y los perfiles nativos correspondientes. No copies la carpeta `.codex` entera ni el home personal. Para retirar archivos obsoletos, comprobá que pertenecen a la copia administrada y no contienen cambios propios; el reemplazo completo de una carpeta requiere la misma revisión y respaldo.

Si una skill administrada cambió de nombre, verificá su pareja origen/destino en el registro local. Con autorización para actualizar, respaldá la copia anterior, instalá la carpeta completa con el nombre nuevo y comprobá el descubrimiento y buscá menciones antiguas en prompts, instrucciones y documentación consumidora. Actualizá los usos que tengas autorización para editar antes de retirar una copia que todavía consuman. Retirá la copia anterior solo después de verificar su procedencia y preservar ajustes propios.

Mantené la integración global de `AGENTS.md` manual. No descargues helpers o dependencias globales como parte de actualizar contenido.

## Comprobar, restaurar y desinstalar

Reiniciá el cliente si no ve los cambios. Abrí un proyecto de prueba, comprobá skills y agentes según [verificación](validation.md) y pedí un resumen de las fuentes de instrucciones activas. Esa comprobación con modelo consume una interacción.

Para Claude Code con el plugin local, basta iniciar la siguiente sesión sin `--plugin-dir`. Para restaurar una copia instalada, compará con el respaldo, preservá cambios posteriores y recuperá solo las rutas de esa instalación. Si un archivo no existía antes, retiralo únicamente si sigue siendo la copia administrada.

Para desinstalar, revisá y retirá solo las carpetas de skills y los perfiles nativos registrados en esa instalación. Restaurá el global desde respaldo o quitá únicamente el bloque integrado, conservando el resto. Usá primero `Remove-Item -LiteralPath RUTA -Recurse -WhatIf` sobre cada ruta exacta; no borres raíces completas como `~/.agents` o `~/.codex`. El borrado real requiere autorización aplicable. No elimines autenticación, cachés ni sesiones.

## Herramientas oficiales

`$skill-creator` permite crear o ajustar skills y sus helpers validan formato. `$skill-installer` permite instalar desde repositorios; una vez publicados estos archivos, indicá `matigaleanodev/agents-lab` y las rutas `.agents/skills/...`. Comprobá el destino que el helper propone antes de autorizarlo. El instalador de skills de Codex no instala instrucciones globales ni agentes. No se necesita instalar nada desde GitHub para probar la copia local.
