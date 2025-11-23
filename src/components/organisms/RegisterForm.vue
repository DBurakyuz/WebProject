<script setup>
import { ref } from 'vue'
import BaseInput from '../atoms/BaseInput.vue'
import VoidButton from '../atoms/VoidButton.vue'

const form = ref({
  ad: '',
  soyad: '',
  email: '',
  sifre: '',
  telefon: '',
  kampanyaOnay: false,
  sozlesmeOnay: false
})

function kayitOl() {
  console.log("Kayıt verileri:", form.value)
}
</script>

<template>
  <div class="register-card">
    <h1 class="form-title">Kayıt Ol</h1>

    <form @submit.prevent="kayitOl">
      
      <div class="row">
        <div class="col">
          <BaseInput v-model="form.ad" placeholder="Ad *" />
        </div>
        <div class="col">
          <BaseInput v-model="form.soyad" placeholder="Soyad *" />
        </div>
      </div>

      <BaseInput v-model="form.email" placeholder="E-posta *" />
      <BaseInput v-model="form.sifre" placeholder="Şifre *" type="password" />
      <BaseInput v-model="form.telefon" placeholder="Telefon (5XX XXX XX XX)" />

      <div class="checkbox-group">
        <label class="checkbox-item">
          <input type="checkbox" v-model="form.kampanyaOnay">
          <span>Kampanyalardan haberdar olmak için <span class="red">Ticari Elektronik İleti Onayı</span> metnini okudum, onaylıyorum.</span>
        </label>

        <label class="checkbox-item">
          <input type="checkbox" v-model="form.sozlesmeOnay">
          <span><span class="red">Üyelik sözleşmesini</span> ve <span class="red">KVKK Aydınlatma Metnini</span> okudum, kabul ediyorum.</span>
        </label>
      </div>

      <VoidButton>Kayıt Ol</VoidButton>
      
      <div class="alt-buton">
        <button type="button" class="outline-btn">Giriş Yap</button>
      </div>

    </form>

    <hr class="divider">

    <div class="social-login">
      <button class="social-btn">f Facebook ile Giriş Yap</button>
      <button class="social-btn">G Google ile Giriş Yap</button>
    </div>

  </div>
</template>

<style scoped>
.register-card {
  width: 100%;
  max-width: 500px;
  padding: 20px;
  text-align: center;
  font-family: 'Arial', sans-serif;
}

.form-title { font-size: 28px; font-weight: 600; margin-bottom: 30px; }

/* Ad Soyad Yan Yana */
.row { display: flex; gap: 15px; }
.col { flex: 1; }

/* Checkbox Stilleri */
.checkbox-group { text-align: left; margin: 10px 0 20px 0; }
.checkbox-item { 
  display: flex; 
  gap: 10px; 
  margin-bottom: 15px; 
  font-size: 12px; 
  color: #333; 
  line-height: 1.4;
  cursor: pointer;
}
.checkbox-item input { margin-top: 3px; cursor: pointer; }
.red { color: #ff4d4d; font-weight: bold; }

/* Alt Butonlar */
.alt-buton { margin-top: 15px; }
.outline-btn {
  background: white; border: 1px solid #000; width: 100%; padding: 15px;
  font-weight: 600; cursor: pointer; transition: 0.3s;
}
.outline-btn:hover { background: #f5f5f5; }

.divider { border: 0; border-top: 1px solid #ddd; margin: 30px 0; }

/* Sosyal Medya Butonları */
.social-btn {
  width: 100%; background: white; border: 1px solid #000; padding: 15px;
  margin-bottom: 15px; font-weight: 600; cursor: pointer; font-size: 14px;
}
.social-btn:hover { background: #f9f9f9; }
</style>