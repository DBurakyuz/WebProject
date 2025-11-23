<script setup>
defineProps({ rating: Number })
</script>

<template>
  <div class="stars">
    <span v-for="i in 5" :key="i">
      <svg v-if="i <= rating" width="14" height="14" viewBox="0 0 24 24" fill="black" stroke="black" stroke-width="2"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"></polygon></svg>
      <svg v-else width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="#ccc" stroke-width="2"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"></polygon></svg>
    </span>
  </div>
</template>

<style scoped>
.stars { display: flex; gap: 2px; }
</style>