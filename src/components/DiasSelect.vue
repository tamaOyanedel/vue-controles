<template>
  <div class="card shadow-lg border-0 p-3">
    <h5 class="mb-3 text-success d-flex align-items-center">
        <i class="bi bi-calendar-event-fill me-2"></i> Selecciona un día de la semana
    </h5>

    <div class="input-group">
      <span class="input-group-text">
        <i class="bi bi-calendar-week"></i>
      </span>
      <select class="form-select" v-model="modeloLocal">
        <option disabled value="">Seleccione un día...</option>
        <option v-for="dia in diasSemana" :key="dia" :value="dia">
          {{ dia }}
        </option>
      </select>
    </div>

    <div v-if="modeloLocal" class="alert alert-success mt-3 mb-0">
      <i class="bi bi-check2-circle me-2"></i>
      <strong>Día seleccionado:</strong> {{ modeloLocal }}
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  modelo: String
})
const emit = defineEmits(['update:modelo'])

const modeloLocal = computed({
  get: () => props.modelo,
  set: (val) => emit('update:modelo', val)
})

const diasSemana = ['Lunes', 'Martes', 'Miércoles', 'Jueves', 'Viernes', 'Sábado', 'Domingo']
</script>
