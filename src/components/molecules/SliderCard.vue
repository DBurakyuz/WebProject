<script setup>
defineProps(['item'])
</script>

<template>
  <div class="slider-card">
    <div class="img-container">
      <img :src="item.image" :alt="item.title" loading="lazy" />
    </div>
    <div class="card-info">
      <h3 class="title">{{ item.title }}</h3>
      <div class="price-row">
        <span class="old-price" v-if="item.oldPrice">{{ item.oldPrice }} ₺</span>
        <span class="new-price">{{ item.price }} ₺</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.slider-card { width: 100%; cursor: pointer; font-family: sans-serif; }
.img-container { width: 100%; height: 450px; overflow: hidden; margin-bottom: 15px; }
.img-container img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.5s ease; }
.slider-card:hover img { transform: scale(1.05); }
.title { font-size: 12px; font-weight: 500; margin: 0 0 5px 0; color: #000; }
.old-price { text-decoration: line-through; color: #999; margin-right: 8px; font-size: 12px; }
.new-price { font-weight: 500; color: #000; font-size: 13px; }
</style>