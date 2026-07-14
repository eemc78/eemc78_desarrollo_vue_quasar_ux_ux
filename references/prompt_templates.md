# Plantillas de Prompts para Vue 3 + Node + Quasar

Prompts listos para usar con Antigravity/OpenCode en proyectos Vue 3 + Quasar.

---

## Debug de Componente Vue

```
Eres un experto en Vue 3 con Composition API y Quasar Framework.

Contexto:
- Stack: Vue 3 (<script setup>), JavaScript, Quasar Framework
- [Describe el contexto del componente]

Problema:
[Describe el error exacto, incluye el stack trace si existe]

Código:
```vue
[Pega aquí el componente]
```

Por favor:
1. Identifica la causa raíz del problema
2. Explica por qué ocurre (breve)
3. Proporciona el código corregido
4. Indica si hay mejoras adicionales relacionadas
```

---

## Crear Componente Vue 3

```
Crea un componente Vue 3 con <script setup> y JavaScript (sin TypeScript) para Quasar Framework.

Requisito:
[Describe el componente: qué hace, qué datos recibe, qué eventos emite]

Props esperadas:
- prop1: tipo, descripción, requerida/opcional
- prop2: tipo, descripción, default

Emits esperados:
- evento1: descripción, payload
- evento2: descripción, payload

Restricciones:
- Usar <script setup>
- JavaScript puro (sin TypeScript)
- Componentes Quasar Q* cuando corresponda
- Comentarios en código en español
- Accesible (ARIA labels donde aplique)
```

---

## Code Review Vue/Quasar

```
Eres un code reviewer senior especializado en Vue 3 y Quasar Framework.

Revisa el siguiente código en búsqueda de:
1. Violaciones de buenas prácticas de Vue 3 Composition API
2. Problemas de rendimiento (renders innecesarios, watchers costosos)
3. Problemas de accesibilidad
4. Código duplicado que debería ser un composable
5. Manejo incorrecto de errores async
6. Props mutadas directamente (antipatrón)

Para cada problema encontrado:
- Indica la línea o sección
- Explica por qué es un problema
- Proporciona la solución corregida

Código:
```vue
[Pega el código aquí]
```
```

---

## Refactorizar a Composable

```
Tengo el siguiente componente Vue 3 con lógica que debería extraerse a un composable reutilizable.

Componente actual:
```vue
[Pega el componente]
```

Por favor:
1. Identifica qué lógica debe extraerse (estado + funciones relacionadas)
2. Crea el composable `use[Nombre].js` en `/composables/`
3. Muestra el componente refactorizado usando el composable
4. Asegúrate de que el composable sea genérico y reutilizable
5. Agrega JSDoc al composable con @param y @returns
```

---

## Crear Pinia Store

```
Crea un Pinia store con Setup Store (Composition API) para Vue 3 + JavaScript.

Dominio: [Describe el dominio, ej: gestión de usuarios, carrito de compras]

Estado necesario:
- [propiedad1]: tipo, descripción
- [propiedad2]: tipo, descripción

Getters necesarios:
- [getter1]: descripción de qué computa

Actions necesarias:
- [action1]: descripción, parámetros, qué llama (API endpoint si existe)
- [action2]: descripción

Restricciones:
- JavaScript puro (sin TypeScript)
- Manejo de errores con try/catch en acciones async
- Estado de loading por acción
- Persistencia: [sí/no, con localStorage/sessionStorage]
```

---

## Endpoint Node.js / Express

```
Crea un endpoint Express.js para Node.js.

Método y ruta: [GET/POST/PUT/DELETE] /api/[recurso]

Funcionalidad:
[Describe qué debe hacer el endpoint]

Validaciones de entrada:
- [campo1]: tipo, requerido/opcional, reglas
- [campo2]: tipo, requerido/opcional, reglas

Respuestas esperadas:
- 200/201: [descripción del payload]
- 400: [descripción del error de validación]
- 401: [si requiere autenticación]
- 500: [error interno]

Restricciones:
- async/await (sin callbacks)
- Validación con Zod o joi
- Middleware de autenticación: [sí/no]
- Manejo centralizado de errores (lanzar al middleware)
```

---

## Optimización de Rendimiento Vue

```
Analiza el siguiente componente Vue 3 y proporciona optimizaciones de rendimiento.

Contexto:
- El componente [descripción del uso: lista con muchos items / formulario complejo / dashboard]
- Problema observado: [lento al renderizar / re-renders excesivos / memory leak]

Código:
```vue
[Pega el componente]
```

Analiza y proporciona:
1. Diagnóstico del problema de rendimiento
2. Optimizaciones concretas (v-memo, shallowRef, markRaw, defineAsyncComponent, etc.)
3. Código optimizado
4. Explicación del impacto de cada optimización
```

---

## Integración API con Composable

```
Crea un composable Vue 3 para consumir una API REST con manejo completo de estados.

API: [URL o descripción del endpoint]
Método: [GET/POST]
Payload: [descripción o esquema JSON]

El composable debe manejar:
- Estado: data, loading, error
- Ejecución automática al montar (si aplica)
- Función para ejecutar manualmente
- Cancelación de request si el componente se desmonta (AbortController)
- Reintentos opcionales

Restricciones:
- JavaScript puro (sin TypeScript)
- fetch nativo o axios (indica cuál)
- Exportar: { data, loading, error, execute, refresh }
```

---

*Uso: copia el prompt, rellena los [placeholders] y envíalo al agente.*
