<script setup>
import artworks from '../data/artndesign.json'
import StyleChart from '../components/StyleChart.vue'
import YearChart from '@/components/YearChart.vue'
import ValueChart from '@/components/ValueChart.vue'
import BidScatterChart from '@/components/BidScatterChart.vue'
import { ref } from 'vue'

const startYear = ref(1800)
const endYear = ref(2025)

const styleCounts = {}

artworks.forEach(item => {
  styleCounts[item.style] =
    (styleCounts[item.style] || 0) + 1
})

console.log(styleCounts)



</script>

<template>
  <h2>Art & Design Dashboard</h2>

  <div class="filter-box">
  <label>시작 연도</label>
  <input v-model.number="startYear" type="number">

  <label>종료 연도</label>
  <input v-model.number="endYear" type="number">
  </div>

  <div class="dashboard">
    <div class="card">
      <StyleChart />
    </div>

    <div class="card">
      <YearChart
        :startYear="startYear"
        :endYear="endYear"
      />
    </div>

    <div class="card">
      <ValueChart />
    </div>

    <div class="card">
      <BidScatterChart />
    </div>
  </div>
</template>

<style>
h2 {
  text-align: center;
  color: #2a2a2a;
  font-family: 'DM Sans', sans-serif;
  font-weight: 700;
  font-size: 42px;
  letter-spacing: -0.03em;
  line-height: 1.5;
  overflow: visible;
  margin-bottom: 20px;
}

.subtitle {
  text-align: center;
  color: #9e8e8e;
  font-size: 13px;
  font-family: 'DM Sans', sans-serif;
  margin-bottom: 24px;
}

.dashboard {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.card {
  background: rgba(255, 255, 255, 0.55);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255,255,255,0.6);
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.06);
}

.filter-box {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 12px;
  margin-bottom: 24px;
  color: #7a6a6a;
  font-family: 'DM Sans', sans-serif;
  font-size: 13px;
}

.filter-box input {
  width: 100px;
  text-align: center;
  border: 1px solid #e0d5cc;
  border-radius: 8px;
  padding: 6px 10px;
  outline: none;
  font-family: 'DM Sans', sans-serif;
  font-size: 13px;
  background: #faf8f6;
  color: #4a3f3f;
  transition: border-color 0.2s;
}

.filter-box input:focus {
  border-color: #c9b8a4;
}
</style>