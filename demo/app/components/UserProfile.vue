<script setup>
const user = useState('user')
</script>

<template>
  <div class="card">
    <h2>Welcome</h2>
    <p>Email: {{ user.email }}</p>
  </div>
</template>
