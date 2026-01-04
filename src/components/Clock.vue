<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const time = ref('')
let timer

const tick = new Audio('/sounds/tick.mp3')
tick.volume = 0.25

const update = () => {
  const now = new Date()
  time.value = now.toLocaleTimeString('uz-UZ', {
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit',
    timeZone: 'Asia/Tashkent'
  })
  tick.currentTime = 0
  tick.play()
}

onMounted(() => {
  update()
  timer = setInterval(update, 1000)
})

onUnmounted(() => clearInterval(timer))
</script>

<template>
  <div class="card">
    <h2>🕰 Toshkent vaqti</h2>
    <div class="time">{{ time }}</div>
  </div>
</template>

<style scoped>
.time {
  font-size: 52px;
  letter-spacing: 3px;
}
</style>
