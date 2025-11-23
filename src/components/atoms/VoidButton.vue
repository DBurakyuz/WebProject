<template>
  <button class="void-btn">
    <slot></slot> </button>
</template>

<style scoped>
.void-btn {
  width: 100%;
  background-color: #000;
  color: #fff;
  padding: 15px;
  border: none;
  font-size: 16px;
  font-weight: 600; /* Biraz kalın yazı */
  cursor: pointer;
  margin-top: 10px;
  transition: opacity 0.3s;
}

.void-btn:hover {
  opacity: 0.9; /* Üzerine gelince hafif açılma */
}
</style>