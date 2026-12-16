<script setup>
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { ScatterChart } from 'echarts/charts'
import { GridComponent } from 'echarts/components'
import VChart from 'vue-echarts'

use([CanvasRenderer, ScatterChart, GridComponent])

const emit = defineEmits(['select'])

const option = {
  xAxis: { type: 'value', name: 'Day', min: 1, max: 100 },
  yAxis: { type: 'category', data: ['ESS 2024'] },
  series: [
    {
      type: 'scatter',
      symbolSize: 14,
      itemStyle: { color: '#3FA9F5' },
      data: [{ id: 'invitation', value: [10, 'ESS 2024'] }],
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
  height: 300px;
}
</style>
