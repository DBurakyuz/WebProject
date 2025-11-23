<script setup>
import RegisterForm from './organisms/RegisterForm.vue'
</script>

<template>
  <div class="register-page-wrapper">
    <RegisterForm />
  </div>
</template>

<style scoped>
.register-page-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 90vh;
  background-color: white;
  padding: 40px 0;
}
</style>