<template>
  <div class="card shadow-lg border-0 p-3 mb-4">
    <h5 class="mb-3 text-primary d-flex align-items-center">
        <i class="bi bi-mortarboard-fill me-2"></i> ¿Qué tipo de estudios tienes?
    </h5>

    <div class="list-group">
      <label
        v-for="opcion in opcionesEstudio"
        :key="opcion"
        class="list-group-item list-group-item-action d-flex align-items-center"
        :class="{ active: modeloLocal === opcion }"
      >
        <input
          class="form-check-input me-2"
          type="radio"
          :value="opcion"
          v-model="modeloLocal"
        />
        <i :class="iconos[opcion]" class="me-2"></i>
        {{ opcion }}
      </label>
    </div>

    <div class="alert alert-info mt-3 mb-0">
      <i class="bi bi-check-circle-fill me-2"></i>
      <strong>Seleccionado:</strong> {{ modeloLocal }}
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

// Props y emits
const props = defineProps({
  modelo: String
})
const emit = defineEmits(['update:modelo'])

// Sincronizamos prop con v-model
const modeloLocal = computed({
  get: () => props.modelo,
  set: (val) => emit('update:modelo', val)
})

// Opciones fijas
const opcionesEstudio = ['Primarios', 'Secundarios', 'Universitarios', 'Postgrado']

// Iconos personalizados para cada opción
const iconos = {
  Primarios: 'bi bi-pencil-square',
  Secundarios: 'bi bi-book-half',
  Universitarios: 'bi bi-mortarboard',
  Postgrado: 'bi bi-award-fill'
}
</script>
