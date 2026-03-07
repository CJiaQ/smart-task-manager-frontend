<script setup>
import { ref, onMounted } from 'vue'

const tasks = ref([])
const newTask = ref('')

const loadTasks = async () => {
  const response = await fetch('http://localhost:8080/tasks')
  tasks.value = await response.json()
}

const addTask = async () => {
  if (!newTask.value.trim()) return

  await fetch('http://localhost:8080/tasks', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      title: newTask.value,
      done: false
    })
  })

  newTask.value = ''
  loadTasks()
}
const deleteTask = async (id) => {
  await fetch(`http://localhost:8080/tasks/${id}`, {
    method: 'DELETE'
  })
  loadTasks()
}
onMounted(() => {
  loadTasks()
})
const toggleTask = async (task) => {
  await fetch(`http://localhost:8080/tasks/${task.id}`, {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      id: task.id,
      title: task.title,
      done: !task.done
    })
  })
  loadTasks()
}
</script>

<template>
  <div class="container">
    <h1>任务管理系统</h1>

    <div>
      <input v-model="newTask" placeholder="输入任务" />
      <button @click="addTask">添加</button>
    </div>

    <ul>
      <li v-for="task in tasks" :key="task.id">
        <span
          :style="{ textDecoration: task.done ? 'line-through' : 'none' }"
          @click="toggleTask(task)"
        >
          {{ task.title }}
        </span>
        <button @click="deleteTask(task.id)">删除</button>
      </li>
    </ul>
  </div>
</template>

<style>
.container {
  width: 400px;
  margin: 50px auto;
  font-family: Arial;
}
</style>