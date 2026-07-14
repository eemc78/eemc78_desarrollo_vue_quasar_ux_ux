---
name: eemc78_desarrollo_vue_quasar_ux_ux
description: |-
  Guía maestra de desarrollo web con Vue 3 (Composition API, <script setup>), JavaScript, Node.js y Quasar Framework.
  Incluye clasificación curada de skills de agente (ADOPTAR/ADAPTAR/DESCARTAR), reglas de flujo de trabajo, patrones
  de componentes, configuración de OpenCode y principios UX/UI para aplicaciones web profesionales.
  
  Úsalo cuando:
  - Iniciar o revisar un proyecto Vue 3 + Quasar
  - Seleccionar qué skills activar en el agente según el contexto del proyecto
  - Aplicar mejores prácticas de componentes Vue 3 con script setup
  - Configurar agentes especializados para el stack
  - Tomar decisiones de UX/UI en componentes Quasar
  
  Autor: Edgardo Martinez (eemc78)
  Stack: Vue 3 · <script setup> · JavaScript · Node.js · Quasar Framework
  Repo: https://github.com/eemc78/eemc78_desarrollo_vue_quasar_ux_ux
---

# eemc78 · Desarrollo Vue 3 + Quasar + UX/UI

Guía maestra para desarrollo de aplicaciones web profesionales con Vue 3, JavaScript, Node.js y Quasar Framework.
Curada por Edgardo Martinez (eemc78).

---

## 🎯 Stack de Referencia

| Capa | Tecnología |
|------|-----------|
| Framework UI | Vue 3 — Composition API, `<script setup>` |
| Estilos / Componentes | Quasar Framework |
| Lenguaje | JavaScript (sin TypeScript) |
| Runtime backend | Node.js |
| Agente IA | Antigravity / OpenCode |

---

## 📋 Reglas Fundamentales del Stack

### Vue 3 — Composition API

1. **Siempre usar `<script setup>`** — no Options API
2. `ref()` para primitivos, `reactive()` para objetos planos de estado
3. `computed()` para valores derivados — nunca en template directamente
4. Extraer lógica reutilizable en **composables** (`use*.js`)
5. Props declaradas con `defineProps()`, emits con `defineEmits()`
6. Evitar mutación directa de props — emitir eventos hacia arriba
7. `v-model` compuesto con `defineModel()` en Vue 3.4+
8. Usar `<Suspense>` + `async setup()` para componentes con datos asíncronos

### Quasar Framework

1. Instalar vía Quasar CLI: `npm create quasar@latest`
2. Usar componentes `Q*` nativos antes de crear uno custom
3. Configurar tema global en `quasar.config.js` → `framework.config.brand`
4. **Layouts**: usar `QLayout` + `QPageContainer` + `QPage` correctamente
5. Responsive con breakpoints de Quasar: `$q.screen.lt.md`, clases `col-*`
6. Notificaciones con `$q.notify()`, diálogos con `$q.dialog()`
7. Dark mode: `$q.dark.isActive` / `$q.dark.set(true)`
8. Iconos: Quasar usa Material Icons por defecto — configurar pack en `quasar.config.js`

### Node.js / Backend

1. Separar concerns: rutas → controladores → servicios → repositorios
2. Variables de entorno siempre en `.env` con validación al inicio
3. Manejo de errores centralizado con middleware Express
4. Usar `async/await` — nunca callbacks anidados
5. Validar inputs con Zod o Joi antes de procesar

---

## 🛠️ Skills del Agente — Clasificación para este Stack

Consulta el archivo de referencia completo en `references/skills_classification.md`.

### ✅ ADOPTAR (10 skills) — Activar siempre
```
mcp-installer          · Integrar herramientas externas al agente
documentation-writer   · Docs Diátaxis para el proyecto
prompt-optimizer       · Specs EARS precisas para código de calidad
prompt-library         · Prompts de debug, review, tests, API docs
opencode-agent-creator · Agentes especializados por tarea
opencode-config        · Configuración de OpenCode por proyecto
opencode-expert        · Referencia operacional del CLI
opencode-primitives    · Guía técnica de skills/plugins/MCPs
agent-architect        · Diseño conversacional de agentes
find-skills            · Descubrir e instalar nuevas capacidades
```

