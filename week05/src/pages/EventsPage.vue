<script setup lang="ts">
import { onMounted } from "vue";
import { storeToRefs } from "pinia";
import { useRoute } from "vue-router";
import { useEventsStore } from "../stores/events";
import { useEventFilters } from "../composables/useEventFilters.ts";
import EventList from "../components/EventList.vue";
import StatusMessage from "../components/StatusMessage.vue";

const store = useEventsStore();

// storeToRefs keeps reactivity when destructuring state and getters

const { events, status, error } = storeToRefs(store);
const route = useRoute();

const { search, category, visible } = useEventFilters(events);

onMounted(() => {
  if (status.value !== "success") store.fetchAll();
});
</script>

<template>
  <h1>Upcoming events</h1>
  <p v-if="route.query.denied" class="notice" role="alert">Only organisers can create events.</p>

  <StatusMessage v-if="status === 'loading' || status === 'idle'" kind="loading" />
  <StatusMessage v-else-if="status === 'error'" kind="error" :message="error ?? undefined" @retry="store.fetchAll()" />
  <p v-else-if="events.length === 0" class="empty">No events yet.</p>
  <template v-else>
    <div class="filters">
      <input v-model="search" placeholder="Search events..." />
      <select v-model="category">
        <option value="all">All categories</option>
        <option value="academic">Academic</option>
        <option value="social">Social</option>
        <option value="sports">Sports</option>
      </select>
    </div>
    <p v-if="visible.length === 0" class="empty">No events match your search.</p>
    <EventList v-else :events="visible" />
  </template>
</template>

<style scoped>
.notice { background: #fff8c5; padding: 8px 12px; border-radius: 6px; }
.empty { padding: 32px; text-align: center; background: white; border-radius: 10px; }
</style>
