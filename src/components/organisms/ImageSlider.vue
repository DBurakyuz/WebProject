<script setup>
import { ref } from 'vue'
import ImageOverlayCard from '../molecules/ImageOverlayCard.vue'
import SliderArrow from '../atoms/SliderArrow.vue'
import img1 from '@/assets/look-1.webp'
import img2 from '@/assets/look-2.webp'
import img3 from '@/assets/look-3.webp'
import img4 from '@/assets/look-4.webp'
import img5 from '@/assets/look-5.webp'

const items = ref([
  { id: 1, title: 'BASIC', image: img1 },
  { id: 2, title: 'GÖMLEK', image: img2 },
  { id: 3, title: 'FORMA', image: img3 },
  { id: 4, title: 'SWEATSHIRT', image: img4 },
  { id: 5, title: 'PANTOLON', image: img5 }
])
const sliderRef = ref(null)
function scrollSlider(dir) {
  const amnt = sliderRef.value.offsetWidth / 3
  sliderRef.value.scrollBy({ left: dir === 'left' ? -amnt : amnt, behavior: 'smooth' })
}
</script>

<template>
  <div class="img-slider-wrap">
    <button class="arr-btn left" @click="scrollSlider('left')"><SliderArrow direction="left" /></button>
    <div class="img-slider-container" ref="sliderRef">
      <div v-for="item in items" :key="item.id" class="img-item">
        <ImageOverlayCard :item="item" />
      </div>
    </div>
    <button class="arr-btn right" @click="scrollSlider('right')"><SliderArrow direction="right" /></button>
  </div>
</template>

<style scoped>
.img-slider-wrap { position: relative; width: 100%; margin-top: 0; }
.img-slider-container { display: flex; overflow-x: auto; scroll-behavior: smooth; scrollbar-width: none; }
.img-slider-container::-webkit-scrollbar { display: none; }
.img-item { flex: 0 0 33.33%; border-right: 1px solid white; }
.arr-btn {
  position: absolute; top: 50%; transform: translateY(-50%); z-index: 10;
  background: white; border: none; border-radius: 50%; width: 40px; height: 40px;
  display: flex; align-items: center; justify-content: center; cursor: pointer; box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}
.left { left: 20px; }
.right { right: 20px; }
@media (max-width: 900px) { .img-item { flex: 0 0 50%; } }
</style>