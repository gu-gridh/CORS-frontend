<script setup>
defineProps({
  x: { type: Number, required: true },
  y: { type: Number, required: true },
  title: { type: String, default: '' },
  detail: { type: String, default: '' },
})
</script>

<template>
  <div class="tooltip" :style="{ left: `${x}px`, top: `${y}px` }">
    <strong class="title">{{ title }}</strong>
    <span class="detail">{{ detail }}</span>
  </div>
</template>

<style scoped>
.tooltip {
  position: absolute;
  z-index: 2;
  padding: 6px 10px;
  white-space: nowrap;
  background: #ffffff;
  border-radius: 8px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
  transform: translate(-50%, calc(-100% - 20px));
  pointer-events: none;
}

.tooltip::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 50%;
  width: 10px;
  height: 10px;
  background: #ffffff;
  box-shadow: 3px 3px 6px rgba(0, 0, 0, 0.06);
  transform: translateX(-50%) rotate(45deg);
}

.title,
.detail {
  display: block;
  line-height: 1.2;
}

.title {
  font-size: 13px;
  color: #222222;
}

.detail {
  font-size: 11px;
  color: #666666;
}
</style>
