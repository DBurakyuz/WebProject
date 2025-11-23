<script setup>
import { ref } from 'vue'
import BaseInput from '../atoms/BaseInput.vue'
import VoidButton from '../atoms/VoidButton.vue'

// Form verilerini tutuyoruz
const form = ref({
  ad: 'Dursun Burak',
  soyad: 'Akyüz',
  email: 'nfeb52@gmail.com',
  telefon: '05061309522'
})

function bilgileriKaydet() {
  alert('Bilgiler kaydedildi!')
}
</script>

<template>
  <div class="account-form-wrapper">
    <h2 class="section-title">Hesap Bilgileri</h2>

    <form @submit.prevent="bilgileriKaydet">
      
      <div class="row">
        <div class="col">
          <BaseInput v-model="form.ad" placeholder="Ad" />
        </div>
        <div class="col">
          <BaseInput v-model="form.soyad" placeholder="Soyad" />
        </div>
      </div>

      <BaseInput v-model="form.email" placeholder="E-posta" :disabled="true" />
      
      <BaseInput v-model="form.telefon" placeholder="Telefon" />

      <div class="btn-wrapper">
        <VoidButton>Kaydet</VoidButton>
      </div>

    </form>
  </div>
</template>

<style scoped>
.account-form-wrapper {
  flex-grow: 1; /* Kalan boşluğu doldur */
  max-width: 600px; /* Çok yayılmasın */
}

.section-title {
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 25px;
  border-bottom: 1px solid #eee;
  padding-bottom: 10px;
}

.row {
  display: flex;
  gap: 20px;
}

.col {
  flex: 1; /* Eşit genişlik */
}

/* Buton genişliğini kısıtlamak istersen */
/* .btn-wrapper { width: 200px; } */
</style>