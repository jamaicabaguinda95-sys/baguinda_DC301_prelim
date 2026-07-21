<template>
  <div>
    <h2>Task 6 - Classification</h2>

    <p v-if="projects.length >= 5">
      Senior Employee
    </p>

    <p v-else>
      Junior Employee
    </p>
  </div>
</template>

<script setup>
const projects = [
  "Payroll",
  "Inventory",
  "Attendance",
  "POS",
  "Website"
]
</script>