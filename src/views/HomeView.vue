<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import Timeline from '../components/Timeline.vue'
import SidePanel from '../components/SidePanel.vue'

const route = useRoute()
const router = useRouter()

const selectedEvent = computed(() => route.query.event)

function openEvent(id) {
  router.push({ query: { event: id } })
}

function closePanel() {
  router.push({ query: {} })
}
</script>

<template>
  <Timeline @select="openEvent" />

  <SidePanel v-if="selectedEvent" @close="closePanel" />
</template>
