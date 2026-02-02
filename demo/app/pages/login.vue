<script setup>
const isLoggedIn = useState('isLoggedIn', () => false)

</script>

<template>
  <div class="page">
    <h1>Auth using Global State</h1>

    <LoginForm v-if="!isLoggedIn" />
    <UserProfile v-else />
  </div>
</template>