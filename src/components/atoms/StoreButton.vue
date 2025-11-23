<script setup>
// Dışarıdan başlık (App Store) ve etiket (IOS) bilgisini alacak
defineProps(['title', 'badge', 'iconType'])
</script>

<template>
  <div class="store-btn">
    <div class="icon-area">
      <svg v-if="iconType === 'apple'" width="24" height="24" viewBox="0 0 24 24" fill="white"><path d="M17.1 13.2c-.1 2 1.8 2.9 1.9 3-1.6 2.3-3.2 4.5-5.5 4.5-1.4 0-2.3-.8-4.3-.8-2 0-2.9.8-4.2.8-2.2 0-4.3-2.2-5.9-6.1C-2.2 9.6 1.2 2.8 6.4 3c1.8 0 3 .9 4 1 1-.1 2.5-1 4.3-1 1.4 0 2.6.7 3.4 1.7-3 1.3-3.4 5.2-1 6.5zM11.9.5c1 0 2.2.7 2.6 2.1-1 0-2.3.6-2.8 1.9-.8 0-2.1-.7-2.4-2 0-1.1 1.1-2 2.6-2z"/></svg>
      
      <svg v-if="iconType === 'android'" width="24" height="24" viewBox="0 0 24 24" fill="white"><path d="M3 2v20l18-10L3 2z"/></svg>
      
      <svg v-if="iconType === 'qr'" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2"><rect x="3" y="3" width="7" height="7"></rect><rect x="14" y="3" width="7" height="7"></rect><rect x="14" y="14" width="7" height="7"></rect><rect x="3" y="14" width="7" height="7"></rect></svg>
    </div>

    <div class="text-area">
      {{ title }}
    </div>

    <div class="badge">
      {{ badge }}
    </div>
  </div>
</template>

<style scoped>
.store-btn {
  background-color: #1a1a1a; /* Koyu Gri */
  display: flex;
  align-items: center;
  padding: 15px 20px;
  margin-bottom: 10px;
  cursor: pointer;
  transition: 0.3s;
  border: 1px solid #333;
}

.store-btn:hover {
  background-color: #333;
  border-color: #555;
}

.icon-area {
  margin-right: 15px;
  display: flex;
  align-items: center;
}

.text-area {
  flex-grow: 1;
  color: white;
  font-size: 13px;
  font-weight: 600;
}

.badge {
  background-color: white;
  color: black;
  padding: 2px 8px;
  font-size: 11px;
  font-weight: bold;
  text-transform: uppercase;
}
</style>