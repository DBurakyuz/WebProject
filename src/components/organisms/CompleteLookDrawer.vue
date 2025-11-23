<script setup>
import { ref } from 'vue'
import VoidButton from '../atoms/VoidButton.vue'
import SizeBox from '../atoms/SizeBox.vue'

// Dışarıdan gelen veriler
const props = defineProps({
  isOpen: Boolean,      // Açık mı?
  product: Object       // Tıklanan ürünün bilgileri
})

const emit = defineEmits(['close'])

// Çekmece içindeki durumlar
const selectedSize = ref('S')
const isChecked = ref(true) // Sağdaki tik kutusu

const sizes = ['S', 'M', 'L', 'XL']
// Renkler için temsili resimler (hepsine aynı resmi koyuyorum şimdilik)
const colors = [1, 2, 3, 4, 5, 6, 7] 
</script>

<template>
  <div class="drawer-overlay" :class="{ 'open': isOpen }" @click.self="emit('close')">
    
    <div class="drawer-content">
      
      <div class="drawer-header">
        <h2>Görünümü Tamamla!</h2>
        <span class="sub-text">3 Ürün</span>
        <button class="close-btn" @click="emit('close')">✕</button>
      </div>

      <div class="product-summary" v-if="product">
        
        <div class="img-box">
          <img :src="product.img" alt="Ürün">
        </div>

        <div class="info-box">
          <h3>{{ product.name }}</h3>
          <p class="variant">S / Beyaz</p>
          <div class="price-row">
            <span class="old-price">₺699.00</span>
            <span class="new-price">₺{{ product.price }}</span>
          </div>
        </div>

        <div class="check-box">
           <input type="checkbox" v-model="isChecked">
        </div>

      </div>

      <div class="section">
        <label>BEDEN</label>
        <div class="size-grid">
          <SizeBox 
            v-for="size in sizes" 
            :key="size" 
            :label="size" 
            :selected="selectedSize === size"
            @click="selectedSize = size"
          />
        </div>
      </div>

      <div class="section">
        <label>RENK</label>
        <div class="color-scroll">
          <div v-for="c in colors" :key="c" class="color-item">
            <img :src="product?.img" alt="Renk">
          </div>
        </div>
      </div>

      <div class="footer-btn">
        <VoidButton>Sepete Ekle</VoidButton>
      </div>

    </div>
  </div>
</template>

<style scoped>
/* Karartılmış Arkaplan */
.drawer-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0, 0, 0, 0.5);
  z-index: 999;
  opacity: 0;
  visibility: hidden;
  transition: 0.3s;
}

.drawer-overlay.open {
  opacity: 1;
  visibility: visible;
}

/* Çekmecenin Kendisi (SOL TARAFTAN GELMESİ İÇİN) */
.drawer-content {
  position: absolute;
  top: 0;
  left: -500px; /* Başlangıçta solda gizli */
  width: 450px;
  height: 100vh;
  background: white;
  padding: 30px;
  transition: 0.3s ease-out;
  overflow-y: auto;
  box-shadow: 5px 0 15px rgba(0,0,0,0.1);
}

.drawer-overlay.open .drawer-content {
  left: 0; /* Açılınca ekrana girer */
}

/* Header */
.drawer-header {
  position: relative;
  margin-bottom: 30px;
}
.drawer-header h2 { margin: 0; font-size: 22px; font-weight: 700; }
.sub-text { font-size: 13px; color: #666; }
.close-btn {
  position: absolute; top: 0; right: 0;
  background: none; border: none; font-size: 24px; cursor: pointer;
}

/* Ürün Özeti (Resim, Yazı, Checkbox) */
.product-summary {
  display: flex;
  gap: 15px;
  margin-bottom: 30px;
  align-items: flex-start;
}
.img-box img { width: 80px; height: 110px; object-fit: cover; }
.info-box { flex: 1; }
.info-box h3 { font-size: 14px; font-weight: 600; margin: 0 0 5px 0; }
.variant { font-size: 12px; color: #666; margin-bottom: 5px; }
.old-price { text-decoration: line-through; color: #999; font-size: 13px; margin-right: 5px; }
.new-price { font-weight: 800; font-size: 14px; }

.check-box input { width: 20px; height: 20px; cursor: pointer; accent-color: black; }

/* Seçim Alanları */
.section { margin-bottom: 25px; }
.section label { display: block; font-size: 12px; font-weight: 700; color: #666; margin-bottom: 10px; }

.size-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr); /* 4 tane yan yana */
  gap: 10px;
}

.color-scroll { display: flex; gap: 10px; overflow-x: auto; padding-bottom: 5px; }
.color-item img {
  width: 50px; height: 70px; object-fit: cover; border: 1px solid #ddd; cursor: pointer;
}
.color-item img:hover { border-color: black; }

/* Mobil Uyumluluk */
@media (max-width: 500px) {
  .drawer-content { width: 85%; }
}
</style>