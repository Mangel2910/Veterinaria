<template>
  <div>
    <h1>Bienvenido al Dashboard</h1>
    <button @click="logout">Cerrar sesión</button>

    <nav>
      <router-link to="/dashboard">Inicio</router-link> |
      <router-link to="/Animales">Animales</router-link> |
      <router-link to="/Veterinarios">Veterinarios</router-link>
    </nav>

    <h2>Tus Citas</h2>
    <ul v-if="appointments.length">
      <li v-for="cita in appointments" :key="cita.id">
        📅 {{ cita.fecha }} - {{ cita.descripcion }}
      </li>
    </ul>
    <p v-else>No tienes citas.</p>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const appointments = ref([])

const logout = () => {
  localStorage.removeItem('token')
  router.push('/login')
}

const fetchAppointments = async () => {
  const token = localStorage.getItem('token')
  const res = await fetch('https://citas', {
    headers: {
      Authorization: `Bearer ${token}`,
    },
  })

  if (res.ok) {
    const data = await res.json()
    appointments.value = data
  }
}

onMounted(fetchAppointments)
</script>
