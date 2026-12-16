<script setup>
import Timeline from './components/Timeline.vue'
</script>

<template>
  <main class="home">
    <h1>Survey Respondent Contact Explorer</h1>
    <Timeline />
  </main>
</template>

<style scoped>
.home {
  max-width: var(--container-max);
  margin: 0 auto;
  padding: var(--space-8) var(--space-4);
}

h1 {
  margin-bottom: var(--space-4);
}
</style>
