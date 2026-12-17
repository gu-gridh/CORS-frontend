<script setup>
const emit = defineEmits(['close'])
</script>

<template>
  <aside class="panel">
    <button class="close" aria-label="Close" @click="emit('close')">×</button>
    <slot />
  </aside>
</template>

<style scoped>
.panel {
  position: fixed;
  top: var(--space-4);
  right: var(--space-4);
  z-index: 10;
  width: 440px;
  padding: var(--space-4);
  background: var(--color-bg);
  border-radius: 12px;
  box-shadow: 0 12px 32px rgb(0 0 0 / 0.12);
}

.close {
  position: absolute;
  top: var(--space-2);
  right: var(--space-2);
  border: none;
  background: none;
  font-size: var(--text-lg);
  cursor: pointer;
}
</style>
