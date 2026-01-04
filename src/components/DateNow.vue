<script setup>
import { ref, onMounted } from 'vue'

const dateText = ref('')

onMounted(() => {
  const d = new Date()

  const day = d.getDate()                // 4
  const month = String(d.getMonth() + 1).padStart(2, '0') // 01
  const year = d.getFullYear()           // 2026

  const weekDays = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat']
  const weekDay = weekDays[d.getDay()]   // Sun

  dateText.value = `${day}.${month}.${year}. ${weekDay}`
})
</script>

<template>
  <div class="card">
    <h2>📅 Sana</h2>
    <p class="date">{{ dateText }}</p>
  </div>
</template>

<style scoped>
.date {
  font-size: 20px;
  letter-spacing: 1px;
  opacity: 0.9;
}
</style>
