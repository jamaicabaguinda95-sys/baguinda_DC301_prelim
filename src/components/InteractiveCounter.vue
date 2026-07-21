<template>
  <div>
    <h2>Task 2 - Interactive Counter</h2>

    <h3>Completed Tasks: {{ count }}</h3>

    <button @click="count++">
      Complete Task
    </button>

    <button @click="undoTask">
      Undo Task
    </button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)

const undoTask = () => {
  if (count.value > 0) {
    count.value--
  }
}
</script>
