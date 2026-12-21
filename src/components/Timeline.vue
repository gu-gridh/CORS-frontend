<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { LineChart, ScatterChart } from 'echarts/charts'
import { GridComponent, DataZoomComponent } from 'echarts/components'
import VChart from 'vue-echarts'
import Tooltip from './Tooltip.vue'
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
const GRID_LEFT = 20
const GRID_RIGHT = 40
const MIN_ROW_HEIGHT = 90
const LINE_TOP = 28
const LANE_HEIGHT = 34
const LABEL_FONT = '11px "Source Sans 3"'
const LABEL_GAP = 10

const LINE_COLOR = '#CFE3F7'
const markers = {
  invitation: { icon: dotIcon, size: [14, 14], color: '#36B58B' },
  mailing: { icon: diamondIcon, size: [14, 14], color: '#ED9200' },
  reminder: { icon: triangleIcon, size: [16, 14], color: '#4EA2E5' },
  fieldstop: { icon: crossIcon, size: [11, 11], color: '#CC00FF' },
}

const chart = ref(null)
const zoom = ref([0, 100])

const zoomRange = computed(() => zoom.value.map((p) => Math.round(1 + (p / 100) * (MAX_DAY - 1))))

function onZoom() {
  const { start, end } = chart.value.getOption().dataZoom[0]
  zoom.value = [start, end]
  hovered.value = null
}

const hovered = ref(null)

function onMouseOver(params) {
  if (!params.data?.id) return
  const [x, y] = chart.value.convertToPixel({ gridIndex: 0 }, params.value)
  hovered.value = { x, y }
}

const timelineBox = ref(null)
const chartBox = ref(null)
const size = ref({ width: 0, viewHeight: 0 })
let observer
onMounted(() => {
  observer = new ResizeObserver(() => {
    size.value = {
      width: chartBox.value.clientWidth,
      viewHeight: timelineBox.value.clientHeight,
    }
  })
  observer.observe(timelineBox.value)
  observer.observe(chartBox.value)
})
onBeforeUnmount(() => observer.disconnect())

const measure = document.createElement('canvas').getContext('2d')
measure.font = LABEL_FONT
const labelWidth = (text) => measure.measureText(text).width

function assignLanes([first, last]) {
  const pxPerDay = (size.value.width - GRID_LEFT - GRID_RIGHT) / (last - first)
  const result = {}
  for (const s of props.surveys) {
    const laneEnds = []
    const visible = s.events.filter((e) => e.day >= first && e.day <= last)
    for (const e of visible.sort((a, b) => a.day - b.day)) {
      const x = e.day * pxPerDay - 8
      let lane = laneEnds.findIndex((end) => end <= x)
      if (lane === -1) lane = laneEnds.length
      laneEnds[lane] = x + 8 + labelWidth(e.label) + LABEL_GAP
      result[e.id] = lane
    }
  }
  return result
}

const lanes = computed(() => assignLanes(zoomRange.value))

const sum = (list) => list.reduce((a, b) => a + b, 0)

const rowHeights = computed(() => {
  const natural = props.surveys.map((s) => {
    const maxLane = Math.max(0, ...s.events.map((e) => lanes.value[e.id] ?? 0))
    return Math.max(MIN_ROW_HEIGHT, LINE_TOP + maxLane * LANE_HEIGHT + 40)
  })
  const spare = size.value.viewHeight - GRID_TOP - GRID_BOTTOM - sum(natural)
  return natural.map((h) => h + Math.max(0, spare) / (natural.length || 1))
})

const rowsHeight = computed(() => sum(rowHeights.value))

const rowY = (row, px) => sum(rowHeights.value.slice(0, row)) + px

