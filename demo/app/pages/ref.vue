<script setup>
import { ref } from 'vue'

const email = ref('')
const password = ref('')
const isLoggedIn = ref(false)
const user = ref(null)

const login = () => {
  if (email.value && password.value) {
    user.value = {email: email.value}
    isLoggedIn.value = true
  }
}
</script>

<template>
  <div class="container">
    <h1>Login Page (ref based)</h1>

    <div v-if="!isLoggedIn" class="card">
      <input type="email" placeholder="Email" v-model="email" />

      <input type="password" placeholder="Password" v-model="password" />

      <button @click="login">Login</button>
    </div>

    <div v-else class="card success">
      <h2>Welcome 🎉</h2>
      <p>Email: {{ user.email }}</p>
    </div>
  </div>
</template>