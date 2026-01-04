<script setup>
import Clock from './components/Clock.vue'
import DateNow from './components/DateNow.vue'
import Weather from './components/Weather.vue'
import Currency from './components/Currency.vue'
import './styles/theme.css'
</script>

<template>
  <main class="layout">
    <SoundToggle />
    <Clock />
    <DateNow />
    <Weather />
    <Currency />
  </main>
</template>

<style scoped>
.layout {
  min-height: 100vh;
  display: grid;
  gap: 24px;
  place-content: center;
  max-width: 420px;
  margin: auto;
}
</style>