const option = computed(() => ({
  textStyle: { fontFamily: "'Source Sans 3', sans-serif" },
  animationDurationUpdate: 0,
  grid: { top: GRID_TOP, left: GRID_LEFT, right: GRID_RIGHT, bottom: GRID_BOTTOM },
  xAxis: ['top', 'bottom'].map((position) => ({
    type: 'value',
    position,
    min: 1,
    max: MAX_DAY,
    axisLine: { show: false },
    axisTick: { show: false },
    axisLabel: {
      customValues: DAY_TICKS,
      formatter: (value) => (value === 1 ? 'Day 1' : value),
      hideOverlap: true,
      showMinLabel: true,
      fontSize: 10,
    },
  })),
  yAxis: { type: 'value', min: 0, max: rowsHeight.value, inverse: true, show: false },
  dataZoom: [
    {
      type: 'slider',
      xAxisIndex: [0, 1],
      filterMode: 'none',
      start: zoom.value[0],
      end: zoom.value[1],
      top: 28,
      right: GRID_RIGHT,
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
    {
      type: 'inside',
      xAxisIndex: [0, 1],
      filterMode: 'none',
      start: zoom.value[0],
      end: zoom.value[1],
    },
  ],
  series: [
    ...props.surveys.map((s, row) => ({
      type: 'line',
      data: [
        [1, rowY(row, LINE_TOP)],
        [s.fieldDays, rowY(row, LINE_TOP)],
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
      emphasis: { scale: 1.2 },
      stateAnimation: { duration: 250, easing: 'backOut' },
      label: {
        show: true,
        position: 'bottom',
        align: 'left',
        formatter: (p) => p.data.label,
        color: marker.color,
        fontSize: 11,
      },
      data: props.surveys.flatMap((s, row) =>
        s.events
          .filter((e) => e.type === type)
          .map((e) => ({
            id: e.id,
            label: e.label,
            value: [e.day, rowY(row, LINE_TOP + (lanes.value[e.id] ?? 0) * LANE_HEIGHT)],
          })),
      ),
    })),
  ],
}))

function onClick(params) {
  if (params.data?.id) emit('select-event', params.data.id)
}
</script>

<template>
  <div ref="timelineBox" class="timeline">
    <div class="content" :style="{
      '--grid-top': `${GRID_TOP}px`,
      '--grid-bottom': `${GRID_BOTTOM}px`,
      '--grid-right': `${GRID_RIGHT}px`,
      '--rows-height': `${rowsHeight}px`,
    }">
      <div class="row-backgrounds">
        <div v-for="(height, i) in rowHeights" :key="i" :style="{ height: `${height}px` }" />
      </div>

      <ul class="surveys">
        <li v-for="(survey, i) in surveys" :key="survey.id" class="survey" :style="{ height: `${rowHeights[i]}px` }">
          <span class="tag" :style="{ background: survey.color }">{{ survey.tag }}</span>
          <button class="info" :aria-label="`About ${survey.name}`" @click="emit('select-survey', survey.id)">
            i
          </button>
          <h3 class="name">{{ survey.name }}</h3>
          <p class="days">{{ survey.fieldDays }} field days</p>
        </li>
      </ul>

      <div ref="chartBox" class="chart">
        <div class="zoom-labels">
          <span>Day {{ zoomRange[0] }}</span>
          <span>Day {{ zoomRange[1] }}</span>
        </div>
        <VChart v-if="size.width" ref="chart" :option="option" autoresize @click="onClick" @datazoom="onZoom"
          @mouseover="onMouseOver" @mouseout="hovered = null" />
        <!-- Hardcoded text for every marker -->
        <Tooltip v-if="hovered" :x="hovered.x" :y="hovered.y" title="Notification card"
          detail="Day 1 · 2023.09.11 · Invitation · Postal" />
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
  --frame: #3fa9f514;
  --row-alt: #ffffff8c;
  position: relative;
  display: flex;
  height: calc(var(--grid-top) + var(--rows-height) + var(--grid-bottom));
  padding: 0 24px;
  background: var(--frame);
}

.row-backgrounds {
  position: absolute;
  top: var(--grid-top);
  right: 24px;
  left: 24px;
}

.row-backgrounds>div {
  background: var(--color-bg);
}

.row-backgrounds>div:nth-child(even) {
  background: var(--row-alt);
}

/* Survey list */
.surveys {
  position: relative;
  display: flex;
  flex-direction: column;
  width: 310px;
  margin: 0;
  padding: var(--grid-top) 0 var(--grid-bottom) 20px;
  list-style: none;
}

.survey {
  display: grid;
  /* animate left side so it doesn't feel so jerky */
  transition: height 250ms ease-out;
  grid-template-columns: 1fr auto;
  align-content: start;
  align-items: center;
  padding-top: 16px;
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
  right: var(--grid-right);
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
