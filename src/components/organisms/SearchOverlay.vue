<script setup>
import { ref, onMounted, nextTick } from 'vue'
import VoidLogo from '../atoms/VoidLogo.vue' // Logomuzu yeniden kullanıyoruz

defineProps(['isOpen'])
const emit = defineEmits(['close'])

const searchInput = ref(null)

// Katman açıldığında inputa otomatik odaklanalım
const focusInput = () => {
  nextTick(() => {
    if (searchInput.value) searchInput.value.focus()
  })
}

// Örnek veriler
const suggestions = ['VOID Siyah Oversize Eşofman Altı', 'VOID Gri Oversize Eşofman Altı']
const popular = ['YENİ', 'İNDİRİM']
</script>

<template>
  <transition name="slide-down" @after-enter="focusInput">
    
    <div v-if="isOpen" class="search-overlay">
      
      <div class="overlay-header">
        <div class="logo-wrapper">
          <VoidLogo />
        </div>
        <button class="close-btn" @click="emit('close')">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M18 6L6 18M6 6l12 12"/></svg>
        </button>
      </div>

      <div class="search-container">
        <div class="input-wrapper">
          <input 
            ref="searchInput"
            type="text" 
            placeholder="Aramak istediğiniz ürünü yazınız" 
            class="search-input"
          />
          <button class="search-icon-btn">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="11" cy="11" r="8"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line></svg>
          </button>
        </div>

        <div class="suggestions">
          <p><strong>Öneriler:</strong> 
            <span v-for="item in suggestions" :key="item" class="suggest-item">{{ item }}</span>
          </p>
          <p><strong>Çok Arananlar:</strong> 
            <span v-for="tag in popular" :key="tag" class="suggest-item">{{ tag }}</span>
          </p>
        </div>
      </div>

    </div>

  </transition>
</template>

<style scoped>
/* Ana Katman */
.search-overlay {
  position: fixed;
  top: 0; left: 0; width: 100vw; height: 38vh; /* Tam ekran */
  background-color: white;
  z-index: 9999; /* Her şeyin üstünde */
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* Header */
.overlay-header {
  width: 100%;
  display: flex;
  justify-content: center; /* Logoyu ortala */
  align-items: center;
  padding: 30px 40px;
  position: relative;
}

.close-btn {
  position: absolute;
  right: 40px; /* Sağ köşeye sabitle */
  background: none; border: none;
  cursor: pointer;
  transform: scale(1.5); /* İkonu biraz büyüt */
}

/* Arama Alanı */
.search-container {
  width: 100%;
  max-width: 800px;
  margin-top: 50px;
  padding: 0 20px;
}

.input-wrapper {
  display: flex;
  border: 1px solid #000;
  padding: 15px;
  align-items: center;
}

.search-input {
  flex: 1;
  border: none;
  outline: none;
  font-size: 16px;
  font-family: 'Arial', sans-serif;
}

.search-icon-btn {
  background: none; border: none; cursor: pointer;
}

/* Öneriler */
.suggestions {
  margin-top: 20px;
  font-size: 13px;
  color: #333;
}

.suggestions p {
  margin-bottom: 10px;
}

.suggest-item {
  margin-left: 10px;
  color: #666;
  cursor: pointer;
}
.suggest-item:hover { text-decoration: underline; color: #000; }

/* Animasyon (Yukarıdan Kayma) */
.slide-down-enter-active, .slide-down-leave-active {
  transition: transform 0.4s ease;
}
.slide-down-enter-from, .slide-down-leave-to {
  transform: translateY(-100%); /* Ekranın üstünden gelsin */
}
</style>