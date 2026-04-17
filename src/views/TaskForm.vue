<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add'])

const title = ref('')
const priority = ref('Medium')
const category = ref('General')

const submit = () => {
  if (!title.value) return

  emit('add', {
    title: title.value,
    priority: priority.value,
    category: category.value
  })

  title.value = ''
}
</script>

<template>
  <div class="flex gap-2">
    <input v-model="title" placeholder="Task title" class="border p-2" />

    <select v-model="priority">
      <option>High</option>
      <option>Medium</option>
      <option>Low</option>
    </select>

    <input v-model="category" placeholder="Category" class="border p-2" />

    <button @click="submit" class="bg-blue-500 text-white px-3">
      Add
    </button>
  </div>
</template>