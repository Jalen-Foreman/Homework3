<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import TaskForm from '../components/TaskForm.vue'
import TaskItem from '../components/TaskItem.vue'
import TaskStats from '../components/TaskStats.vue'

const tasks = ref([])
const filter = ref('all')
const search = ref('')

onMounted(() => {
  const saved = localStorage.getItem('tasks')
  if (saved) tasks.value = JSON.parse(saved)
})

watch(tasks, (newTasks) => {
  localStorage.setItem('tasks', JSON.stringify(newTasks))
}, { deep: true })

const addTask = (task) => {
  tasks.value.push({ ...task, id: Date.now(), completed: false })
}

const deleteTask = (id) => {
  tasks.value = tasks.value.filter(t => t.id !== id)
}

const toggleTask = (id) => {
  const task = tasks.value.find(t => t.id === id)
  task.completed = !task.completed
}

const filteredTasks = computed(() => {
  return tasks.value
    .filter(t => {
      if (filter.value === 'active') return !t.completed
      if (filter.value === 'completed') return t.completed
      return true
    })
    .filter(t =>
      t.title.toLowerCase().includes(search.value.toLowerCase())
    )
})
</script>

<template>
  <div class="p-6">
    <TaskForm @add="addTask" />

    <input
      v-model="search"
      placeholder="Search..."
      class="border p-2 mt-4 w-full"
    />

    <div class="flex gap-2 my-4">
      <button @click="filter='all'">All</button>
      <button @click="filter='active'">Active</button>
      <button @click="filter='completed'">Completed</button>
    </div>

    <TaskStats :tasks="tasks" />

    <TaskItem
      v-for="task in filteredTasks"
      :key="task.id"
      :task="task"
      @delete="deleteTask"
      @toggle="toggleTask"
    />
  </div>
</template>