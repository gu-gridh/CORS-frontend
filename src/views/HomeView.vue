<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import Timeline from '../components/Timeline.vue'
import SidePanel from '../components/SidePanel.vue'
import { surveys } from '../data/mockSurveys.js'

const route = useRoute()
const router = useRouter()

const selectedSurvey = computed(() => surveys.find((s) => s.id === route.query.survey))

const selectedEvent = computed(() => {
  for (const survey of surveys) {
    const event = survey.events.find((e) => e.id === route.query.event)
    if (event) return { ...event, survey }
  }
  return null
})

function openSurvey(id) {
  router.push({ query: { survey: id } })
}

function openEvent(id) {
  router.push({ query: { event: id } })
}

function closePanel() {
  router.push({ query: {} })
}
</script>

<template>
  <Timeline :surveys="surveys" @select-survey="openSurvey" @select-event="openEvent" />

  <SidePanel v-if="selectedSurvey" @close="closePanel">
    <span class="tag" :style="{ background: selectedSurvey.color }">{{ selectedSurvey.tag }}</span>
    <h2>{{ selectedSurvey.name }}</h2>
    <p>{{ selectedSurvey.fieldDays }} field days</p>
  </SidePanel>

  <SidePanel v-else-if="selectedEvent" @close="closePanel">
    <span class="tag" :style="{ background: selectedEvent.survey.color }">
      {{ selectedEvent.survey.tag }}
    </span>
    <h2>{{ selectedEvent.label }}</h2>
    <p>Day {{ selectedEvent.day }}</p>
  </SidePanel>
</template>

<style scoped>
.tag {
  padding: 2px var(--space-2);
  font-size: var(--text-sm);
  border-radius: 4px;
}

h2 {
  margin-top: var(--space-2);
  font-weight: 400;
}

p {
  margin-top: var(--space-1);
}
</style>
