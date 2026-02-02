<script setup>
import { ref } from 'vue'
import { useAuthStore } from '@/store/auth'

const auth = useAuthStore()

const email = ref('')
const password = ref('')

const submit = () => {
  auth.login(email.value)
}
</script>

<template>
  <div class="card">
    <h2>Login</h2>

    <input v-model="email" placeholder="Email" />
    <input v-model="password" placeholder="Password" type="password" />

    <button @click="submit">Login</button>
  </div>
</template>
