<template>
  <div>
    <h2>Task 1 - Employee Information</h2>

    <p><strong>Name:</strong> {{ employee.name }}</p>
    <p><strong>Department:</strong> {{ employee.department }}</p>
    <p><strong>Position:</strong> {{ employee.position }}</p>
    <p><strong>Employee ID:</strong> {{ employee.id }}</p>
  </div>
</template>

<script setup>
const employee = {
  name: "Juan Dela Cruz",
  department: "IT",
  position: "Web Developer",
  id: "EMP-001"
}
</script>
