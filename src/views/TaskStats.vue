<script setup>
import { computed } from 'vue'

const props = defineProps(['tasks'])

const total = computed(() => props.tasks.length)
const completed = computed(() =>
  props.tasks.filter(t => t.completed).length
)
</script>

<template>
  <div class="my-4">
    <p>Total: {{ total }}</p>
    <p>Completed: {{ completed }}</p>
  </div>
</template>