<script setup>
// Videoyu assets klasöründen import ediyoruz
import heroVideo from '@/assets/original.mp4'
</script>

<template>
  <div class="video-container">
    <video autoplay loop muted playsinline class="hero-video">
      <source :src="heroVideo" type="video/mp4">
      Tarayıcınız video etiketini desteklemiyor.
    </video>
    
    </div>
</template>

<style scoped>
.video-container {
  width: 100%;
  height: auto; /* Videonun oranına göre yükseklik */
  max-height: 80vh; /* Çok uzunsa ekranı tamamen kaplamasın */
  overflow: hidden;
  position: relative;
  background-color: #000; /* Video yüklenene kadar siyah */
}

.hero-video {
  width: 100%;
  height: 100%;
  object-fit: cover; /* Alanı doldur */
  display: block;
}

/* Opsiyonel Yazı Stili */
.overlay-text {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
  color: white;
}
</style>