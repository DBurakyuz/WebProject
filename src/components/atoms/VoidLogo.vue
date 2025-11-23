<script setup>
// 1. Resmi bir değişkenmiş gibi import ediyoruz
import logoGorseli from '@/assets/voidLogo.webp' 
// DİKKAT: Dosya uzantısı (.png, .jpg, .svg) neyse onu yazdığından emin ol!
</script>

<template>
  <img :src="logoGorseli" alt="VOID Logo" class="logo-img" />
</template>

<style scoped>
.logo-img {
  height: 30px; /* Resmin yüksekliğini tasarıma göre ayarla */
  width: auto;  /* Genişlik otomatik oranlansın */
  cursor: pointer;
  margin-right: 30px; /* Arama butonu ile mesafe */
  display: block; /* Resmin altındaki boşluğu siler */
}
</style>