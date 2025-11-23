<script setup>
import MenuLink from '../atoms/MenuLink.vue'

// 'linkTiklandi' adında yeni bir olay (event) tanımlıyoruz
const emit = defineEmits(['menuSecildi', 'menuKapandi', 'linkTiklandi'])

const links = [
  { text: 'YENİ', isRed: false },
  { text: 'ERKEK', isRed: false, id: 'erkek' },
  { text: 'KADIN', isRed: false },
  { text: 'GET THE LOOK', isRed: false },
  { text: 'VOID STUDIOS', isRed: false },
  { text: 'VOID | BASIC', isRed: false },
  { text: 'COUNTRY CLUB', isRed: false },
  { text: 'COLLECTIONS', isRed: true },
  { text: 'OUTLET', isRed: true },
]

// Tıklama olduğunda çalışacak fonksiyon
function tiklamaIslemi(linkIsmi) {
  // Sadece ERKEK veya KADIN için menüyü açmak istiyorsan bu if bloğunu kullan
  if (linkIsmi === 'ERKEK' || linkIsmi === 'KADIN') {
    emit('linkTiklandi', linkIsmi)
  }
}

function mouseGirdi(linkAdi) {
  // Eski MegaMenu kodun varsa burada kalabilir, yoksa silebilirsin
  if (linkAdi === 'ERKEK') emit('menuSecildi')
  else emit('menuKapandi')
}
</script>

<template>
  <nav class="nav-container">
    <div 
      v-for="link in links" 
      :key="link.text"
      class="nav-item-wrapper"
      @mouseenter="mouseGirdi(link.text)"
      @click.prevent="tiklamaIslemi(link.text)" 
    >
      <MenuLink 
        :text="link.text" 
        :isRed="link.isRed"
      />
    </div>
  </nav>
</template>

<style scoped>
.nav-container {
  display: flex;
  align-items: center;
  height: 100%;
}
.nav-item-wrapper {
  height: 100%;
  display: flex;
  align-items: center;
  cursor: pointer;
}
</style>