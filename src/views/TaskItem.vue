<script setup>
import { ref } from 'vue'

const props = defineProps(['task'])
const emit = defineEmits(['delete', 'toggle'])

const timeLeft = ref(0)
let interval = null

const startTimer = () => {
  if (interval) return

  timeLeft.value = 1500 // 25 minutes

  interval = setInterval(() => {
    timeLeft.value--

    if (timeLeft.value <= 0) {
      clearInterval(interval)
      interval = null
    }
  }, 1000)
}
</script>

<template>
  <div class="flex justify-between items-center border p-2 my-2">
    <div>
      <p :class="{ 'line-through': task.completed }">
        {{ task.title }} ({{ task.priority }})
      </p>

      <small>{{ task.category }}</small>

      <p v-if="timeLeft">
        ⏱ {{ Math.floor(timeLeft / 60) }}:{{ timeLeft % 60 }}
      </p>
    </div>

    <div class="flex gap-2">
      <button @click="emit('toggle', task.id)">✔</button>
      <button @click="emit('delete', task.id)">❌</button>
      <button @click="startTimer">Focus</button>
    </div>
  </div>
</template>