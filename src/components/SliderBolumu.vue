<script setup>

import ProductSlider from './organisms/ProductSlider.vue'
import InterestSlider from './organisms/InterestSlider.vue'
import ImageSlider from './organisms/ImageSlider.vue'
</script>

<template>
  <div class="page-container">
    
    <div class="content">
      <ProductSlider />
      <InterestSlider />
    </div>
    <ImageSlider />
  </div>
</template>

<style scoped>
.page-container { background: white; min-height: 100vh; padding-bottom: 50px; }
.content { display: flex; flex-direction: column; gap: 30px; margin-bottom: 50px; }
</style>