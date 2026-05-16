<script setup lang="ts">
import { computed, ref } from 'vue'
import citadelData from '../data/citadel.json'
import vallejoData from '../data/vallejo.json'

interface CitadelColor {
  id: number
  name: string
  hex: string
  rgb: string
}

interface VallejoColor {
  id: string
  name: string
  rgb: [number, number, number]
}

interface DisplayColor {
  id: string | number
  name: string
  hex: string
}

type PaletteSource = 'citadel' | 'vallejo'

const source = ref<PaletteSource>('citadel')
const citadelColors = citadelData.colors as CitadelColor[]
const vallejoColors = vallejoData as VallejoColor[]

const displayColors = computed<DisplayColor[]>(() => {
  if (source.value === 'vallejo') {
    return vallejoColors.map((color) => ({
      id: color.id,
      name: color.name,
      hex: rgbToHex(color.rgb),
    }))
  }

  return citadelColors.map((color) => ({
    id: color.id,
    name: color.name,
    hex: color.hex,
  }))
})

function rgbToHex(rgb: [number, number, number]) {
  return `#${rgb
    .map((value) => value.toString(16).padStart(2, '0'))
    .join('')}`
    .toUpperCase()
}
</script>

<template>
  <div class="container">
    <div class="toolbar">
      <label for="palette-select">Palette</label>
      <select id="palette-select" v-model="source">
        <option value="citadel">Citadel</option>
        <option value="vallejo">Vallejo</option>
      </select>
    </div>

    <div class="color-grid">
      <div v-for="color in displayColors" :key="color.id" class="color-item">
        <div class="color-box" :style="{ backgroundColor: color.hex }"></div>
        <div class="color-info">
          <strong>{{ color.name }}</strong>
          <span>{{ color.hex }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
.container {
  max-width: 1100px;
  margin: 32px auto;
  padding: 0 16px;
  font-family: Inter, system-ui, sans-serif;
}

.toolbar {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

.toolbar label {
  font-size: 14px;
  font-weight: 600;
  color: #334155;
}

.toolbar select {
  min-width: 160px;
  padding: 8px 10px;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  background: #fff;
  color: #0f172a;
}

.color-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 16px;
}

.color-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px;
  width: 250px;
  min-width: 250px;
  border-radius: 14px;
  background: #fff;
  border: 1px solid #e5e7eb;
  box-shadow: 0 1px 2px rgba(15, 23, 42, 0.04);
}

.color-box {
  width: 52px;
  height: 52px;
  border-radius: 12px;
  border: 1px solid #d1d5db;
  flex-shrink: 0;
}

.color-info strong {
  display: block;
  font-size: 14px;
  margin-bottom: 4px;
}

.color-info span {
  font-size: 13px;
  color: #475569;
}
</style>