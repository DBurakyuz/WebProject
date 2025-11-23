<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  modelValue: String, // v-model için
  placeholder: String,
  type: { type: String, default: 'text' } // 'text' veya 'password'
})

const emit = defineEmits(['update:modelValue'])

// Şifre görünürlüğünü kontrol eden durum
const isPasswordVisible = ref(false)

// Eğer göz açık ise type="text", kapalı ise type="password" olsun
const inputType = computed(() => {
  if (props.type === 'password' && isPasswordVisible.value) {
    return 'text'
  }
  return props.type
})

function togglePassword() {
  isPasswordVisible.value = !isPasswordVisible.value
}
</script>

<template>
  <div class="input-wrapper">
    <input 
      :type="inputType"
      :placeholder="placeholder"
      :value="modelValue"
      @input="emit('update:modelValue', $event.target.value)"
      class="styled-input"
    />

    <div v-if="type === 'password'" class="eye-icon" @click="togglePassword">
      <svg v-if="isPasswordVisible" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="black" stroke-width="2"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path><circle cx="12" cy="12" r="3"></circle></svg>
      
      <svg v-else width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="black" stroke-width="2"><path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"></path><line x1="1" y1="1" x2="23" y2="23"></line></svg>
    </div>
  </div>
</template>

<style scoped>
.input-wrapper {
  position: relative; /* İkonu içinde konumlandırmak için */
  width: 100%;
  margin-bottom: 20px;
}

.styled-input {
  width: 100%;
  padding: 15px;
  border: 1px solid #000; /* Siyah ince çerçeve */
  font-size: 14px;
  outline: none;
  box-sizing: border-box; /* Padding taşmasın diye */
  transition: border-width 0.1s;
}

.styled-input:focus {
  border-width: 2px; /* Tıklayınca çerçeve kalınlaşsın */
}

.eye-icon {
  position: absolute;
  right: 15px;
  top: 50%;
  transform: translateY(-50%); /* Dikey ortalama */
  cursor: pointer;
  display: flex;
  align-items: center;
}
</style>