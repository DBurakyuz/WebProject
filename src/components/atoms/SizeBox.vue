<script setup>
defineProps({
  label: String,    // XS, S, M...
  selected: Boolean, // Seçili mi?
  disabled: Boolean  // Stokta yok mu?
})
</script>

<template>
  <button 
    class="size-box" 
    :class="{ 'is-selected': selected, 'is-disabled': disabled }"
  >
    {{ label }}
    <div v-if="disabled" class="line-through"></div>
  </button>
</template>

<style scoped>
.size-box {
  width: 100%; /* Kapsayıcıya göre genişle */
  height: 50px;
  border: 1px solid #e5e5e5;
  background: white;
  color: black;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  position: relative;
  transition: 0.2s;
}

.size-box:hover:not(.is-disabled) {
  border-color: black;
}

/* Seçili Durum (Siyah Zemin) */
.is-selected {
  background-color: black;
  color: white;
  border-color: black;
}

/* Pasif Durum (Silik) */
.is-disabled {
  color: #ccc;
  cursor: not-allowed;
  background-color: #f9f9f9;
}

.line-through {
  position: absolute;
  width: 100%;
  height: 1px;
  background-color: #ccc;
  top: 50%;
  left: 0;
  transform: rotate(-20deg);
}
</style>