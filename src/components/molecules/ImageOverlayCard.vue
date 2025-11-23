<script setup>
defineProps(['item'])
</script>

<template>
  <div class="image-overlay-card">
    <div class="img-container">
      <img :src="item.image" :alt="item.title" loading="lazy" />
      <div class="overlay"></div>
      <h3 class="title">{{ item.title }}</h3>
    </div>
  </div>
</template>

<style scoped>
.image-overlay-card { width: 100%; cursor: pointer; font-family: sans-serif; position: relative; }
.img-container { width: 100%; height: 600px; overflow: hidden; position: relative; }
.img-container img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.7s ease; }
.image-overlay-card:hover img { transform: scale(1.05); }
.overlay { position: absolute; inset: 0; background: rgba(0,0,0,0.2); pointer-events: none; }
.title { position: absolute; bottom: 30px; left: 30px; font-size: 20px; font-weight: 500; text-transform: uppercase; color: white; margin: 0; letter-spacing: 1px; text-shadow: 0 2px 4px rgba(0,0,0,0.3); z-index: 2; }
</style>