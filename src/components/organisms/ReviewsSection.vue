<script setup>
import { ref } from 'vue'
import StarRating from '../atoms/StarRating.vue'

const ratingsDistribution = ref([
  { stars: 5, percentage: 0 },
  { stars: 4, percentage: 0 },
  { stars: 3, percentage: 0 },
  { stars: 2, percentage: 0 },
  { stars: 1, percentage: 0 },
])
</script>

<template>
  <div class="reviews-container">
    
    <h2 class="section-title">Müşteri Yorumları</h2>
    
    <div class="score-wrapper">
      <div class="score-value">0.0</div>
      <div class="score-label">Ortalama Puan</div>
    </div>

    <div class="distribution-list">
      <div v-for="row in ratingsDistribution" :key="row.stars" class="dist-row">
        <div class="stars-col">
          <StarRating :rating="row.stars" />
        </div>
        <div class="bar-col">
          <div class="bar-bg">
            <div class="bar-fill" :style="{ width: row.percentage + '%' }"></div>
          </div>
        </div>
      </div>
    </div>

    <button class="write-review-btn">
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
        <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"></path>
        <path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"></path>
      </svg>
      <span>ÜRÜNÜ DEĞERLENDİR</span>
    </button>

  </div>
</template>

<style scoped>
.reviews-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 50px 20px;
  border-top: 1px solid #e5e5e5;
  margin-top: 40px;
  font-family: 'Inter', sans-serif !important;
}

.section-title {
  font-size: 28px;
  font-weight: 400; /* İnce başlık (Görseldeki gibi) */
  margin-bottom: 25px;
  color: #000;
  letter-spacing: -0.5px;
}

.score-wrapper { margin-bottom: 25px; }

.score-value {
  font-size: 38px;
  font-weight: 400;
  line-height: 1;
  margin-bottom: 5px;
  letter-spacing: -1px;
}

.score-label {
  font-size: 12px;
  font-weight: 500;
  color: #666;
}

.dist-row {
  display: flex;
  align-items: center;
  margin-bottom: 10px;
  gap: 15px;
}

.stars-col { width: 80px; display: flex; align-items: center; }

.bar-col { width: 350px; max-width: 100%; }

.bar-bg {
  width: 100%;
  height: 8px;
  background-color: #e6e6e6;
  border-radius: 10px;
  overflow: hidden;
}

.bar-fill { height: 100%; background-color: #000; border-radius: 10px; }

.write-review-btn {
  margin-top: 35px;
  background: none;
  border: none;
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  color: #555;
  font-size: 12px;
  font-weight: 700;
  padding: 0;
}
.write-review-btn:hover { color: #000; }

@media (max-width: 768px) { .bar-col { width: 100%; } }
</style>