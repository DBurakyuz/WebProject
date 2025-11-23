<script setup>
const props = defineProps(['count'])
const emit = defineEmits(['update:count'])

function azalt() {
  if (props.count > 1) {
    emit('update:count', props.count - 1)
  }
}

function arttir() {
  emit('update:count', props.count + 1)
}
</script>

<template>
  <div class="qty-selector">
    <button @click="azalt" class="qty-btn">-</button>
    <span class="count">{{ count }}</span>
    <button @click="arttir" class="qty-btn">+</button>
  </div>
</template>

<style scoped>
.qty-selector {
  display: flex;
  align-items: center;
  border: 1px solid #ddd;
  background-color: #f9f9f9;
  width: fit-content;
}

.qty-btn {
  background: none;
  border: none;
  padding: 8px 12px;
  cursor: pointer;
  font-size: 16px;
  color: #333;
}

.qty-btn:hover {
  background-color: #eee;
}

.count {
  padding: 0 10px;
  font-weight: 600;
  font-size: 14px;
  min-width: 20px;
  text-align: center;
}
</style>