<script setup>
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
    <RouterView />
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
  flex: 1;
  display: flex;
  min-height: 0;
}
</style>
