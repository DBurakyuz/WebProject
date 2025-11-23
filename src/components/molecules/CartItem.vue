<script setup>
import QuantitySelector from '../atoms/QuantitySelector.vue'

// Ürün bilgilerini dışarıdan alıyoruz
const props = defineProps(['item'])
const emit = defineEmits(['sil', 'adetGuncelle'])
</script>

<template>
  <div class="cart-item">
    
    <div class="img-wrapper">
      <img :src="item.image" :alt="item.title" />
    </div>

    <div class="item-details">
      <h3 class="item-title">{{ item.title }}</h3>
      <p class="variant">Beden: {{ item.size }}</p>
      <p class="variant">Renk: {{ item.color }}</p>
      
      <p class="item-price">{{ item.price }} ₺</p>
    </div>

    <div class="item-actions">
      <button class="delete-btn" @click="emit('sil', item.id)">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>
      </button>
      
      <QuantitySelector 
        :count="item.quantity" 
        @update:count="(val) => emit('adetGuncelle', { id: item.id, val })" 
      />
    </div>

  </div>
</template>

<style scoped>
.cart-item {
  display: flex;
  gap: 20px;
  padding: 20px 0;
  border-bottom: 1px solid #eee;
  align-items: flex-start;
}

.img-wrapper img {
  width: 100px;
  height: 130px;
  object-fit: cover; /* Resmi kırpmadan kutuya sığdır */
  border-radius: 4px;
}

.item-details {
  flex-grow: 1;
}

.item-title {
  font-size: 16px;
  font-weight: 700;
  margin: 0 0 10px 0;
}

.variant {
  font-size: 13px;
  color: #666;
  margin: 4px 0;
}

.item-price {
  font-weight: 700;
  margin-top: 10px;
  font-size: 15px;
}

.item-actions {
  display: flex;
  flex-direction: column;
  align-items: flex-end; /* Sağa yasla */
  gap: 15px;
}

.delete-btn {
  background: none;
  border: none;
  cursor: pointer;
  color: #999;
  padding: 5px;
}
.delete-btn:hover { color: red; }
</style>