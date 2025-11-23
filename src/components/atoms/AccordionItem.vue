<script setup>
import { ref } from 'vue'

defineProps(['title'])
const isOpen = ref(false)
</script>

<template>
  <div class="accordion-wrapper">
    <button class="accordion-header" @click="isOpen = !isOpen">
      <span class="acc-title">{{ title }}</span>
      
      <svg 
        class="arrow-icon" 
        :class="{ 'rotated': isOpen }"
        width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
      >
        <polyline points="6 9 12 15 18 9"></polyline>
      </svg>
    </button>
    
    <transition name="expand">
      <div v-if="isOpen" class="accordion-content">
        <slot></slot>
      </div>
    </transition>
  </div>
</template>

<style scoped>
.accordion-wrapper {
  border-bottom: 1px solid #e5e5e5;
}

.accordion-header {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 0;
  background: none;
  border: none;
  cursor: pointer;
}

.acc-title {
  font-size: 13px;
  font-weight: 700; /* Kalın Başlık */
  color: #000;
}

.arrow-icon {
  transition: transform 0.3s ease; /* Dönme animasyonu */
}

/* Açıkken 180 derece dön */
.rotated {
  transform: rotate(180deg);
}

.accordion-content {
  padding-bottom: 20px;
  font-size: 13px;
  line-height: 1.6;
  color: #000;
}

/* Açılış Animasyonu */
.expand-enter-active, .expand-leave-active {
  transition: all 0.3s ease; max-height: 300px; opacity: 1;
}
.expand-enter-from, .expand-leave-to {
  max-height: 0; opacity: 0;
}
</style>