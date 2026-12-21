<script setup>
import { computed, ref } from 'vue'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { LineChart, ScatterChart } from 'echarts/charts'
import { GridComponent, DataZoomComponent } from 'echarts/components'
import VChart from 'vue-echarts'
import dotIcon from '@/assets/dot.svg'
import diamondIcon from '@/assets/diamond.svg'
import triangleIcon from '@/assets/triangle.svg'
import crossIcon from '@/assets/cross.svg'

use([CanvasRenderer, LineChart, ScatterChart, GridComponent, DataZoomComponent])

const props = defineProps({
  surveys: { type: Array, default: () => [] },
})

const emit = defineEmits(['select-event', 'select-survey'])

const MAX_DAY = 280
const DAY_TICKS = [1, ...Array.from({ length: MAX_DAY / 5 }, (_, i) => (i + 1) * 5)]

const GRID_TOP = 80
const GRID_BOTTOM = 40
const MIN_ROW_HEIGHT = 90

const LINE_COLOR = '#CFE3F7'
const markers = {
  invitation: { icon: dotIcon, size: [14, 14], color: '#36B58B' },
  mailing: { icon: diamondIcon, size: [14, 14], color: '#ED9200' },
  reminder: { icon: triangleIcon, size: [16, 14], color: '#4EA2E5' },
  fieldstop: { icon: crossIcon, size: [11, 11], color: '#CC00FF' },
}

const chart = ref(null)
const zoomRange = ref([1, MAX_DAY])

function onZoom() {
  const { start, end } = chart.value.getOption().dataZoom[0]
  const toDay = (percent) => Math.round(1 + (percent / 100) * (MAX_DAY - 1))
  zoomRange.value = [toDay(start), toDay(end)]
}

const option = computed(() => ({
  textStyle: { fontFamily: "'Source Sans 3', sans-serif" },
  grid: { top: GRID_TOP, left: 20, right: 40, bottom: GRID_BOTTOM },
  xAxis: ['top', 'bottom'].map((position) => ({
    type: 'value',
    position,
    min: 1,
    max: MAX_DAY,
    axisTick: { customValues: DAY_TICKS },
    axisLabel: {
      customValues: DAY_TICKS,
      formatter: (value) => (value === 1 ? 'Day 1' : value),
      hideOverlap: true,
      showMinLabel: true,
      fontSize: 10,
    },
  })),
  yAxis: {
    type: 'category',
    data: props.surveys.map((s) => s.id),
    inverse: true,
    show: false,
  },
  dataZoom: [
    {
      type: 'slider',
      xAxisIndex: [0, 1],
      top: 28,
      right: 40,
      width: 300,
      height: 14,
      showDetail: false,
      showDataShadow: false,
      moveHandleSize: 0,
      borderRadius: 7,
      borderColor: '#e5e7eb',
      fillerColor: 'rgba(63, 169, 245, 0.15)',
      handleIcon: 'circle',
      handleSize: '120%',
      handleStyle: { color: '#ffffff', borderColor: '#cbd5e1' },
    },
    { type: 'inside', xAxisIndex: [0, 1] },
  ],
  series: [
    ...props.surveys.map((s) => ({
      type: 'line',
      data: [
        [1, s.id],
        [s.fieldDays, s.id],
      ],
      symbol: 'none',
      silent: true,
      lineStyle: { color: LINE_COLOR, width: 4 },
    })),
    ...Object.entries(markers).map(([type, marker]) => ({
      type: 'scatter',
      z: 3,
      symbol: `image://${marker.icon}`,
      symbolSize: marker.size,
      itemStyle: { opacity: 1 },
      label: {
        show: true,
        position: 'bottom',
        align: 'left',
        formatter: (p) => p.data.label,
        color: marker.color,
        fontSize: 11,
      },
      data: props.surveys.flatMap((s) =>
        s.events
          .filter((e) => e.type === type)
          .map((e) => ({ id: e.id, label: e.label, value: [e.day, s.id] })),
      ),
    })),
  ],
}))

function onClick(params) {
  if (params.data?.id) emit('select-event', params.data.id)
}
</script>

<template>
  <div class="timeline">
    <div class="content" :style="{
      '--rows': surveys.length || 1,
      '--grid-top': `${GRID_TOP}px`,
      '--grid-bottom': `${GRID_BOTTOM}px`,
      '--min-row-height': `${MIN_ROW_HEIGHT}px`,
    }">
      <ul class="surveys">
        <li v-for="survey in surveys" :key="survey.id" class="survey">
          <span class="tag" :style="{ background: survey.color }">{{ survey.tag }}</span>
          <button class="info" :aria-label="`About ${survey.name}`" @click="emit('select-survey', survey.id)">
            i
          </button>
          <h3 class="name">{{ survey.name }}</h3>
          <p class="days">{{ survey.fieldDays }} field days</p>
        </li>
      </ul>

      <div class="chart">
        <div class="zoom-labels">
          <span>Day {{ zoomRange[0] }}</span>
          <span>Day {{ zoomRange[1] }}</span>
        </div>
        <VChart ref="chart" :option="option" autoresize @click="onClick" @datazoom="onZoom" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.timeline {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  scrollbar-width: none;
}

.content {
  --shade: rgb(245, 251, 255);
  display: flex;
  height: max(100%, var(--grid-top) + var(--grid-bottom) + var(--rows) * var(--min-row-height));
  background:
    linear-gradient(var(--shade), var(--shade)) top / 100% var(--grid-top) no-repeat,
    linear-gradient(var(--shade), var(--shade)) bottom / 100% var(--grid-bottom) no-repeat,
    linear-gradient(transparent 50%, var(--shade) 50%) 0 var(--grid-top) / 100% calc((100% - var(--grid-top) - var(--grid-bottom)) / var(--rows) * 2) repeat-y,
    var(--color-bg);
}

/* Survey list */
.surveys {
  display: flex;
  flex-direction: column;
  width: 310px;
  margin: 0;
  padding: var(--grid-top) 0 var(--grid-bottom) 20px;
  list-style: none;
}

.survey {
  flex: 1;
  display: grid;
  grid-template-columns: 1fr auto;
  align-content: center;
  align-items: center;
  row-gap: var(--space-1);
}

.tag {
  justify-self: start;
  padding: 2px var(--space-2);
  font-size: 13px;
  color: #1f3b57;
  background: #e3f5f1;
  border-radius: 4px;
}

.info {
  width: 16px;
  height: 16px;
  padding: 0;
  font-size: 11px;
  font-weight: 600;
  line-height: 14px;
  color: #888888;
  background: none;
  border: 1px solid currentColor;
  border-radius: 50%;
  cursor: pointer;
}

.info:hover {
  color: var(--color-primary);
}

.name {
  grid-column: 1 / -1;
  margin: var(--space-1) 0 0;
  font-size: 13px;
  font-weight: 400;
  color: #222222;
}

.days {
  grid-column: 1 / -1;
  margin: 0;
  font-size: 12px;
}

/* Chart */
.chart {
  position: relative;
  flex: 1;
  display: flex;
  min-width: 0;
}

.zoom-labels {
  position: absolute;
  top: 8px;
  right: 40px;
  z-index: 1;
  display: flex;
  justify-content: space-between;
  width: 300px;
  font-size: 11px;
  font-weight: 600;
  color: #1f3b57;
  pointer-events: none;
}
</style>
