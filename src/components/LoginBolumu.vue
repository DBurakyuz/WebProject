<script setup>
import LoginForm from './organisms/LoginForm.vue'
</script>

<template>
  <div class="login-page-container">
    <LoginForm />
  </div>
</template>

<style scoped>
.login-page-container {
  width: 100%;
  min-height: 80vh; /* Sayfa yüksekliği */
  display: flex;
  justify-content: center; /* Yatayda ortala */
  align-items: center;     /* Dikeyde ortala */
  background-color: white;
}
</style>