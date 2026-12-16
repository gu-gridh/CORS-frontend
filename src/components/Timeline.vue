<script setup>
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { ScatterChart } from 'echarts/charts'
import { GridComponent } from 'echarts/components'
import VChart from 'vue-echarts'

use([CanvasRenderer, ScatterChart, GridComponent])

const option = {
  xAxis: { type: 'value', name: 'Day', min: 1, max: 100 },
  yAxis: { type: 'category' },
  series: [{ type: 'scatter', data: [] }],
}
</script>

<template>
  <VChart class="timeline" :option="option" autoresize />
</template>

<style scoped>
.timeline {
  height: 300px;
}
</style>
