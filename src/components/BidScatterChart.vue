<script setup>
import artworks from '../data/artndesign.json'

import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  PointElement,
  LinearScale,
} from 'chart.js'

import { Scatter } from 'vue-chartjs'

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  PointElement,
  LinearScale
)

const chartData = {
  datasets: [
    {
      label: '작품',

      data: artworks.map(item => ({
        x: item.estimated_value_krw,
        y: item.auction_bids,
      })),

    backgroundColor: artworks.map(item => {
  const ratio = item.auction_bids / 100

  const colors = [
    [235, 100, 120], // 핑크
    [150, 110, 210], // 퍼플
    [200, 100, 60],  // 번트오렌지
  ]

  let r, g, b

  if (ratio < 0.5) {
    const t = ratio * 2

    r = colors[0][0] + (colors[1][0] - colors[0][0]) * t
    g = colors[0][1] + (colors[1][1] - colors[0][1]) * t
    b = colors[0][2] + (colors[1][2] - colors[0][2]) * t
  } else {
    const t = (ratio - 0.5) * 2

    r = colors[1][0] + (colors[2][0] - colors[1][0]) * t
    g = colors[1][1] + (colors[2][1] - colors[1][1]) * t
    b = colors[1][2] + (colors[2][2] - colors[1][2]) * t
  }

  return `rgba(${Math.round(r)}, ${Math.round(g)}, ${Math.round(b)}, 0.55)`
}),

pointRadius: artworks.map(item =>
  1.5 + item.auction_bids / 40
),

borderColor: 'rgba(209, 175, 175, 0.7)', // 아주 옅은 테두리
borderWidth: 0.2,
    },
  ],
}

const chartOptions = {
  responsive: true,
  scales: {
    x: {
      title: {
        display: true,
        text: '예상가',
      },
    },
    y: {
      title: {
        display: true,
        text: '입찰 수',
      },
    },
  },
}


</script>

<template>
  <h4>예상가와 입찰 수의 관계</h4>

  <Scatter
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