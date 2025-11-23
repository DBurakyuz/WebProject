<script setup>
import { shallowRef } from 'vue'

// --- BİLEŞENLER (Sayfalar) ---
import HeaderBolumu from './components/HeaderBolumu.vue'
import FooterBolumu from './components/FooterBolumu.vue'
import LoginBolumu from './components/LoginBolumu.vue'
import RegisterBolumu from './components/RegisterBolumu.vue'
import SepetBolumu from './components/SepetBolumu.vue'
import ProfilBolumu from './components/ProfilBolumu.vue'
import UrunBolumu from './components/UrunBolumu.vue'
import SliderBolumu from './components/SliderBolumu.vue'

// --- MENÜ LİSTESİ ---
const menuListesi = [
  { 
    id: 1, 
    baslik: 'Header Bölümü', 
    aciklama: 'Logo, Menü ve Arama',
    component: HeaderBolumu 
  },
  { 
    id: 2, 
    baslik: 'Footer Bölümü', 
    aciklama: 'Site Altı ve Linkler',
    component: FooterBolumu 
  },
  { 
    id: 3, 
    baslik: 'Giriş Ekranı', 
    aciklama: 'E-posta ve Şifre Girişi',
    component: LoginBolumu 
  },
  { 
    id: 4, 
    baslik: 'Kayıt Ol Ekranı', 
    aciklama: 'Üyelik Formu',
    component: RegisterBolumu 
  },
  { 
    id: 5, 
    baslik: 'Sepet', 
    aciklama: 'Sepet Özeti',
    component: SepetBolumu 
  },
  { 
    id: 6, 
    baslik: 'Profil Sayfası', 
    aciklama: 'Hesap Bilgileri',
    component: ProfilBolumu 
  },
  { 
    id: 7, 
    baslik: 'Ürün Sayfası', 
    aciklama: 'Detay, Galeri, Tablo',
    component: UrunBolumu 
  },
  { 
    id: 8, 
    baslik: 'Slider', 
    aciklama: 'Ana Sayfa Sliderları',
    component: SliderBolumu 
  }
]

// Başlangıçta seçili olan sayfa
const seciliSayfa = shallowRef(menuListesi[0])
</script>

<template>
  <div class="dashboard-layout">
    
    <aside class="sidebar">
      <div class="brand-area">
        <h1>Dursun Burak Akyüz</h1>
        <span class="subtitle">220101005</span>
      </div>

      <ul class="nav-list">
        <li 
          v-for="menu in menuListesi" 
          :key="menu.id"
          :class="{ 'active': seciliSayfa.id === menu.id }"
          @click="seciliSayfa = menu"
        >
          <span class="menu-title">{{ menu.id }}. {{ menu.baslik }}</span>
          <span class="menu-desc">{{ menu.aciklama }}</span>
        </li>
      </ul>
    </aside>

    <main class="content-area">
      <component v-if="seciliSayfa.component" :is="seciliSayfa.component" />
      
      <div v-else class="empty-state">
        <div class="icon">🚧</div>
        <h2>{{ seciliSayfa.baslik }}</h2>
        <p>Bu bölüm henüz kodlanmadı.</p>
      </div>
    </main>

  </div>
</template>

<style>
/* --- GLOBAL STİLLER (FONT AYARI BURADA) --- */

/* Attığın ekran görüntüsündeki font ailesi */
body, button, input, textarea, select, table, th, td, h1, h2, h3, h4, h5, h6, span, p, a {
  font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji" !important;
  
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

body {
  margin: 0;
  padding: 0;
  color: #000;
  overflow: hidden; /* Dashboard yapısında çift scroll olmaması için */
}

/* --- LAYOUT STİLLERİ --- */
.dashboard-layout { 
  display: flex; 
  height: 100vh; 
  width: 100vw; 
}

/* Sidebar Tasarımı */
.sidebar {
  width: 260px;
  background-color: #111827; /* Koyu Lacivert/Siyah */
  color: #e5e7eb;
  display: flex; 
  flex-direction: column; 
  flex-shrink: 0;
  border-right: 1px solid #374151;
}

.brand-area { 
  padding: 25px 20px; 
  background-color: #0f172a; 
  border-bottom: 1px solid #1f2937; 
}
.brand-area h1 { 
  margin: 0; 
  font-size: 18px; 
  color: white; 
  font-weight: 700; 
}
.subtitle { 
  font-size: 12px; 
  color: #9ca3af; 
  margin-top: 5px; 
  display: block; 
}

.nav-list { 
  list-style: none; 
  padding: 0; 
  margin: 0; 
  overflow-y: auto; 
}

.nav-list li {
  padding: 15px 20px; 
  cursor: pointer; 
  border-bottom: 1px solid #1f2937; 
  transition: 0.2s;
}

.nav-list li:hover { 
  background-color: #1f2937; 
  padding-left: 25px; 
}

.nav-list li.active { 
  background-color: #2563eb; /* Mavi Aktif Renk */
  color: white; 
  border-left: 4px solid #60a5fa;
}

.menu-title {
  display: block;
  font-weight: 600;
  font-size: 14px;
}
.menu-desc {
  display: block;
  font-size: 11px;
  opacity: 0.7;
  margin-top: 2px;
  font-weight: 400;
}

/* İçerik Alanı */
.content-area { 
  flex-grow: 1; 
  background-color: #fff; 
  overflow-y: auto; 
  position: relative; 
}

/* Boş Durum */
.empty-state {
  display: flex; 
  flex-direction: column; 
  align-items: center; 
  justify-content: center;
  height: 100%; 
  color: #666;
}
.icon { 
  font-size: 50px; 
  margin-bottom: 20px; 
}
</style>