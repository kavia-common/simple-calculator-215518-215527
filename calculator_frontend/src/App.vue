<script setup lang="ts">
import CalculatorApp from './components/CalculatorApp.vue'
</script>

<template>
  <div class="app-shell">
    <CalculatorApp />
  </div>
</template>

<style scoped>
.app-shell {
  min-height: 100vh;
  display: grid;
  place-items: center;
  background: linear-gradient(135deg, rgba(37,99,235,0.08), #f9fafb 60%);
  padding: 2rem 1rem;
}
</style>
