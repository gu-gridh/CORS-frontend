<script setup>
import Timeline from './components/Timeline.vue'
import logo from './assets/logo.png'
</script>

<template>
  <header class="header">
    <a href="/">
      <img :src="logo" alt="CORS – Comparative Research Center Sweden" class="logo" />
    </a>
    Survey Respondent Contact Explorer
  </header>

  <main class="home">
    <Timeline />
  </main>
</template>

<style scoped>
.header {
  padding: var(--space-4);
  border-bottom: 1px solid var(--color-border);
}

.logo {
  display: block;
  height: 48px;
  width: auto;
}

.home {
  max-width: var(--container-max);
  margin: 0 auto;
  padding: var(--space-8) var(--space-4);
}

h1 {
  margin-bottom: var(--space-4);
}
</style>
