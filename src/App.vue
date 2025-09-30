<template>
  <div class="container py-5">
    <div class="text-center mb-5">
      <h1 class="fw-bold text-dark">
        <i class="bi bi-ui-checks-grid me-2"></i>
        Formulario Profesional
      </h1>
      <p class="text-muted">Selecciona tu nivel de estudios y el día de la semana</p>
    </div>

    <!-- Radios -->
    <EstudiosRadio v-model:modelo="estudios" />

    <!-- Select -->
    <DiasSelect v-model:modelo="diaSeleccionado" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import EstudiosRadio from './components/EstudiosRadio.vue'
import DiasSelect from './components/DiasSelect.vue'

// Estados reactivos
const estudios = ref('Universitarios') // valor inicial
const diaSeleccionado = ref('')        // select inicia vacío
</script>