### ⚙️ ADAPTAR (3 skills) — Activar según proyecto
```
notebooklm         · Solo si docs técnicas están en NotebookLM
3d-graphics        · Solo si el proyecto necesita visualizaciones 3D
threejs-3d-graphics · Solo si el proyecto usa shaders/WebGPU
```

### ❌ DESCARTAR (10 skills) — No usar para este stack
```
speech · threejs-game · develop-web-game · game-3d-assets
game-assets · game-design-theory · game-engine · game-ui-design
multiplayer-game · game-development
```

---

## 🎨 Principios UX/UI para Quasar

1. **Mobile-first**: Diseñar para móvil primero, escalar a desktop
2. **Consistencia**: Usar tokens de color de Quasar (`primary`, `secondary`, `accent`)
3. **Feedback inmediato**: Loaders en operaciones async, mensajes de éxito/error con `$q.notify`
4. **Accesibilidad**: Usar atributos ARIA, labels en formularios, contraste mínimo 4.5:1
5. **Formularios**: Validación en tiempo real con `q-form` + reglas de `q-input`
6. **Navegación**: `QDrawer` para sidebar, `QTabs` para sub-secciones, `QBreadcrumbs` para contexto
7. **Datos**: `QTable` para listas paginadas, `QVirtualScroll` para listas largas
8. **Imágenes**: Usar `QImg` con lazy loading y ratio configurado

---

## 🔧 Configuración Recomendada de OpenCode

```jsonc
// opencode.json — Proyecto Vue 3 + Quasar
{
  "$schema": "https://opencode.ai/config.json",
  "model": "claude-sonnet-4-5",
  "permission": {
    "bash": "ask",
    "write_file": "ask",
    "read_file": "allow"
  },
  "skill": {
    "eemc78_desarrollo_vue_quasar_ux_ux": "allow",
    "mcp-installer": "allow",
    "documentation-writer": "allow",
    "prompt-optimizer": "allow",
    "opencode-agent-creator": "allow",
    "opencode-config": "allow",
    "opencode-expert": "allow",
    "opencode-primitives": "allow",
    "agent-architect": "allow",
    "find-skills": "allow",
    "prompt-library": "allow"
  }
}
```

---

## 📁 Estructura de Archivos Recomendada

```
proyecto-vue-quasar/
├── src/
│   ├── assets/           # Recursos estáticos
│   ├── boot/             # Plugins Quasar (axios, i18n, etc.)
│   ├── components/       # Componentes reutilizables
│   │   └── [Feature]/    # Agrupados por feature
│   ├── composables/      # Lógica reutilizable (use*.js)
│   ├── layouts/          # Layouts de Quasar
│   ├── pages/            # Vistas/páginas (1 por ruta)
│   ├── router/           # Vue Router config
│   ├── stores/           # Pinia stores
│   └── services/         # Llamadas a API / lógica de negocio
├── .opencode/            # Config de agente por proyecto
│   └── opencode.json
└── quasar.config.js      # Config Quasar
```

---

## 🚀 Workflows Comunes

### Crear Componente Vue 3
1. Definir props y emits primero (interfaz pública)
2. Extraer lógica a composable si supera ~50 líneas
3. Usar `<script setup>` sin `export default`
4. Testear con Vitest + Vue Test Utils

### Crear Página Quasar
1. Registrar ruta en `src/router/routes.js`
2. Usar layout existente o crear uno nuevo en `src/layouts/`
3. Componente de página en `src/pages/`
4. Store Pinia si maneja estado compartido

### Debug con el Agente
1. Usar skill `prompt-library` → plantilla "Expert Developer Debug"
2. Proveer: código, error exacto, contexto de Vue/Quasar
3. Pedir: causa raíz + solución + explicación

---

## 📚 Referencias

- [Clasificación completa de Skills](references/skills_classification.md)
- [Patrones de Componentes Vue 3](references/vue3_patterns.md)
- [Guía de Componentes Quasar](references/quasar_components.md)
- [Plantillas de Prompts para Vue/Node](references/prompt_templates.md)

---

> **Autor**: Edgardo Martinez · eemc78@hotmail.com  
> **Repositorio**: https://github.com/eemc78/eemc78_desarrollo_vue_quasar_ux_ux  
> **Versión**: 1.0.0  
> **Licencia**: MIT
