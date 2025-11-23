<script setup>
import { ref } from 'vue'
import ProfileSidebar from '../molecules/ProfileSidebar.vue'
import AccountInfoForm from './AccountInfoForm.vue'

// Hangi sekmenin açık olduğunu takip ediyoruz
const aktifSekme = ref('Hesap Bilgileri')
</script>

<template>
  <div class="profile-layout">
    
    <ProfileSidebar 
      :aktifSekme="aktifSekme" 
      @sekmeDegis="(yeniSekme) => aktifSekme = yeniSekme" 
    />

    <div class="content-side">
      
      <AccountInfoForm v-if="aktifSekme === 'Hesap Bilgileri'" />

      <div v-else class="placeholder-box">
        <h3>{{ aktifSekme }}</h3>
        <p>Bu sayfa yapım aşamasında.</p>
      </div>

    </div>

  </div>
</template>

<style scoped>
.profile-layout {
  max-width: 1100px;
  margin: 0 auto;
  padding: 50px 20px;
  display: flex;
  gap: 50px; /* Menü ile Form arasındaki boşluk */
  align-items: flex-start;
}

.content-side {
  flex-grow: 1;
}

.placeholder-box {
  padding: 40px;
  background-color: #f9f9f9;
  text-align: center;
  color: #777;
  border: 1px dashed #ccc;
}

/* Mobil Uyumluluk */
@media (max-width: 768px) {
  .profile-layout {
    flex-direction: column;
  }
  .profile-sidebar {
    width: 100%;
  }
}
</style>