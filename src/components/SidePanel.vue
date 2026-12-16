<script setup>
const emit = defineEmits(['close'])
</script>

<template>
  <aside class="panel">
    <button class="close" @click="emit('close')">×</button>
    <span class="tag">SOM Survey 2023</span>
    <h2>SOM Institute National Survey</h2>
  </aside>
</template>

<style scoped>
.panel {
  position: fixed;
  top: var(--space-4);
  right: var(--space-4);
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

.tag {
  padding: 2px var(--space-2);
  font-size: var(--text-sm);
  background: color-mix(in srgb, var(--color-teal) 18%, white);
  border-radius: 4px;
}

h2 {
  margin-top: var(--space-2);
  font-weight: 400;
}
</style>
