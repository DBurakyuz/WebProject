<script setup>
import { ref } from 'vue'
import SliderCard from '../molecules/SliderCard.vue'
import SliderArrow from '../atoms/SliderArrow.vue'
import img1 from '@/assets/look-1.webp'
import img2 from '@/assets/look-2.webp'
import img3 from '@/assets/look-3.webp'
import img4 from '@/assets/look-4.webp'
import img5 from '@/assets/look-5.webp'
import img6 from '@/assets/look-1.webp'

const items = ref([
  { id: 1, title: 'KOMBİN 250', oldPrice: '3.000', price: '1.647', image: img1 },
  { id: 2, title: 'KOMBİN 249', oldPrice: '2.800', price: '2.147', image: img2 },
  { id: 3, title: 'KOMBİN 248', oldPrice: '3.900', price: '1.947', image: img3 },
  { id: 4, title: 'KOMBİN 247', oldPrice: '2.500', price: '1.987', image: img4 },
  { id: 5, title: 'KOMBİN 246', oldPrice: '4.200', price: '2.500', image: img5 },
  { id: 6, title: 'KOMBİN 246', oldPrice: '4.200', price: '2.500', image: img6 },
])
const sliderRef = ref(null)
function scrollSlider(dir) {
  const amnt = sliderRef.value.offsetWidth / 4
  sliderRef.value.scrollBy({ left: dir === 'left' ? -amnt : amnt, behavior: 'smooth' })
}
</script>

<template>
  <div class="slider-wrapper">
    <h2 class="section-title">Bu Look'lardan İlham Al</h2>
    <div class="slider-container" ref="sliderRef">
      <div v-for="item in items" :key="item.id" class="slider-item-wrapper">
        <SliderCard :item="item" />
      </div>
    </div>
    <div class="controls">
      <SliderArrow direction="left" @click="scrollSlider('left')" />
      <SliderArrow direction="right" @click="scrollSlider('right')" />
    </div>
  </div>
</template>

<style scoped>
.slider-wrapper { max-width: 1400px; margin: 0 auto; padding: 40px 20px; }
.section-title { font-size: 24px; font-weight: 500; margin-bottom: 30px; letter-spacing: 1px; text-align: center; }
.slider-container { display: flex; gap: 20px; overflow-x: auto; scroll-behavior: smooth; padding-bottom: 20px; scrollbar-width: none; }
.slider-container::-webkit-scrollbar { display: none; }
.slider-item-wrapper { flex: 0 0 calc((100% - 60px) / 4); min-width: 0; }
.controls { display: flex; justify-content: center; gap: 30px; margin-top: 10px; }
@media (max-width: 900px) { .slider-item-wrapper { flex: 0 0 calc((100% - 20px) / 2); } }
</style>