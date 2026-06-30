<script setup>
import artworks from '../data/artndesign.json'

import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale,
} from 'chart.js'

import { Bar } from 'vue-chartjs'

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale
)

const styleCounts = {}

artworks.forEach(item => {
  styleCounts[item.style] =
    (styleCounts[item.style] || 0) + 1
})

const sortedStyles = Object.entries(styleCounts)
  .sort((a, b) => b[1] - a[1])
  .slice(0, 10)

const colors = [
  'rgba(225, 245, 230, 0.8)', // 민트
  'rgba(255, 248, 220, 0.8)', // 크림
  'rgba(255, 218, 185, 0.8)', // 살구
]

const chartData = {
  labels: sortedStyles.map(item => item[0]),
  datasets: [
    {
      label: '작품 수',
      data: sortedStyles.map(i => i[1]),

      backgroundColor: sortedStyles.map((_, i) => {
        const palette = [
          'rgba(235, 100, 120, 0.7)',   // 핑크
          'rgba(80, 100, 130, 0.7)',    // 슬레이트블루
          'rgba(200, 100, 60, 0.7)',    // 번트오렌지
          'rgba(210, 190, 165, 0.8)',   // 베이지
          'rgba(150, 110, 210, 0.7)',   // 퍼플
          'rgba(235, 100, 120, 0.5)',
          'rgba(80, 100, 130, 0.5)',
          'rgba(200, 100, 60, 0.5)',
          'rgba(210, 190, 165, 0.6)',
          'rgba(150, 110, 210, 0.5)',
        ]
        return palette[i % palette.length]
      }),
      borderColor: 'rgba(255,255,255,0.4)',
      borderWidth: 1,
    },
  ],
}

const chartOptions = {
  responsive: true,
  indexAxis: 'y',
  datasets: {
    bar: {
      barThickness: 14,
    }
  }
}
</script>

<template>
  <h4>양식별 작품 수</h4>

  <Bar
    :data="chartData"
    :options="chartOptions"
  />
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