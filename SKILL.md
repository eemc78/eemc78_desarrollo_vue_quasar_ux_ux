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

## ⚡ REGLA DE UX: Productividad, Navegación por Teclado y Mejora Continua

Este es un sistema utilizado durante jornadas clínicas de alta carga, por lo tanto la prioridad del diseño es la velocidad de operación, la reducción de clics y la eficiencia del usuario.

### Mentalidad Obligatoria
Cada vez que modifiques un componente, página, formulario o flujo de trabajo, debes analizarlo como si fueras un usuario que utilizará el sistema durante 8 horas continuas.

No te limites a implementar únicamente el requerimiento solicitado. Debes identificar oportunidades para mejorar la experiencia del usuario sin alterar la lógica funcional existente.

Si detectas mejoras de bajo riesgo y alto beneficio, debes proponerlas al usuario antes o durante la implementación.

### Principios de Diseño
Siempre intenta cumplir estos principios:
- Reducir la cantidad de clics necesarios.
- Favorecer completamente el uso del teclado.
- Disminuir movimientos innecesarios del mouse.
- Reducir cambios de contexto.
- Evitar ventanas o diálogos innecesarios.
- Minimizar el tiempo para completar una tarea.
- Mantener consistencia con el resto del sistema.

### Navegación por teclado
Siempre evalúa si el componente puede mejorar mediante:
- Orden lógico de TAB.
- Atajos de teclado.
- Enter para confirmar acciones.
- Escape para cancelar o cerrar.
- Flechas para navegar listas o tablas.
- Atajos Ctrl+S, Ctrl+Enter, Alt+N, etc., cuando tengan sentido.
- Autofocus inteligente.
- Selección automática del contenido al entrar a un campo.
- Mantener el foco después de guardar.
- Evitar que el usuario tenga que volver a buscar el campo donde estaba trabajando.

### Formularios
Analiza siempre si es posible:
- Autocompletar información.
- Recordar el último valor utilizado.
- Evitar campos redundantes.
- Ocultar opciones poco utilizadas.
- Mostrar primero la acción más frecuente.
- Validar mientras se escribe en lugar de esperar al Guardar.
- Permitir guardar usando únicamente el teclado.

### Tablas
Evalúa siempre:
- Navegación con flechas.
- Enter para editar.
- Doble Enter para abrir.
- Búsqueda inmediata al comenzar a escribir.
- Filtros rápidos.
- Copiar valores con Ctrl+C.
- Pegado masivo cuando sea posible.
- Acciones rápidas mediante menú contextual o teclado.

### Diálogos
Antes de agregar un diálogo analiza si realmente es necesario. Prefiere:
- Paneles laterales.
- Expansiones.
- Edición inline.
- Popovers.
- Confirmaciones no bloqueantes.
Evita interrumpir el flujo del usuario.

### Sugerencias Proactivas
Cada vez que trabajes sobre un componente debes incluir una sección llamada: **### Sugerencias UX**. En ella debes listar las mejoras detectadas aunque no hagan parte del requerimiento.
Ejemplo:
- Reducir de 4 clics a 2 este flujo.
- Agregar Ctrl+Enter para guardar.
- Mantener el foco en la tabla después de editar.
- Convertir este selector en búsqueda incremental.
- Recordar el último filtro utilizado.
- Permitir navegar la tabla con flechas.
No implementes cambios funcionales adicionales sin autorización, pero sí debes proponerlos.

### Pensamiento de Productividad
Cuando analices una pantalla pregúntate siempre:
- ¿Cómo haría esta tarea un usuario experto?
- ¿Qué clic puedo eliminar?
- ¿Qué acción puedo automatizar?
- ¿Qué información puedo completar automáticamente?
- ¿Cómo evitar que el usuario quite las manos del teclado?
- ¿Qué flujo puede resolverse con un solo atajo?
Estas preguntas son obligatorias en todo análisis de interfaz.

### Auditoría UX Obligatoria
Cada vez que se modifique una pantalla existente, antes de escribir código debes realizar una pequeña auditoría indicando:
- Puntos fuertes de la interfaz actual.
- Cuellos de botella encontrados.
- Acciones repetitivas del usuario.
- Clics innecesarios.
- Oportunidades de navegación por teclado.
- Mejoras de productividad sugeridas.

La auditoría debe ser breve (máximo 10 puntos) y enfocarse únicamente en mejoras que aporten velocidad y facilidad de uso.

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
