<script setup>
import { ref } from 'vue'
defineProps(['item'])
const showSizes = ref(false)
</script>

<template>
  <div class="interest-card" @mouseleave="showSizes = false">
    <div class="img-container">
      <img :src="item.image" :alt="item.title" loading="lazy" />
      <button class="plus-btn" @click="showSizes = !showSizes">{{ showSizes ? '✕' : '＋' }}</button>
      <transition name="slide-up">
        <div v-if="showSizes" class="size-overlay">
          <span v-for="size in item.sizes" :key="size" class="size-opt">{{ size }}</span>
        </div>
      </transition>
    </div>
    <div class="info">
      <h3 class="title">{{ item.title }}</h3>
      <div class="price"><span v-if="item.oldPrice" class="old">{{ item.oldPrice }} ₺</span> <span>{{ item.price }} ₺</span></div>
      <div class="colors"><div v-for="c in item.colors" :key="c" class="dot" :style="{background: c}"></div></div>
    </div>
  </div>
</template>

<style scoped>
.interest-card { width: 100%; cursor: pointer; font-family: sans-serif; }
.img-container { position: relative; height: 450px; overflow: hidden; margin-bottom: 10px; }
.img-container img { width: 100%; height: 100%; object-fit: cover; }
.plus-btn { position: absolute; bottom: 10px; right: 10px; width: 30px; height: 30px; border-radius: 50%; border: none; background: white; cursor: pointer; z-index: 2; }
.size-overlay { position: absolute; bottom: 0; left: 0; width: 100%; background: rgba(255,255,255,0.95); padding: 10px; display: flex; justify-content: center; gap: 10px; z-index: 1; }
.size-opt { font-size: 12px; font-weight: 500; cursor: pointer; }
.slide-up-enter-active, .slide-up-leave-active { transition: transform 0.3s; }
.slide-up-enter-from, .slide-up-leave-to { transform: translateY(100%); }
.title { font-size: 12px; margin: 0 0 5px; font-weight: 400; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.price { font-size: 13px; font-weight: 500; }
.old { text-decoration: line-through; color: #999; font-weight: 400; margin-right: 5px; }
.colors { display: flex; gap: 5px; margin-top: 5px; }
.dot { width: 12px; height: 12px; border-radius: 50%; border: 1px solid #ddd; }
</style>