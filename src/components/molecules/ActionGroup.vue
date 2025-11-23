<script setup>
import IconBtn from '../atoms/IconBtn.vue'
</script>

<template>
  <div class="action-group">
    <IconBtn iconName="user" />
    <IconBtn iconName="cart" />
  </div>
</template>

<style scoped>
.action-group {
  display: flex;
  gap: 15px;
}
</style>