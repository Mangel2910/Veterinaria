<template>
  <div>
    <h2>Módulo de Animales</h2>
    <form @submit.prevent="agregarAnimal">
      <input v-model="nuevo.nombre" placeholder="Nombre del animal" />
      <input v-model="nuevo.tipo" placeholder="Tipo de Animal" />
      <button>Agregar</button>
    </form>

    <ul>
      <li v-for="animal in animales" :key="animal.id">
        {{ animal.nombre }} ({{ animal.tipo }})
        <button @click="eliminarAnimal(animal.id)">🗑</button>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const animales = ref([])
const nuevo = ref({ nombre: '', tipo: '' })

const fetchAnimales = async () => {
  const res = await fetch('https://animales', {
    headers: {
      Authorization: `Bearer ${localStorage.getItem('token')}`,
    },
  })
  if (res.ok) animales.value = await res.json()
}

const agregarAnimal = async () => {
  const res = await fetch('https://animales', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${localStorage.getItem('token')}`,
    },
    body: JSON.stringify(nuevo.value),
  })
  if (res.ok) {
    nuevo.value = { nombre: '', tipo: '' }
    fetchAnimales()
  }
}

const eliminarAnimal = async (id) => {
  await fetch(`https://animales/${id}`, {
    method: 'DELETE',
    headers: {
      Authorization: `Bearer ${localStorage.getItem('token')}`,
    },
  })
  fetchAnimales()
}

onMounted(fetchAnimales)
</script>
