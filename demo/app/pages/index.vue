<script setup>
import { useAuthStore } from '~/store/auth';

const auth = useAuthStore()
</script>

<template>
  <div class="page">
    <h1>Auth with Pinia</h1>

    <pLogin v-if="!auth.isLoggedIn" />
    <pProfile v-else />
  </div>
</template>
