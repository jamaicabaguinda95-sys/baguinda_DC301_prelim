<template>
  <div>
    <h2>Task 4 - List Display</h2>

    <ul>
      <li
        v-for="project in projects"
        :key="project"
      >
        {{ project }}
      </li>
    </ul>
  </div>
</template>

<script setup>
const projects = [
  "Payroll System",
  "Attendance System",
  "Inventory System",
  "Library System",
  "Employee Management"
]
</script>