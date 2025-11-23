<script setup>
defineProps(['isOpen'])
const emit = defineEmits(['close'])
</script>

<template>
  <div v-if="isOpen" class="modal-overlay" @click.self="emit('close')">
    <div class="modal-content">
      <button class="close-btn" @click="emit('close')">✕</button>
      
      <h3>BEDEN TABLOSU</h3>
      <p class="desc">Ölçüler CM cinsindendir.</p>

      <table class="size-table">
        <thead>
          <tr>
            <th>BEDEN</th>
            <th>GÖĞÜS</th>
            <th>BEL</th>
            <th>BASEN</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>XS</td><td>84-88</td><td>66-70</td><td>90-94</td></tr>
          <tr><td>S</td><td>88-92</td><td>70-74</td><td>94-98</td></tr>
          <tr><td>M</td><td>92-96</td><td>74-78</td><td>98-102</td></tr>
          <tr><td>L</td><td>96-100</td><td>78-82</td><td>102-106</td></tr>
          <tr><td>XL</td><td>100-104</td><td>82-86</td><td>106-110</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<style scoped>
.modal-overlay {
  position: fixed; top: 0; left: 0; width: 100vw; height: 100vh;
  background: rgba(0,0,0,0.6); z-index: 2000;
  display: flex; align-items: center; justify-content: center;
}

.modal-content {
  background: white; padding: 40px; width: 90%; max-width: 500px;
  position: relative; text-align: center;
}

.close-btn {
  position: absolute; top: 15px; right: 15px; background: none; border: none; font-size: 20px; cursor: pointer;
}

h3 { font-weight: 800; margin-bottom: 5px; letter-spacing: 1px; }
.desc { font-size: 12px; color: #666; margin-bottom: 20px; }

.size-table { width: 100%; border-collapse: collapse; font-size: 13px; }
.size-table th { background: #f5f5f5; padding: 10px; font-weight: 700; }
.size-table td { border-bottom: 1px solid #eee; padding: 10px; }
</style>