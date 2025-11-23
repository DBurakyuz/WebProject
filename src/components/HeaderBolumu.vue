<script setup>
import { ref } from 'vue'

// 1. Bileşenleri içeri alıyoruz
import VoidHeader from './organisms/VoidHeader.vue'
import VideoBanner from './organisms/VideoBanner.vue'
import SideMenu from './organisms/SideMenu.vue' // <--- EKSİK OLAN BUYDU

// 2. Yan Menü Kontrolü
const menüAcikMi = ref(false)

// Header'dan "Tıklandı" sinyali gelince menüyü aç
function menuyuAc(kategoriAdi) {
  console.log("Açılan Kategori:", kategoriAdi)
  menüAcikMi.value = true
}
</script>

<template>
  <div class="home-page-container">
    
    <SideMenu 
      :acikMi="menüAcikMi" 
      @kapat="menüAcikMi = false" 
    />

    <div class="sticky-header">
      <VoidHeader @yanMenuAc="menuyuAc" />
    </div>

    <VideoBanner />

    <div class="dummy-content">
      <h2>YENİ KOLEKSİYON</h2>
      <p>Aşağı kaydırdıkça diğer içerikler gelecek...</p>
      <p>Şimdi yukarıdaki <b>ERKEK</b> veya <b>KADIN</b> menüsüne tıkla, menü açılacak.</p>
    </div>

  </div>
</template>

<style scoped>
.home-page-container {
  width: 100%;
  min-height: 100vh;
  background-color: white;
}

/* Header Sabitleme */
.sticky-header {
  position: sticky;
  top: 0;
  z-index: 100;
  background-color: white;
}

.dummy-content {
  padding: 50px;
  text-align: center;
  color: #8e8b8b;
}
</style>