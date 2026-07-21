<template>
  <div class="container">
    <h1>Employee Information System</h1>

    <EmployeeInfo />
    <hr>

    <InteractiveCounter />
    <hr>

    <EmployeeImage />
    <hr>

    <ProjectList />
    <hr>

    <StatusDisplay />
    <hr>

    <Classification />
  </div>
</template>

<script setup>
import EmployeeInfo from './components/EmployeeInfo.vue'
import InteractiveCounter from './components/InteractiveCounter.vue'
import EmployeeImage from './components/EmployeeImage.vue'
import ProjectList from './components/ProjectList.vue'
import StatusDisplay from './components/StatusDisplay.vue'
import Classification from './components/Classification.vue'
</script>

<style>
body {
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}

.container {
  width: 700px;
  margin: auto;
  background: white;
  padding: 20px;
}

button {
  margin-right: 10px;
  padding: 8px 15px;
}

hr {
  margin: 20px 0;
}

</style>