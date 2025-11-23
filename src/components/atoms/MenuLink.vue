<script setup>
defineProps({ text: String, isRed: Boolean })
</script>

<template>
  <a href="#" :class="['menu-item', { 'red-text': isRed }]">
    {{ text }}
  </a>
</template>

<style scoped>
.menu-item {
  text-decoration: none;
  color: #999797; /* Standart gri ton */
  font-size: 12px;
  font-weight: 700;
  margin: 0 8px; /* Linkler arası boşluk */
  white-space: nowrap; /* Yazıların alt satıra geçmesini engeller */
  transition: 0.3s;
}

.menu-item:hover {
  color: #000;
}

.red-text {
  color: #eb570d63; /* Resimdeki tatlı kırmızı */
}
</style>