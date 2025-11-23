<script setup>
import { ref } from 'vue'
import BaseInput from '../atoms/BaseInput.vue'
import VoidButton from '../atoms/VoidButton.vue'

const email = ref('')
const password = ref('')

function girisYap() {
  alert(`Giriş deneniyor...\nEmail: ${email.value}\nŞifre: ${password.value}`)
}
</script>

<template>
  <div class="login-card">
    
    <h1 class="form-title">Giriş Yap</h1>

    <form @submit.prevent="girisYap">
      
      <BaseInput 
        v-model="email" 
        placeholder="E-posta" 
        type="text" 
      />

      <BaseInput 
        v-model="password" 
        placeholder="Şifre *" 
        type="password" 
      />

      <VoidButton>
        Giriş Yap
      </VoidButton>

    </form>

    <div class="form-footer">
      <a href="#" class="link">Şifremi Unuttum</a>
      <a href="#" class="link">Kayıt Ol</a>
    </div>

  </div>
</template>

<style scoped>
.login-card {
  width: 100%;
  max-width: 450px; /* Çok geniş olmasın */
  padding: 40px;
  text-align: center;
  font-family: 'Arial', sans-serif;
}

.form-title {
  font-size: 28px;
  font-weight: 600;
  margin-bottom: 30px;
  color: #000;
}

.form-footer {
  display: flex;
  justify-content: space-between; /* Sola ve sağa yasla */
  margin-top: 20px;
}

.link {
  text-decoration: none;
  color: #000;
  font-size: 14px;
  font-weight: 500;
}

.link:hover {
  text-decoration: underline;
}
</style>