<script setup>
import ProductDetailSection from './organisms/ProductDetailSection.vue'
// import InterestSlider from './organisms/InterestSlider.vue'  <-- EĞER HATA VARSA BUNU KAPALI TUT
import ReviewsSection from './organisms/ReviewsSection.vue'
</script>

<template>
  <div class="product-wrapper">
    
    <ProductDetailSection />
    
    <ReviewsSection />

  </div>
</template>

<style scoped>
.product-wrapper {
  background-color: white;
  min-height: 100vh;
  padding-bottom: 50px;
}
</style>