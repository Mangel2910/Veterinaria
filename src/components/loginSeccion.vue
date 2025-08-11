<template>
  <div>
    <h2>Login</h2>
    <form @submit.prevent="login">
      <input v-model="Usuario" type="text" placeholder="Usuario" /><br />
      <input v-model="email" type="email" placeholder="Email" /><br />
      <input v-model="password" type="password" placeholder="Password" /><br />
      <button type="submit">Iniciar sesión</button><br />
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const Usuario = ref('')
const email = ref('')
const password = ref('')
const error = ref('')
const router = useRouter()

const login = async () => {
  try {
    const res = await fetch('https://login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        Usuario: email.value,
        email: email.value,
        password: password.value,
      }),
    })

    if (!res.ok) throw new Error('Credenciales inválidas')

    const data = await res.json()
    localStorage.setItem('token', data.token)
    router.push('/dashboard')
  } catch (err) {
    error.value = err.message
  }
}
</script>
