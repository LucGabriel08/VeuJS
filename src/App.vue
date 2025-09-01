<template>
  <div class="container">
    <h1> Calculadora Aritmética</h1>
    <Calculator />
  </div>
</template>

<script>
import Calculator from './components/calculator.vue'

export default {
  name: 'App',
  components: {
    Calculator
  }
}
</script>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}
.container {
  max-width: 400px;
  margin: 50px auto;
  padding: 20px;
  text-align: center;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 0 10px #ccc;
}
</style>
