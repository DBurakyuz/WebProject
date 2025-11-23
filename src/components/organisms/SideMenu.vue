<script setup>
import { ref } from 'vue'
import IconBtn from '../atoms/IconBtn.vue'

// Props: Menü açık mı kapalı mı bilgisini dışarıdan alır
const props = defineProps(['acikMi'])
const emit = defineEmits(['kapat'])

// Hangi kategorinin açık olduğunu tutan değişken (Örn: 'TİŞÖRT')
const acikKategori = ref('TİŞÖRT') // Başlangıçta Tişört açık olsun

// Menü Verileri (Resimdeki gibi)
const kategoriler = [
  {
    baslik: 'TİŞÖRT',
    altLinkler: ['Basic Tişört', 'Baskılı Tişört', 'Çizgili Tişört', 'Nakışlı Tişört', 'Polo Yaka Tişört', 'Uzun Kollu Tişört', 'Yıkamalı Tişört']
  },
  { baslik: 'ATLET', altLinkler: ['Basic Atlet', 'Spor Atlet'] },
  { baslik: 'CEKET', altLinkler: ['Kot Ceket', 'Deri Ceket'] },
  { baslik: 'FORMA', altLinkler: [] },
  { 
    baslik: 'GÖMLEK', 
    altLinkler: ['Baskılı Gömlek', 'Kısa Kollu Gömlek', 'Nakışlı Gömlek'] 
  }
]

// Akordeon açma/kapama fonksiyonu
function kategoriAcKapa(baslik) {
  if (acikKategori.value === baslik) {
    acikKategori.value = null // Zaten açıksa kapat
  } else {
    acikKategori.value = baslik // Değilse aç
  }
}
</script>

<template>
  <div v-if="acikMi" class="overlay" @click="emit('kapat')"></div>

  <div :class="['side-menu', { 'menu-acik': acikMi }]">
    
    <div class="search-area">
      <IconBtn iconName="search" />
      <input type="text" placeholder="BURADA ARA" class="search-input" />
    </div>

    <div class="big-links">
      <a href="#">YENİ</a>
      <a href="#">SON ŞANS!</a>
    </div>

    <div class="category-list">
      
      <div v-for="kat in kategoriler" :key="kat.baslik" class="category-item">
        <div class="cat-header" @click="kategoriAcKapa(kat.baslik)">
          <span>{{ kat.baslik }}</span>
          <span class="arrow" :class="{ 'rotated': acikKategori === kat.baslik }">▼</span>
        </div>

        <transition name="slide-down">
          <ul v-if="acikKategori === kat.baslik" class="sub-menu">
            <li v-for="link in kat.altLinkler" :key="link">{{ link }}</li>
          </ul>
        </transition>
      </div>

    </div>
  </div>
</template>

<style scoped>
/* Overlay: Menü arkasındaki karartı */
.overlay {
  position: fixed;
  top: 0; left: 0;
  width: 100vw; height: 100vh;
  background: rgba(0,0,0,0.5);
  z-index: 998;
}

/* Yan Menü Ana Kutusu */
.side-menu {
  position: fixed;
  top: 0;
  right: -400px; /* Başlangıçta ekranın dışında (sağda) gizli */
  width: 350px; /* Menü genişliği */
  height: 100vh;
  background: white;
  z-index: 999;
  transition: right 0.3s ease-in-out; /* Kayma animasyonu */
  display: flex;
  flex-direction: column;
  border-left: 1px solid #ddd;
}

/* Menü Açıkken */
.menu-acik {
  right: 0; /* Ekrana girer */
}

/* 1. Arama Alanı */
.search-area {
  padding: 20px;
  border-bottom: 1px solid #eee;
  display: flex;
  align-items: center;
  gap: 10px;
}
.search-input {
  border: none;
  outline: none;
  font-weight: 700;
  font-size: 14px;
  width: 100%;
  text-transform: uppercase;
}

/* 2. Büyük Linkler */
.big-links {
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}
.big-links a {
  text-decoration: none;
  color: #000;
  font-size: 22px;
  font-weight: 400; /* Resimdeki ince font */
  font-family: 'Arial', sans-serif;
}

/* 3. Kategori Listesi */
.category-list {
  flex-grow: 1;
  overflow-y: auto; /* Sadece burası scroll olsun */
  padding: 0 20px 40px 20px;
}

.category-item {
  border-bottom: 1px solid #f5f5f5;
}

.cat-header {
  padding: 15px 0;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  font-size: 14px;
  font-weight: 400;
}

.arrow {
  font-size: 10px;
  transition: transform 0.3s;
}
.arrow.rotated {
  transform: rotate(180deg);
}

/* Alt Menü */
.sub-menu {
  list-style: none;
  padding: 0 0 15px 0;
  margin: 0;
}
.sub-menu li {
  padding: 8px 0;
  font-size: 13px;
  color: #333;
  cursor: pointer;
}
.sub-menu li:hover {
  text-decoration: underline;
}

/* Açılma Animasyonu (Slide Down) */
.slide-down-enter-active,
.slide-down-leave-active {
  transition: all 0.3s ease;
  max-height: 300px;
  overflow: hidden;
  opacity: 1;
}
.slide-down-enter-from,
.slide-down-leave-to {
  max-height: 0;
  opacity: 0;
}
</style>