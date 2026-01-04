<script setup>
import { ref, onMounted } from 'vue'
const temp = ref(null)

onMounted(async () => {
  const r = await fetch(
    'https://api.open-meteo.com/v1/forecast?latitude=41.31&longitude=69.28&current_weather=true'
  )
  const d = await r.json()
  temp.value = d.current_weather.temperature
})
</script>

<template>
  <div class="card">
    <h2>🌤 Toshkent ob-havosi</h2>
    <p v-if="temp !== null">{{ temp }}°C</p>
  </div>
</template>
