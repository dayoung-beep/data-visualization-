<script setup>
import artworks from '../data/artndesign.json'
import { computed } from 'vue'

import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
  Filler,
} from 'chart.js'

import { Line } from 'vue-chartjs'

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
  Filler
)

const props = defineProps({
  startYear: Number,
  endYear: Number,
})

const chartData = computed(() => {
  const decadeCounts = {}

  artworks
    .filter(item =>
      item.creation_year >= props.startYear &&
      item.creation_year <= props.endYear
    )
    .forEach(item => {
      const decade = Math.floor(item.creation_year / 10) * 10
      decadeCounts[decade] = (decadeCounts[decade] || 0) + 1
    })

  const sorted = Object.entries(decadeCounts).sort((a,b) => a[0] - b[0])

  return {
    labels: sorted.map(i => i[0]),
    datasets: [
      {
        label: '작품 수',
        data: sorted.map(i => i[1]),

        borderColor: 'rgba(80, 100, 130, 0.9)',
        backgroundColor: 'rgba(80, 100, 130, 0.12)',
        fill: true,
        tension: 0.4,
      },
    ],
  }
}) 

</script>

<template>
  <h4>연도별 작품 분포</h4>
  <Line :data="chartData" />
</template>

<style>
h4 {
  color: #1a1a1a;
  font-family: 'DM Sans', sans-serif;
  font-weight: 700;
  font-size: 15px;
  text-align: center;
  margin-bottom: 12px;
}
</style>