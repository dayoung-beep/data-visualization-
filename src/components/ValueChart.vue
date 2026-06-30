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

const styleValues = {}

artworks.forEach(item => {
  if (!styleValues[item.style]) {
    styleValues[item.style] = {
      total: 0,
      count: 0,
    }
  }

  styleValues[item.style].total += item.estimated_value_krw
  styleValues[item.style].count += 1
})

const averageValues = Object.entries(styleValues)
  .map(([style, data]) => ({
    style,
    average: data.total / data.count,
  }))
  .sort((a, b) => b.average - a.average)
  .slice(0, 10)


import { computed } from 'vue'

const chartData = computed(() => ({
  labels: averageValues.map(item => item.style),

  datasets: [
    {
      label: '평균 예상가',

      data: averageValues.map(item => item.average),

      backgroundColor: (context) => {
        const value = context.raw

        const threshold = 15000000

        const chart = context.chart
        const { ctx, chartArea } = chart

        if (value < threshold) {
          return 'rgba(180, 160, 220, 0.7)'
        }

        if (!chartArea) return 'rgba(180, 160, 220, 0.7)'

        const gradient = ctx.createLinearGradient(
          chartArea.left,
          0,
          chartArea.right,
          0
        )

        gradient.addColorStop(0, 'rgba(180, 160, 220, 0.7)')
        gradient.addColorStop(1, 'rgba(235, 100, 120, 0.85)')

        return gradient
      },

      borderColor: 'rgba(209, 175, 175, 1)',
      borderWidth: 0.5,
    }
  ],
}))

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
  <h4>양식별 평균 예상가 TOP 10</h4>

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