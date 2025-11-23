<script setup>
defineProps(['aktifSekme'])
defineEmits(['sekmeDegis'])

const menuler = [
  'Hesap Bilgileri',
  'Favori Ürünler',
  'Siparişlerim',
  'Adreslerim',
  'Çıkış'
]
</script>

<template>
  <div class="profile-sidebar">
    <ul>
      <li 
        v-for="menu in menuler" 
        :key="menu"
        :class="{ 'active': aktifSekme === menu }"
        @click="$emit('sekmeDegis', menu)"
      >
        {{ menu }}
      </li>
    </ul>
  </div>
</template>

<style scoped>
/* Menü Kutusu */
.profile-sidebar {
  width: 250px;
  border: 1px solid #000; /* Siyah İnce Çerçeve */
  background-color: white;
  padding: 20px; /* İç boşluk */
  height: fit-content;
}

ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

li {
  padding: 12px 0; /* Sadece dikey boşluk */
  color: #000; /* Yazı rengi siyah */
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: color 0.2s; /* Renk değişimi yumuşak olsun */
}

/* Üstüne gelince (Hover) Gri Olsun */
li:hover {
  color: #888; /* Gri renk */
}

/* Aktif Olan Menü (Seçili) */
li.active {
  color: #ccc; /* Daha açık gri (Görseldeki "Hesap Bilgileri" gibi) */
  font-weight: 600;
}
</style>