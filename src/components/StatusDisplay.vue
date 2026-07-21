<template>
  <div>
    <h2>Task 5 - Status Display</h2>

    <p v-if="isActive">Active</p>
    <p v-else>Inactive</p>
  </div>
</template>

<script setup>
const isActive = true
</script>