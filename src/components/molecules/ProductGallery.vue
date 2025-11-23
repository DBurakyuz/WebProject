<script setup>
// Tek ana resmi import ediyoruz
import anaUrunResmi from '@/assets/mainResim.webp'
</script>

<template>
  <div class="single-gallery">
      <img :src="anaUrunResmi" alt="Ürün Ana Görseli" class="big-image" />
  </div>
</template>

<style scoped>
.single-gallery {
  width: 100%;
  /* Eğer resim çok uzunsa ve ekrandan taşmasını istemiyorsan bir max-height verebilirsin.
     Örn: max-height: 800px; overflow: hidden;
     Ama genelde bu tarz tasarımlarda resim olduğu gibi uzun bırakılır. */
}

.big-image {
  width: 100%;
  height: auto; /* Resmin orijinal en/boy oranını koruması için */
  display: block; /* Resmin altındaki milimetrik boşluğu siler */
  object-fit: cover; /* Resmi bozmadan kutuya doldur */
  border-radius: 4px; /* Hafif estetik bir köşe yuvarlama */
}
</style>