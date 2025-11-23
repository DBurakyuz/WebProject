<script setup>
// Yıldız bileşenini buradan çağırıyoruz, yolun doğru olduğundan emin oluyoruz
import StarRating from '../atoms/StarRating.vue'
defineProps(['review'])
</script>

<template>
  <div class="review-card">
    <div class="header">
      <span class="name">{{ review.name }}</span>
      <span class="date">{{ review.date }}</span>
    </div>
    <div class="stars-row">
      <StarRating :rating="review.rating" />
    </div>
    <h4 class="title">{{ review.title }}</h4>
    <p class="text">{{ review.text }}</p>
    <div class="meta" v-if="review.size">Tercih Edilen Beden: <strong>{{ review.size }}</strong></div>
  </div>
</template>

<style scoped>
.review-card { border-bottom: 1px solid #eee; padding: 20px 0; font-family: sans-serif; }
.header { display: flex; justify-content: space-between; font-size: 12px; color: #666; margin-bottom: 5px; }
.name { font-weight: bold; color: black; }
.stars-row { margin-bottom: 10px; }
.title { font-size: 14px; font-weight: 700; margin: 0 0 5px 0; text-transform: uppercase; }
.text { font-size: 13px; margin: 0 0 10px 0; line-height: 1.5; }
.meta { font-size: 11px; color: #888; }
</style>