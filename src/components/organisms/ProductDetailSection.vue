<script setup>
import { ref } from 'vue'

// --- BİLEŞENLER ---
import ProductGallery from '../molecules/ProductGallery.vue'
import SizeBox from '../atoms/SizeBox.vue'
import VoidButton from '../atoms/VoidButton.vue'
import AccordionItem from '../atoms/AccordionItem.vue'
import CompleteLookDrawer from './CompleteLookDrawer.vue' 

// --- RESİM IMPORTLARI ---
import mainImg from '@/assets/mainResim.webp'
import look1 from '@/assets/look-1.webp'
import look2 from '@/assets/look-2.webp'
import look3 from '@/assets/look-3.webp'

// --- ÜRÜN BİLGİLERİ ---
const product = {
  title: 'VOID BACK LOGO PREMIUM DIAGONAL OVERSIZE HOODIE',
  sku: 'VOID-PSN-SKU: VOID-PSN-00005_1_S',
  oldPrice: 1.399,
  price: 1.119,
  isPreOrder: true
}

// --- BEDEN YÖNETİMİ ---
const sizes = [
  { label: 'XS', disabled: false },
  { label: 'S', disabled: false },
  { label: 'M', disabled: false },
  { label: 'L', disabled: true }, 
  { label: 'XL', disabled: false }
]
const selectedSize = ref('S')

// --- MODAL KONTROLLERİ ---
const isDrawerOpen = ref(false)         
const selectedLookProduct = ref(null)   

// --- KOMBİN ÜRÜNLERİ ---
const relatedProducts = [
  { img: look1, name: 'VOID Basic Tişört', price: 499.00 },
  { img: look2, name: 'VOID Çorap Seti', price: 199.00 },
  { img: look3, name: 'VOID Şapka', price: 299.00 }
]

function openLookDrawer(item) {
  selectedLookProduct.value = item
  isDrawerOpen.value = true
}
</script>

<template>
  <div class="product-page-layout">
    
    <CompleteLookDrawer 
      :isOpen="isDrawerOpen" 
      :product="selectedLookProduct"
      @close="isDrawerOpen = false"
    />

    <div class="left-col">
      <ProductGallery />
    </div>

    <div class="right-col">
      <div class="sticky-content">
        
        <h1 class="product-title">{{ product.title }}</h1>
        <p class="sku">SKU: {{ product.sku }}</p>

        <div class="price-area">
          <span class="old-price">₺{{ product.oldPrice }}</span>
          <span class="current-price">₺{{ product.price }}</span>
        </div>

        <p v-if="product.isPreOrder" class="pre-order-note">"Ön Sipariş" Ürünüdür.</p>
        <hr class="divider">

        <div class="section-label">BEDEN</div>
        <div class="size-grid">
          <SizeBox 
            v-for="s in sizes" :key="s.label" :label="s.label" 
            :selected="selectedSize === s.label" :disabled="s.disabled"
            @click="!s.disabled && (selectedSize = s.label)"
          />
        </div>

        <div class="section-label" style="margin-top: 25px;">RENK</div>
        <div class="color-option">
          <img :src="mainImg" alt="Siyah">
          <span>Siyah</span>
        </div>

        <div class="complete-look">
          <div class="section-header">
            <span>Görünümü Tamamla!</span>
            <span class="gray">{{ relatedProducts.length }} Ürün ></span>
          </div>
          <div class="look-items">
            <div 
              v-for="(item, i) in relatedProducts" 
              :key="i" 
              class="look-card"
              @click="openLookDrawer(item)" 
            >
              <img :src="item.img" :alt="item.name">
            </div>
          </div>
        </div>

        <div class="action-buttons">
          
          <div class="add-btn-wrapper">
            <VoidButton class="void-add-btn">Sepete Ekle</VoidButton>
          </div>
          
          <button class="icon-btn fav-btn">
            <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path></svg>
          </button>

          <button class="icon-btn share-btn">
            <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="18" cy="5" r="3"></circle><circle cx="6" cy="12" r="3"></circle><circle cx="18" cy="19" r="3"></circle><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"></line><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"></line></svg>
          </button>

        </div>

        <div class="accordions-area">
          <AccordionItem title="Ürün Detayı">
            <div class="void-text-style">
              
              <p ><strong>Ürün Bakım Önerisi:</strong></p>
              <p>Ürün yıkama ve ütüleme işlemi iç etiketindeki talimatlara göre yapılmalıdır.
Kurutma yapılmaması önerilir.</p>
<p ><strong>Teslimat Süresi:</strong></p>
              <p>Bu ürün 3-7 iş günü içinde kargoya verilir.</p>
              <br><hr class="inner-divider"><br>
              <p> <strong>Ürün Kumaş Bilgisi:</strong> </p>

              <p>480 Gsm diyagonel ağır gramajlı kumaş.
</p>
              <br><hr class="inner-divider"><br>

              <p ><strong>Beden Ölçüleri ve Doğru Beden Seçimi:</strong></p>
              <p>Tekstil ürünlerinde beden seçimi modellere göre değişkenlik gösterebilir. Siz de doğru bir seçim için dolabınızdaki beğendiğiniz bir ürünün ölçülerini alıp sipariş oluşturabilirsiniz.
