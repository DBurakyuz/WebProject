<script setup>
defineProps({
  direction: String, // 'left' veya 'right'
  disabled: Boolean
})
</script>

<template>
  <button class="slider-arrow" :class="{ 'is-disabled': disabled }">
    <svg v-if="direction === 'left'" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><line x1="19" y1="12" x2="5" y2="12"></line><polyline points="12 19 5 12 12 5"></polyline></svg>
    <svg v-else width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"></line><polyline points="12 5 19 12 12 19"></polyline></svg>
  </button>
</template>

<style scoped>
.slider-arrow {
  background: none; border: none; cursor: pointer; color: #000;
  display: flex; align-items: center; justify-content: center; padding: 5px; transition: opacity 0.3s;
}
.slider-arrow:hover { opacity: 0.6; }
.is-disabled { opacity: 0.2; cursor: default; }
</style>