<script setup>
import { ref, onMounted } from 'vue'

const citas = ref([])
const loading = ref(true)
const error = ref(null)

const fetchCitas = async () => {
  try {
    const response = await fetch('http://127.0.0.1:8000/api/citas')
    if (!response.ok) throw new Error('Error al cargar las citas')
    citas.value = await response.json()
  } catch (err) {
    error.value = err.message
    console.error(err)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchCitas()
})

const formatDate = (dateString) => {
  const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric', hour: '2-digit', minute: '2-digit' }
  return new Date(dateString).toLocaleDateString('es-ES', options)
}
</script>

<template>
  <div class="min-h-screen bg-slate-50 py-12 px-4 sm:px-6 lg:px-8 font-sans">
    <div class="max-w-7xl mx-auto">
      <!-- Header Section -->
      <div class="mb-12 text-center">
        <h1 class="text-4xl font-extrabold text-slate-900 tracking-tight sm:text-5xl mb-4">
          Gestión de <span class="text-blue-600">Citas Médicas</span>
        </h1>
        <p class="text-lg text-slate-600 max-w-2xl mx-auto">
          Panel de control profesional para el seguimiento de consultas programadas y pacientes.
        </p>
      </div>

      <!-- Loading State -->
      <div v-if="loading" class="flex justify-center items-center py-20">
        <div class="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
      </div>

      <!-- Error State -->
      <div v-else-if="error" class="bg-red-50 border-l-4 border-red-400 p-4 mb-8">
        <div class="flex">
          <div class="flex-shrink-0">
            <svg class="h-5 w-5 text-red-400" viewBox="0 0 20 20" fill="currentColor">
              <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clip-rule="evenodd" />
            </svg>
          </div>
          <div class="ml-3">
            <p class="text-sm text-red-700">
              Ocurrió un error: {{ error }}
            </p>
          </div>
        </div>
      </div>

      <!-- Citas Grid -->
      <div v-else class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div v-for="cita in citas" :key="cita.id" 
             class="bg-white rounded-2xl shadow-sm hover:shadow-xl transition-all duration-300 border border-slate-100 overflow-hidden group">
          
          <!-- Card Header (Date) -->
          <div class="bg-blue-600 p-4 flex items-center justify-between group-hover:bg-blue-700 transition-colors">
            <div class="flex items-center text-white">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-2 opacity-80" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
              </svg>
              <span class="text-sm font-medium uppercase tracking-wider">Próxima Cita</span>
            </div>
            <span class="bg-blue-500 text-white text-xs px-2 py-1 rounded-full border border-blue-400">ID: #{{ cita.id }}</span>
          </div>

          <div class="p-6">
            <div class="mb-6">
              <h3 class="text-slate-500 text-xs font-bold uppercase mb-1">Fecha y Hora</h3>
              <p class="text-slate-900 font-semibold capitalize">{{ formatDate(cita.fecha) }}</p>
            </div>

            <div class="space-y-6">
              <!-- Doctor Info -->
              <div class="flex items-start">
                <div class="flex-shrink-0 bg-blue-50 p-2 rounded-lg">
                  <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-blue-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
                  </svg>
                </div>
                <div class="ml-4">
                  <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wide">Doctor Asignado</h4>
                  <p class="text-slate-800 font-bold text-lg leading-tight">{{ cita.doctor.nombre }}</p>
                  <div class="flex items-center text-slate-500 mt-1 text-sm">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 mr-1" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                    </svg>
                    {{ cita.doctor.telefono }}
                  </div>
                </div>
              </div>

              <div class="border-t border-slate-100 pt-6">
                <!-- Patient Info -->
                <div class="flex items-start">
                  <div class="flex-shrink-0 bg-teal-50 p-2 rounded-lg">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
                    </svg>
                  </div>
                  <div class="ml-4">
                    <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wide">Paciente</h4>
                    <p class="text-slate-800 font-semibold">{{ cita.paciente.nombre }}</p>
                    <div class="flex items-center text-slate-500 mt-1 text-sm">
                      <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 mr-1" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                      </svg>
                      {{ cita.paciente.telefono }}
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Footer Action -->
          <div class="px-6 py-4 bg-slate-50 border-t border-slate-100 flex justify-end">
            <button class="text-blue-600 hover:text-blue-800 font-bold text-sm flex items-center transition-colors">
              Ver Detalles
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 ml-1" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
              </svg>
            </button>
          </div>
        </div>
      </div>

      <!-- Empty State -->
      <div v-if="!loading && citas.length === 0 && !error" class="text-center py-20 bg-white rounded-3xl shadow-sm border border-slate-100">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16 mx-auto text-slate-300 mb-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
        </svg>
        <h3 class="text-xl font-bold text-slate-800 mb-2">No hay citas programadas</h3>
        <p class="text-slate-500">Todo está al día por ahora. Las nuevas citas aparecerán aquí.</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* No styles needed thanks to Tailwind */
</style>
