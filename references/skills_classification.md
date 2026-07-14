# Clasificación Completa de Skills para Vue 3 + JS + Node + Quasar

> **Stack**: Vue 3 (`<script setup>`) · JavaScript · Node.js · Quasar Framework  
> **Agente**: Antigravity / OpenCode  
> **Criterio**:  
> - ✅ **ADOPTAR** = directamente útil para el stack  
> - ⚙️ **ADAPTAR** = útil condicionalmente  
> - ❌ **DESCARTAR** = no relevante

---

## ✅ ADOPTAR (10 skills)

### mcp-installer
- **Propósito**: Encontrar, instalar y configurar servidores MCP en OpenCode/Antigravity.
- **Razón**: La integración de MCPs extiende el agente directamente en proyectos Node/Vue.
- **Reglas clave**:
  - Buscar en catálogo local primero, luego online
  - Configurar en `opencode.json` bajo clave `mcp`
  - Usar `type: "local"` (stdio) o `type: "remote"` (SSE/HTTP)
  - Gestionar permisos con `permission` → `allow/ask/deny`
  - Documentar nuevos MCPs en `references/mcps/<name>.md`

---

### documentation-writer
- **Propósito**: Crear documentación técnica de alta calidad siguiendo el framework Diátaxis.
- **Razón**: Aplicable a cualquier proyecto Vue/Node para generar tutoriales, how-to guides, referencias y explicaciones.
- **Reglas clave**:
  - Distinguir entre Tutorial, How-to, Referencia y Explicación
  - Clarificar audiencia y alcance antes de escribir
  - Proponer TOC y esperar aprobación antes de generar contenido completo
  - Formato Markdown, lenguaje claro y preciso
  - No copiar de otros archivos salvo indicación explícita

---

### prompt-optimizer
- **Propósito**: Transformar requerimientos vagos en especificaciones precisas usando metodología EARS.
- **Razón**: Mejora la calidad de prompts para generar código Vue/Node más preciso y testeable.
- **Reglas clave**:
  - Aplicar patrones EARS: Ubiquitous, Event-driven, State-driven, Conditional, Unwanted behavior
  - Especificar métricas concretas (tiempos, porcentajes, condiciones)
  - Anclar en teorías de dominio (UX, seguridad, productividad)
  - Generar ejemplos reales, nunca placeholders
  - Salida estructurada: Role / Skills / Workflows / Examples / Formats

---

### prompt-library
- **Propósito**: Colección de prompts battle-tested para tareas de desarrollo comunes.
- **Razón**: Los prompts de debug, refactor, code review, API docs y testing son directamente aplicables al workflow Vue/Node.
- **Reglas clave**:
  - Usar prompts de rol: Expert Developer, Code Reviewer, Technical Writer
  - Plantillas para: debug, refactoring, tests, API docs, análisis de rendimiento y seguridad
  - Técnicas: Chain of Thought, Few-Shot Learning, Structured Output
  - Incluir siempre: objetivo claro, contexto, formato esperado y criterio de éxito

---

### opencode-agent-creator
- **Propósito**: Crear agentes especializados de OpenCode con configuración de prompts, modelos y permisos.
- **Razón**: Permite crear agentes dedicados a tareas Vue/Node/Quasar con permisos granulares.
- **Reglas clave**:
  - Archivos `.md` en `~/.config/opencode/agents/` (global) o `.opencode/agents/` (proyecto)
  - Frontmatter: `description`, `mode`, `model`, `temperature`, `permission`
  - Definir permisos mínimos necesarios para cada agente
  - El nombre del archivo = nombre del agente
  - Usar `permission.skill` con `"*": "deny"` + allows explícitos

---

### opencode-config
- **Propósito**: Configurar OpenCode mediante archivos JSON/Markdown para preferencias globales y por proyecto.
- **Razón**: Esencial para configurar modelos, permisos y comportamiento del agente en proyectos Vue/Node.
- **Reglas clave**:
  - Precedencia: remote → global → env var → proyecto → `.opencode/` → inline env
  - Formatos: `opencode.json` (JSON/JSONC) o Markdown con frontmatter YAML
  - Variables de sustitución: `{env:VAR}` y `{file:path}`
  - `$schema` para validación y autocompletado en editores
  - Verificar siempre contra documentación oficial (cambia frecuentemente)

---

### opencode-expert
- **Propósito**: Guía completa para usar OpenCode: CLI, atajos, agentes, slash commands, herramientas y configuración.
- **Razón**: Referencia operacional directa para el flujo de trabajo de desarrollo diario con el agente.
- **Reglas clave**:
  - Cambiar entre agentes Build/Plan con `Tab`
  - Usar `@filename` para fuzzy search de archivos en el proyecto
  - `/undo` y `/redo` para control de cambios (son apilables)
  - `opencode run "mensaje"` para ejecución no interactiva (CI/scripts)
  - Skills se descubren en `.opencode/skills/` o `~/.config/opencode/skills/`

