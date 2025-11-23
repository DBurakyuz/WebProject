<script setup>
import { ref } from 'vue'
import InterestCard from '../molecules/InterestCard.vue'
import SliderArrow from '../atoms/SliderArrow.vue'
import img1 from '@/assets/look-1.webp'
import img2 from '@/assets/look-2.webp'
import img3 from '@/assets/look-3.webp'
import img4 from '@/assets/look-4.webp'
import img5 from '@/assets/look-1.webp'
import img6 from '@/assets/look-2.webp'
import img7 from '@/assets/look-3.webp'
import img8 from '@/assets/look-4.webp'

const items = ref([
  { id: 1, title: 'VOID Baggy Pantolon', oldPrice: '1.099', price: '809', image: img1, sizes: ['29','30'], colors: ['#d2b48c', '#000'] },
  { id: 2, title: 'VOID Oversize Tişört', oldPrice: '749', price: '599', image: img2, sizes: ['S','M'], colors: ['#fff', '#000'] },
  { id: 3, title: 'VOID Eşofman Altı', oldPrice: '899', price: '799', image: img3, sizes: ['S','M'], colors: ['#0000FF'] },
  { id: 4, title: 'VOID Hoodie', oldPrice: '1.200', price: '950', image: img4, sizes: ['M','L'], colors: ['#800000'] },
  { id: 5, title: 'VOID Baggy Pantolon', oldPrice: '1.099', price: '809', image: img5, sizes: ['29','30'], colors: ['#d2b48c', '#000'] },
  { id: 6, title: 'VOID Oversize Tişört', oldPrice: '749', price: '599', image: img6, sizes: ['S','M'], colors: ['#fff', '#000'] },
  { id: 7, title: 'VOID Eşofman Altı', oldPrice: '899', price: '799', image: img7, sizes: ['S','M'], colors: ['#0000FF'] },
  { id: 8, title: 'VOID Hoodie', oldPrice: '1.200', price: '950', image: img8, sizes: ['M','L'], colors: ['#800000'] }
])
const sliderRef = ref(null)
function scrollSlider(dir) {
  const amnt = sliderRef.value.offsetWidth / 4
  sliderRef.value.scrollBy({ left: dir === 'left' ? -amnt : amnt, behavior: 'smooth' })
}
</script>

<template>
  <div class="slider-wrapper">
    <h2 class="section-title">İlgini Çekebilir</h2>
    <div class="slider-container" ref="sliderRef">
      <div v-for="item in items" :key="item.id" class="slider-item-wrapper">
        <InterestCard :item="item" />
      </div>
    </div>
    <div class="controls">
      <SliderArrow direction="left" @click="scrollSlider('left')" />
      <SliderArrow direction="right" @click="scrollSlider('right')" />
    </div>
  </div>
</template>

<style scoped>
/* ProductSlider ile aynı yapı */
.slider-wrapper { max-width: 1400px; margin: 0 auto; padding: 40px 20px; border-top: 1px solid #eee; }
.section-title { font-size: 24px; font-weight: 500; margin-bottom: 30px; letter-spacing: 1px; text-align: center;}
.slider-container { display: flex; gap: 20px; overflow-x: auto; scroll-behavior: smooth; padding-bottom: 20px; scrollbar-width: none; }
.slider-container::-webkit-scrollbar { display: none; }
.slider-item-wrapper { flex: 0 0 calc((100% - 60px) / 4); min-width: 0; }
.controls { display: flex; justify-content: center; gap: 30px; }
@media (max-width: 900px) { .slider-item-wrapper { flex: 0 0 calc((100% - 20px) / 2); } }
</style>