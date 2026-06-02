<script setup lang="ts" vapor>
import { reactive, ref, nextTick } from 'vue'

type Cell = { id: number; red: boolean }
const rows = reactive<Cell[]>(
  Array.from({ length: 10000 }, (_, i) => ({ id: i + 1, red: false })),
)
const lastMs = ref<number | null>(null)

async function measure(fn: () => void) {
  const start = performance.now()
  fn()
  await nextTick()
  lastMs.value = performance.now() - start
}

const updateOne = () => measure(() => {
  rows[952].red = !rows[952].red
})
</script>

<template>
  <div class="app">
    <p>
      <span id="version">Vue 3.6 Vapor Mode</span>
      <button id="updateOne" type="button" @click="updateOne">Go</button>
      <strong id="result">{{ lastMs === null ? '' : lastMs.toFixed(2) + ' ms' }}</strong>
    </p>
    <div class="grid">
      <div v-for="row in rows" :key="row.id" :data-id="row.id" class="cell" :class="{ red: row.red }"></div>
    </div>
  </div>
</template>

<style scoped>
.app {
  font-family: monospace;
}
.app button {
  font-family: monospace;
}
#version {
  margin-right: 1rem;
}
#result {
  margin-left: 1rem;
}
.grid {
  display: grid;
  grid-template-columns: repeat(150, 1fr);
  gap: 1px;
  background: white;
  font-size: 5px;
  line-height: 1;
}
.cell {
  aspect-ratio: 1;
  background: #ead9a2;
  text-align: center;
}
.cell.red {
  background: red;
}
</style>
