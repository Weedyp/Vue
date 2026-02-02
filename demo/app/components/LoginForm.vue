<script setup>
import { ref } from 'vue'

const user = useState('user', () => null)
const isLoggedIn = useState('isLoggedIn')

const email = ref('')
const password = ref('')

const submit = () => {
  user.value = {
    email: email.value
  }
  isLoggedIn.value = true
}
</script>

<template>
  <div class="card">
    <h2>Login</h2>

    <input v-model="email" placeholder="Email" />
    <input v-model="password" type="password" placeholder="Password" />

    <button @click="submit">Login</button>
  </div>
</template>
