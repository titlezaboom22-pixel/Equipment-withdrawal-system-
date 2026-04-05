<script setup>
import EquipmentTable from './components/EquipmentTable.vue'
</script>

<template>
  <div id="app">
    <EquipmentTable />
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;600;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Sarabun', sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
}

#app {
  max-width: 1000px;
  margin: 0 auto;
  padding: 30px 20px;
}
</style>
