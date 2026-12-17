<script setup>
import logo from './assets/logo.png'
</script>

<template>
  <header class="header">
    <a href="/">
      <img :src="logo" alt="CORS – Comparative Research Center Sweden" class="logo" />
    </a>
    <div>
      <h1 class="title">Survey Respondent Contact Explorer</h1>
      <p class="subtitle">Unlocking insights into Swedish survey fieldwork</p>
    </div>
  </header>

  <main class="home">
    <RouterView />
  </main>
</template>

<style scoped>
.header {
  display: flex;
  align-items: center;
  gap: 28px;
  padding: 14px var(--space-8);
  border-bottom: 1px solid var(--color-border);
}

.logo {
  display: block;
  height: 39px;
  width: auto;
}

.title {
  font-family: var(--font-body);
  font-size: 20px;
  font-weight: 700;
  line-height: 1.2;
  color: #2b4a63;
}

.subtitle {
  margin-top: 2px;
  font-size: 14px;
  color: #677489;
}

.home {
  flex: 1;
  display: flex;
  min-height: 0;
}
</style>