---

### opencode-primitives
- **Propósito**: Referencia técnica de los primitivos de OpenCode: skills, plugins, MCPs y config.
- **Razón**: Base de conocimiento para implementar correctamente cualquier extensión del agente.
- **Reglas clave**:
  - Skills: `SKILL.md` con frontmatter `name` + `description` (obligatorios)
  - Nombre de skill: `^[a-z0-9]+(-[a-z0-9]+)*$`, máx 64 chars
  - Plugins locales en `.opencode/plugins/` o `~/.config/opencode/plugins/`
  - MCPs en `opencode.json` bajo `mcp` con `type: "local"` o `"remote"`
  - Citar siempre URLs oficiales de docs al implementar

---

### agent-architect
- **Propósito**: Crear y refinar agentes OpenCode mediante Q&A guiado para diseño de configuración.
- **Razón**: Proceso conversacional para diseñar agentes especializados en Vue/Node con los permisos correctos.
- **Reglas clave**:
  - Proceso en 4 fases: Propósito → Investigar dominio → Capacidades → Detalles → Revisión
  - Siempre preguntar sobre permisos explícitamente (no asumir defaults)
  - `permission.skill` SIEMPRE con `"*": "deny"` + allows explícitos
  - Descripción del agente debe incluir ejemplos de trigger específicos
  - Mostrar draft al usuario y pedir feedback antes de finalizar

---

### find-skills
- **Propósito**: Descubrir e instalar skills del ecosistema open agent skills.
- **Razón**: Útil para expandir capacidades del agente con skills de Vue, testing, docs, deployment.
- **Reglas clave**:
  - Comando de búsqueda: `npx skills find [query]`
  - Instalar globalmente: `npx skills add <owner/repo@skill> -g -y`
  - Catálogo completo en `https://skills.sh/`
  - Si no hay skill disponible, ofrecer hacer la tarea directamente

---

## ⚙️ ADAPTAR (3 skills)

### notebooklm
- **Propósito**: Consultar notebooks de Google NotebookLM para obtener respuestas basadas en documentos.
- **Condición**: Solo útil si el usuario tiene documentación técnica (docs de Quasar, Vue, APIs propias) en NotebookLM.
- **Reglas clave**:
  - Siempre usar `python scripts/run.py` como wrapper
  - Verificar autenticación antes de cualquier operación
  - Smart Add: consultar el notebook para descubrir su contenido antes de registrarlo

---

### 3d-graphics
- **Propósito**: Desarrollo de gráficos 3D web con Three.js (WebGL/WebGPU).
- **Condición**: Solo si el proyecto Vue/Quasar requiere visualizaciones 3D, dashboards 3D o product configurators.
- **Reglas clave**:
  - Pattern mínimo: Scene → Camera → Renderer → Objects → Lights → Animation Loop
  - Referencias organizadas en 5 niveles de dificultad progresiva
  - Soporte para WebGLRenderer y WebGPURenderer

---

### threejs-3d-graphics
- **Propósito**: Expertise senior en Three.js, WebGL, shaders y optimización gráfica.
- **Condición**: Solo si el proyecto Vue/Quasar incorpora gráficos 3D avanzados (shaders GLSL, WebGPU, post-processing).
- **Reglas clave**:
  - Consultar `references/patterns.md` para construcción
  - Consultar `references/sharp_edges.md` para diagnóstico de fallos conocidos
  - Consultar `references/validations.md` para validación de implementación

---

## ❌ DESCARTAR (10 skills)

| Skill | Razón |
|-------|-------|
| `speech` | TTS/narración de audio; no aplica a apps web estándar |
| `threejs-game` | Videojuegos 3D browser; fuera de scope |
| `develop-web-game` | Loop de testing específico para videojuegos |
| `game-3d-assets` | Pipeline de assets 3D para videojuegos |
| `game-assets` | Sprites pixel art para videojuegos |
| `game-design-theory` | Teoría de diseño de videojuegos |
| `game-engine` | Motores de juego web |
| `game-ui-design` | UI/UX específica de videojuegos (HUDs, gamepad) |
| `multiplayer-game` | Arquitecturas backend para videojuegos multijugador |
| `game-development` | Orchestrador general de desarrollo de videojuegos |

> **Nota**: Los 10 skills de gaming forman un ecosistema cohesivo. Si el proyecto Vue/Quasar necesita embeber un minijuego, podrían activarse coordinadamente.

---

*Última actualización: 2026-07-14 · Autor: Edgardo Martinez (eemc78)*
