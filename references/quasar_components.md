# Guía de Componentes Quasar Framework

Referencia rápida de componentes Quasar más usados en aplicaciones Vue 3.

---

## Layout Base

```vue
<!-- layouts/MainLayout.vue -->
<template>
  <q-layout view="lHh Lpr lFf">
    <!-- Header -->
    <q-header elevated class="bg-primary text-white">
      <q-toolbar>
        <q-btn flat dense round icon="menu" @click="drawer = !drawer" />
        <q-toolbar-title>Mi App</q-toolbar-title>
        <q-btn flat round dense icon="notifications" />
      </q-toolbar>
    </q-header>

    <!-- Sidebar -->
    <q-drawer v-model="drawer" show-if-above bordered>
      <q-list>
        <q-item clickable v-ripple :to="{ name: 'home' }">
          <q-item-section avatar><q-icon name="home" /></q-item-section>
          <q-item-section>Inicio</q-item-section>
        </q-item>
      </q-list>
    </q-drawer>

    <!-- Contenido -->
    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'
const drawer = ref(false)
</script>
```

---

## Formularios con Validación

```vue
<template>
  <q-form @submit="onSubmit" @reset="onReset">
    <q-input
      v-model="email"
      label="Email"
      type="email"
      :rules="[
        val => !!val || 'Email requerido',
        val => /.+@.+\..+/.test(val) || 'Email inválido'
      ]"
    />
    
    <q-input
      v-model="password"
      label="Contraseña"
      :type="showPass ? 'text' : 'password'"
      :rules="[val => val.length >= 8 || 'Mínimo 8 caracteres']"
    >
      <template #append>
        <q-icon
          :name="showPass ? 'visibility_off' : 'visibility'"
          class="cursor-pointer"
          @click="showPass = !showPass"
        />
      </template>
    </q-input>

    <q-select
      v-model="role"
      :options="roles"
      label="Rol"
      :rules="[val => !!val || 'Selecciona un rol']"
    />

    <div class="row justify-end q-gutter-sm">
      <q-btn label="Cancelar" type="reset" flat />
      <q-btn label="Guardar" type="submit" color="primary" />
    </div>
  </q-form>
</template>

<script setup>
import { ref } from 'vue'
const email = ref('')
const password = ref('')
const role = ref(null)
const showPass = ref(false)
const roles = ['Admin', 'Editor', 'Viewer']

function onSubmit() { /* ... */ }
function onReset() {
  email.value = ''
  password.value = ''
  role.value = null
}
</script>
```

---

## Tabla de Datos

```vue
<template>
  <q-table
    title="Usuarios"
    :rows="rows"
    :columns="columns"
    row-key="id"
    :loading="loading"
    :filter="filter"
    :pagination="{ rowsPerPage: 10 }"
  >
    <!-- Búsqueda -->
    <template #top-right>
      <q-input v-model="filter" placeholder="Buscar..." dense outlined>
        <template #append>
          <q-icon name="search" />
        </template>
      </q-input>
    </template>

    <!-- Columna custom: acciones -->
    <template #body-cell-actions="props">
      <q-td :props="props">
        <q-btn flat round icon="edit" @click="edit(props.row)" />
        <q-btn flat round icon="delete" color="negative" @click="remove(props.row)" />
      </q-td>
    </template>
  </q-table>
</template>

<script setup>
import { ref } from 'vue'

const filter = ref('')
const loading = ref(false)

const columns = [
  { name: 'name', label: 'Nombre', field: 'name', sortable: true, align: 'left' },
  { name: 'email', label: 'Email', field: 'email', align: 'left' },
  { name: 'actions', label: 'Acciones', field: 'actions', align: 'center' }
]

const rows = ref([
  { id: 1, name: 'Juan', email: 'juan@example.com' }
])
</script>
```

---

## Notificaciones y Diálogos

```js
import { useQuasar } from 'quasar'

const $q = useQuasar()

// Notificación simple
$q.notify({
  message: 'Guardado correctamente',
  color: 'positive',
  icon: 'check_circle',
  position: 'top-right',
  timeout: 2500
})

// Notificación de error
$q.notify({
  message: 'Error al guardar',
  color: 'negative',
  icon: 'error'
})

// Diálogo de confirmación
$q.dialog({
  title: 'Confirmar',
  message: '¿Estás seguro de eliminar este registro?',
  cancel: true,
  persistent: true
}).onOk(() => {
  // Ejecutar eliminación
}).onCancel(() => {
  // Cancelado
})

// Loading global
$q.loading.show({ message: 'Procesando...' })
$q.loading.hide()
```

---

## Responsive con Quasar

```vue
<template>
  <div class="row q-col-gutter-md">
    <!-- Ocupa todo en móvil, mitad en tablet, 1/3 en desktop -->
    <div class="col-12 col-sm-6 col-md-4">
      <q-card>...</q-card>
    </div>
  </div>
</template>

<script setup>
import { useQuasar } from 'quasar'
const $q = useQuasar()

// Breakpoints reactivos
// $q.screen.lt.sm → menor a small
// $q.screen.gt.md → mayor a medium
// $q.screen.name   → 'xs'|'sm'|'md'|'lg'|'xl'
</script>
```

---

## Dark Mode

```js
import { useQuasar } from 'quasar'
const $q = useQuasar()

// Activar
$q.dark.set(true)

// Desactivar
$q.dark.set(false)

// Toggle
$q.dark.toggle()

// Estado actual
const isDark = $q.dark.isActive
```

---

## Scroll Virtual (Listas largas)

```vue
<template>
  <q-virtual-scroll
    :items="largeList"
    :item-size="50"
    v-slot="{ item, index }"
  >
    <q-item :key="index" dense>
      <q-item-section>{{ item.label }}</q-item-section>
    </q-item>
  </q-virtual-scroll>
</template>
```

---

*Referencia: https://quasar.dev/components*
