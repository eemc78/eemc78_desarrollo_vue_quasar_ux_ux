# Patrones de Componentes Vue 3 con script setup

Referencia rápida de patrones para Vue 3 Composition API con `<script setup>` + JavaScript.

---

## 1. Componente Base

```vue
<script setup>
import { ref, computed, onMounted } from 'vue'

// Props
const props = defineProps({
  title: { type: String, required: true },
  count: { type: Number, default: 0 }
})

// Emits
const emit = defineEmits(['update', 'close'])

// Estado local
const isOpen = ref(false)
const doubled = computed(() => props.count * 2)

// Métodos
function toggle() {
  isOpen.value = !isOpen.value
  emit('update', isOpen.value)
}

// Lifecycle
onMounted(() => {
  console.log('Componente montado')
})
</script>

<template>
  <div>
    <h2>{{ title }}</h2>
    <p>Count: {{ count }} | Doubled: {{ doubled }}</p>
    <button @click="toggle">Toggle</button>
    <div v-if="isOpen">Contenido</div>
  </div>
</template>
```

---

## 2. Composable Reutilizable

```js
// composables/useCounter.js
import { ref, computed } from 'vue'

export function useCounter(initialValue = 0) {
  const count = ref(initialValue)
  const doubled = computed(() => count.value * 2)
  
  function increment() { count.value++ }
  function decrement() { count.value-- }
  function reset() { count.value = initialValue }
  
  return { count, doubled, increment, decrement, reset }
}
```

Uso en componente:
```vue
<script setup>
import { useCounter } from '@/composables/useCounter'
const { count, increment } = useCounter(10)
</script>
```

---

## 3. v-model en Componente Hijo

```vue
<!-- ChildInput.vue -->
<script setup>
// Vue 3.4+ — defineModel
const model = defineModel({ type: String, default: '' })
</script>

<template>
  <input :value="model" @input="model = $event.target.value" />
</template>
```

Uso:
```vue
<ChildInput v-model="myText" />
```

---

## 4. Provide / Inject

```vue
<!-- Parent.vue -->
<script setup>
import { provide, ref } from 'vue'
const theme = ref('dark')
provide('theme', theme)  // Reactivo
</script>
```

```vue
<!-- Child.vue (cualquier nivel) -->
<script setup>
import { inject } from 'vue'
const theme = inject('theme', 'light')  // Con default
</script>
```

---

## 5. Async Component + Suspense

```vue
<!-- Parent.vue -->
<template>
  <Suspense>
    <AsyncChild />
    <template #fallback>Cargando...</template>
  </Suspense>
</template>
```

```vue
<!-- AsyncChild.vue -->
<script setup>
const data = await fetch('/api/data').then(r => r.json())
</script>
```

---

## 6. Pinia Store

```js
// stores/useUserStore.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  // State
  const user = ref(null)
  const isLoading = ref(false)
  
  // Getters
  const isLoggedIn = computed(() => !!user.value)
  const fullName = computed(() => 
    user.value ? `${user.value.firstName} ${user.value.lastName}` : ''
  )
  
  // Actions
  async function login(credentials) {
    isLoading.value = true
    try {
      user.value = await api.login(credentials)
    } finally {
      isLoading.value = false
    }
  }
  
  function logout() {
    user.value = null
  }
  
  return { user, isLoading, isLoggedIn, fullName, login, logout }
})
```

---

## 7. Vue Router con Composables

```vue
<script setup>
import { useRouter, useRoute } from 'vue-router'
import { computed } from 'vue'

const router = useRouter()
const route = useRoute()

const currentId = computed(() => route.params.id)

function goBack() {
  router.go(-1)
}

function goToDetail(id) {
  router.push({ name: 'detail', params: { id } })
}
</script>
```

---

## 8. Teleport (Modales)

```vue
<template>
  <Teleport to="body">
    <div v-if="isOpen" class="modal-overlay">
      <div class="modal">
        <slot />
      </div>
    </div>
  </Teleport>
</template>
```

---

## 9. Expose (API pública del componente)

```vue
<script setup>
import { ref } from 'vue'

const inputRef = ref(null)
const value = ref('')

function focus() {
  inputRef.value?.focus()
}

// Solo exponer lo necesario
defineExpose({ focus, value })
</script>
```

---

## 10. Watch vs WatchEffect

```js
import { watch, watchEffect, ref } from 'vue'

const userId = ref(1)
const userData = ref(null)

// watch: específico, control explícito
watch(userId, async (newId) => {
  userData.value = await fetchUser(newId)
}, { immediate: true })

// watchEffect: automático, rastrea dependencias
watchEffect(async () => {
  // Se ejecuta cuando userId.value cambia
  userData.value = await fetchUser(userId.value)
})
```

---

*Referencia: https://vuejs.org/guide/introduction.html*
