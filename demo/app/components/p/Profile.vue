<script setup>
import { useAuthStore } from '@/store/auth'

const auth = useAuthStore()
</script>

<template>
  <div class="card">
    <h2>Welcome</h2>
    <p>Email: {{ auth.user.email }}</p>

    <button @click="auth.logout">Logout</button>
  </div>
</template>
