<script setup>
import { ref, computed } from 'vue'
import VoidButton from '../atoms/VoidButton.vue'
import img1 from '@/assets/look-1.webp'
import img2 from '@/assets/look-2.webp'

// --- VERİ (STATE) ---
const couponCode = ref('')
const cartItems = ref([
  { id: 1, title: 'Kışlık VOID Siyah Premium Eşofman Altı', variant: 'S, Siyah', oldPrice: 1099, price: 799, quantity: 1, image: img1 },
  { id: 2, title: 'VOID Premium Oversize Basic Tişört', variant: 'M, Beyaz', price: 499, quantity: 1, image: img2 }
])

// --- MANTIK (LOGIC) ---
const shipping = 99.00
const subTotal = computed(() => cartItems.value.reduce((sum, i) => sum + (i.price * i.quantity), 0))
const total = computed(() => subTotal.value + shipping)

// Tek satırlık yardımcı fonksiyonlar
const formatPrice = (val) => val?.toLocaleString('tr-TR', { minimumFractionDigits: 2 })
const removeItem = (id) => cartItems.value = cartItems.value.filter(i => i.id !== id)
const updateQty = (item, n) => { if (item.quantity + n > 0) item.quantity += n }
const applyCoupon = () => couponCode.value ? (alert('Kupon Eklendi!'), couponCode.value = '') : null
</script>

<template>
  <div class="cart-container">
    <h1 class="page-title">Sepetim</h1>

    <div class="cart-layout" v-if="cartItems.length > 0">
      <div class="cart-list">
        <div v-for="item in cartItems" :key="item.id" class="cart-item">
          <img :src="item.image" class="item-img" :alt="item.title" />
          
          <div class="item-info">
            <div class="details">
              <h3 class="title">{{ item.title }}</h3>
              <p class="variant">{{ item.variant }}</p>
              <div class="prices">
                <span v-if="item.oldPrice" class="old">₺{{ formatPrice(item.oldPrice) }}</span>
                <span class="current">₺{{ formatPrice(item.price) }}</span>
              </div>
            </div>

            <div class="actions">
              <button @click="removeItem(item.id)" class="del-btn">✕</button>
              <div class="qty-box">
                <button @click="updateQty(item, -1)">-</button>
                <span>{{ item.quantity }}</span>
                <button @click="updateQty(item, 1)">+</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="summary">
        <div class="row"><span>Ara Toplam</span> <span>₺{{ formatPrice(subTotal) }}</span></div>
        <div class="row"><span>Kargo</span> <span>₺{{ formatPrice(shipping) }}</span></div>
        <div class="row total"><span>Toplam</span> <span>₺{{ formatPrice(total) }}</span></div>

        <div class="coupon">
          <input v-model="couponCode" placeholder="Kupon Kodu" />
          <button @click="applyCoupon">Ekle</button>
        </div>
        <VoidButton>Satın Al</VoidButton>
      </div>
    </div>

    <div v-else class="empty">Sepetinizde ürün bulunmamaktadır.</div>
  </div>
</template>

<style scoped>
/* LAYOUT */
.cart-container { max-width: 1200px; margin: 0 auto; padding: 40px 20px; font-family: sans-serif; }
.page-title { font-size: 24px; font-weight: 700; margin-bottom: 30px; }
.cart-layout { display: flex; gap: 50px; align-items: flex-start; }
.cart-list { flex: 1; }

/* ÜRÜN KARTI */
.cart-item { display: flex; gap: 20px; padding-bottom: 25px; margin-bottom: 25px; border-bottom: 1px solid #eee; }
.item-img { width: 90px; height: 120px; object-fit: cover; }
.item-info { flex: 1; display: flex; justify-content: space-between; }
.title { font-size: 14px; font-weight: 700; margin: 0 0 5px; }
.variant { font-size: 12px; color: #666; margin-bottom: 8px; }
.prices { font-size: 14px; }
.old { text-decoration: line-through; color: #999; margin-right: 10px; font-size: 12px; }
.current { font-weight: 700; }

/* AKSİYONLAR */
.actions { display: flex; flex-direction: column; align-items: flex-end; justify-content: space-between; }
.del-btn { background: none; border: none; cursor: pointer; font-size: 16px; color: #999; }
.del-btn:hover { color: red; }
.qty-box { display: flex; align-items: center; gap: 10px; background: #f5f5f5; padding: 5px 10px; border-radius: 4px; }
.qty-box button { border: none; background: none; cursor: pointer; font-weight: 700; }
.qty-box span { font-size: 13px; font-weight: 600; min-width: 15px; text-align: center; }

/* ÖZET KUTUSU */
.summary { width: 350px; background: #f9f9f9; padding: 25px; }
.row { display: flex; justify-content: space-between; margin-bottom: 12px; font-size: 13px; color: #333; }
.total { font-size: 16px; font-weight: 800; color: black; margin-top: 15px; border-top: 1px solid #ddd; padding-top: 15px; }
.coupon { display: flex; margin: 20px 0; }
.coupon input { flex: 1; padding: 10px; border: 1px solid #ddd; outline: none; }
.coupon button { background: black; color: white; border: none; padding: 0 15px; font-weight: 700; cursor: pointer; }
.empty { text-align: center; padding: 50px; color: #666; background: #f9f9f9; }

@media (max-width: 850px) { .cart-layout { flex-direction: column; } .summary { width: 100%; box-sizing: border-box; } }
</style>