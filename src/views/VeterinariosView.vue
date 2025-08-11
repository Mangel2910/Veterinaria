<template>
  <div>
    <h2>Módulo de Veterinarios</h2>
    <form @submit.prevent="agregarVet">
      <input v-model="nuevo.nombre" placeholder="Nombre del veterinario" />
      <input v-model="nuevo.especialidad" placeholder="Especialidad" />
      <button>Agregar</button>
    </form>

    <ul>
      <li v-for="vet in veterinarios" :key="vet.id">
        {{ vet.nombre }} ({{ vet.especialidad }})
        <button @click="eliminarVet(vet.id)">🗑</button>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const veterinarios = ref([])
const nuevo = ref({ nombre: '', especialidad: '' })

const fetchVets = async () => {
  const res = await fetch('https://veterinarios', {
    headers: {
      Authorization: `Bearer ${localStorage.getItem('token')}`,
    },
  })
  if (res.ok) veterinarios.value = await res.json()
}

const agregarVet = async () => {
  const res = await fetch('https://veterinarios', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${localStorage.getItem('token')}`,
    },
    body: JSON.stringify(nuevo.value),
  })
  if (res.ok) {
    nuevo.value = { nombre: '', especialidad: '' }
    fetchVets()
  }
}

const eliminarVet = async (id) => {
  await fetch(`https://veterinarios/${id}`, {
    method: 'DELETE',
    headers: {
      Authorization: `Bearer ${localStorage.getItem('token')}`,
    },
  })
  fetchVets()
}

onMounted(fetchVets)
</script>