Ölçülerde +1/-1 cm farklılık olabilir.</p>
              
              <table class="inline-size-table">
                <thead>
                  <tr><th>BEDEN</th><th>Göğüs(cm)</th><th>Boy(cm)</th></tr>
                </thead>
                <tbody>
                  <tr><td>Small</td><td>71</td><td>63</td></tr>
                  <tr><td>Medium</td><td>72</td><td>64 </td></tr>
                  <tr><td>Large</td><td>75</td><td>67</td></tr>
                  <tr><td>XLarge</td><td>80</td><td>68</td></tr>
                
                </tbody>
              </table>

              <br><hr class="inner-divider"><br>

              
            </div>
          </AccordionItem>
        </div>

      </div>
    </div>
  </div>
</template>

<style scoped>
/* GENEL SAYFA AYARLARI */
.product-page-layout {
  display: flex; max-width: 1400px; margin: 0 auto; gap: 40px; padding: 20px; 
  font-family: 'Gantari', sans-serif !important; /* Font Zorlama */
}
.left-col { width: 65%; }
.right-col { width: 35%; position: relative; }
.sticky-content { position: sticky; top: 20px; height: fit-content; }

/* TİPOGRAFİ (VOID STİLİ) */
.product-title { font-size: 22px; font-weight: 500 !important; margin-bottom: 10px; line-height: 1.3; letter-spacing: -1px; color: #000; }
.sku { font-size: 12px; color: #666; margin-bottom: 15px; }
.price-area { font-size: 18px; margin-bottom: 10px; }
.old-price { text-decoration: line-through; color: #999; margin-right: 10px; font-size: 12px; }
.current-price { font-weight: 500 !important; font-size: 18px; color: #000; letter-spacing: -0.5px; }
.pre-order-note { font-size: 13px; color: #333; margin-bottom: 15px; }
.divider { border: 0; border-top: 1px solid #eee; margin: 20px 0; }
.section-label { font-size: 12px; font-weight: 500 !important; color: #000; margin-bottom: 10px; text-transform: uppercase; letter-spacing: -0.2px; }

/* BUTONLAR GRUBU */
.action-buttons {
  display: flex;
  gap: 10px;
  margin: 30px 0;
  height: 50px; /* Sabit Yükseklik */
}

.add-btn-wrapper { flex-grow: 1; height: 100%; }

/* VoidButton CSS Ezme */
:deep(.void-add-btn) {
  height: 100% !important;
  margin: 0 !important;
  font-weight: 500 !important;
  text-transform: uppercase;
  font-size: 14px;
}

/* İkon Butonları (Kalp ve Paylaş) */
.icon-btn {
  width: 50px; /* Genişlik */
  height: 100%; /* Yükseklik (Sepete Ekle ile eşit) */
  border: 1px solid #e5e5e5;
  background: white;
  display: flex; align-items: center; justify-content: center;
  cursor: pointer; transition: all 0.2s; color: #000;
}
.icon-btn:hover { border-color: #000; background-color: #f9f9f9; }

/* DİĞER BİLEŞENLER */
.size-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 10px; }
.color-option { border: 1px solid #000; display: inline-flex; flex-direction: column; align-items: center; padding: 5px; cursor: pointer; font-size: 11px; width: 60px; }
.color-option img { width: 100%; height: auto; margin-bottom: 5px; }
.complete-look { border: 1px solid #eee; padding: 15px; margin: 30px 0; border-radius: 4px; }
.section-header { display: flex; justify-content: space-between; font-size: 12px; font-weight: 700; margin-bottom: 10px; }
.look-items { display: flex; gap: 10px; overflow-x: auto; }
.look-card { cursor: pointer; transition: opacity 0.2s; }
.look-card:hover { opacity: 0.8; }
.look-card img { width: 70px; height: 100px; object-fit: cover; border-radius: 2px; }

/* AKORDEON İÇERİK */
.accordions-area { margin-top: 40px; border-top: 1px solid #e5e5e5; }
.void-text-style p { margin: 0 0 5px 0; color: #000; font-size: 13px; line-height: 1.5; }
.bold-header { font-weight: 800; margin-bottom: 8px !important; display: block; text-transform: uppercase; font-size: 12px; }
strong { font-weight: 700; }
.inner-divider { border: 0; border-top: 1px dashed #ddd; margin: 15px 0; }

/* TABLO */
.inline-size-table { width: 100%; border-collapse: collapse; font-size: 12px; color: #333; margin-top: 5px; }
.inline-size-table th { background-color: #f5f5f5; padding: 8px; font-weight: 500; border: 1px solid #eee; text-align: center; }
.inline-size-table td { padding: 8px; border: 1px solid #eee; text-align: center; }
.inline-size-table tr:hover { background-color: #fafafa; }

@media (max-width: 900px) {
  .product-page-layout { flex-direction: column; }
  .left-col, .right-col { width: 100%; }
  .sticky-content { position: static; }
}
</style>