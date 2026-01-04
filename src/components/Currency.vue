<script setup>
import { ref, onMounted } from 'vue'
const usd = ref(null)

onMounted(async () => {
  const r = await fetch('https://cbu.uz/oz/arkhiv-kursov-valyut/json/')
  const d = await r.json()
  usd.value = d.find(i => i.Ccy === 'USD').Rate
})
</script>

<template>
  <div class="card">
    <h2>💵 Dollar kursi</h2>
    <div class="rate">{{ usd }} UZS</div>
  </div>
</template>

<style scoped>
.rate {
  font-size: 32px;
}
</style>
