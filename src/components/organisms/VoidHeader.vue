<script setup>
import { ref } from 'vue'
import VoidLogo from '../atoms/VoidLogo.vue'
import IconBtn from '../atoms/IconBtn.vue'
import NavBar from '../molecules/NavBar.vue'
import SearchOverlay from './SearchOverlay.vue'

const emit = defineEmits(['yanMenuAc'])
const isSearchOpen = ref(false)

function menuAcilisiniIlet(kategoriAdi) {
  emit('yanMenuAc', kategoriAdi)
}
</script>

<template>
  <div>
    <header class="void-header">
      
      <div class="left-group">
        <VoidLogo />
      </div>

      <div class="center-group">
        <NavBar @linkTiklandi="menuAcilisiniIlet" />
      </div>

      <div class="right-group">
        
        <div class="search-box-styled" @click="isSearchOpen = true">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="11" cy="11" r="8"></circle>
            <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
          </svg>
          <span class="search-text">BURADA ARA</span>
        </div>
        
        <div class="icons-wrapper">
          <IconBtn iconName="user" label="OTURUM AÇ" />
          <div class="cart-wrapper">
            <IconBtn iconName="cart" />
          </div>
        </div>

      </div>
    </header>

    <SearchOverlay :isOpen="isSearchOpen" @close="isSearchOpen = false" />
  </div>
</template>

<style scoped>
.void-header {
  height: 36px; /* İnce header */
  padding: 0 40px;
  display: flex;
  align-items: center;
  background-color: #fff;
  border-bottom: 1px solid #e5e5e5;
  /* Global font ayarı (Inter) geçerli */
}

.left-group { flex-shrink: 0; margin-right: 35px; }

.center-group {
  display: flex;
  align-items: center;
  margin-right: 20px; 
}

.right-group {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: space-between; 
  height: 100%;
}

/* ARAMA KUTUSU */
.search-box-styled {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  height: 100%; /* Header boyunca uzasın */
  
  /* GÜNCELLEME: Hem sağa hem sola siyah çizgi */
  border-left: 1px solid #000;
  border-right: 1px solid #000; /* <-- SAĞ ŞERİT EKLENDİ */
  
  padding: 0 25px; /* İç boşluk */
}

.search-text {
  font-size: 13px;
  font-weight: 700; 
  letter-spacing: 0.3px;
  white-space: nowrap;
  color: #000;
}

.icons-wrapper {
  display: flex;
  align-items: center;
  gap: 25px;
}

@media (max-width: 1200px) { 
  .center-group { display: none; } 
  .right-group { justify-content: flex-end; }
  /* Mobilde çizgileri kaldırmak istersen: */
  /* .search-box-styled { border: none; } */
}
</style>