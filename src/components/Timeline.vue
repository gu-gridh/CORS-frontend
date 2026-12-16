<script setup>
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { ScatterChart } from 'echarts/charts'
import { GridComponent, DataZoomComponent } from 'echarts/components'
import VChart from 'vue-echarts'

use([CanvasRenderer, ScatterChart, GridComponent, DataZoomComponent])

const emit = defineEmits(['select'])

const option = {
  grid: { top: 60, left: 100, right: 40, bottom: 40 },
  xAxis: {
    type: 'value',
    min: 0,
    max: 280,
    interval: 5,
    axisLabel: {
      formatter: (value) => Math.round(value),
      hideOverlap: true,
      showMaxLabel: true,
      fontSize: 10,
    },
  },
  yAxis: { type: 'category', data: ['ESS 2024', 'ISSP 2024', 'SOM 2023'], inverse: true },
  dataZoom: [
    {
      type: 'slider',
      top: 10,
      right: 40,
      width: 300,
      height: 14,
      showDataShadow: false,
      moveHandleSize: 0,
      borderRadius: 7,
      borderColor: '#e5e7eb',
      fillerColor: 'rgba(63, 169, 245, 0.15)',
      handleIcon: 'circle',
      handleSize: '120%',
      handleStyle: { color: '#ffffff', borderColor: '#cbd5e1' },
      labelFormatter: (value) => `Day ${Math.round(value)}`,
    },
    { type: 'inside' },
  ],
  series: [
    {
      type: 'scatter',
      symbolSize: 14,
      itemStyle: { color: '#3FA9F5' },
      //TEMP
      data: [
        { id: 'ess-1', value: [1, 'ESS 2024'] },
        { id: 'ess-2', value: [30, 'ESS 2024'] },
        { id: 'ess-3', value: [75, 'ESS 2024'] },
        { id: 'ess-4', value: [120, 'ESS 2024'] },
        { id: 'ess-5', value: [170, 'ESS 2024'] },
        { id: 'ess-6', value: [220, 'ESS 2024'] },
        { id: 'ess-7', value: [276, 'ESS 2024'] },
        { id: 'issp-1', value: [1, 'ISSP 2024'] },
        { id: 'issp-2', value: [15, 'ISSP 2024'] },
        { id: 'issp-3', value: [40, 'ISSP 2024'] },
        { id: 'issp-4', value: [90, 'ISSP 2024'] },
        { id: 'issp-5', value: [140, 'ISSP 2024'] },
        { id: 'issp-6', value: [200, 'ISSP 2024'] },
        { id: 'issp-7', value: [250, 'ISSP 2024'] },
        { id: 'issp-8', value: [280, 'ISSP 2024'] },
        { id: 'som-1', value: [1, 'SOM 2023'] },
        { id: 'som-2', value: [25, 'SOM 2023'] },
        { id: 'som-3', value: [60, 'SOM 2023'] },
        { id: 'som-4', value: [110, 'SOM 2023'] },
        { id: 'som-5', value: [160, 'SOM 2023'] },
        { id: 'som-6', value: [190, 'SOM 2023'] },
        { id: 'som-7', value: [235, 'SOM 2023'] },
        { id: 'som-8', value: [270, 'SOM 2023'] },
      ],
    },
  ],
}

function onClick(params) {
  emit('select', params.data.id)
}
</script>

<template>
  <VChart class="timeline" :option="option" autoresize @click="onClick" />
</template>

<style scoped>
.timeline {
  flex: 1;
}
</style>
