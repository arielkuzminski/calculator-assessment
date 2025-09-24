<template>
  <section class="parent">
    <button class="btn" @click="addValue('7')">7</button>
    <button class="btn" @click="addValue('8')">8</button>
    <button class="btn" @click="addValue('9')">9</button>
    <button class="btn" @click="addValue('4')">4</button>
    <button class="btn" @click="addValue('5')">5</button>
    <button class="btn" @click="addValue('6')">6</button>
    <button class="btn" @click="addValue('1')">1</button>
    <button class="btn" @click="addValue('2')">2</button>
    <button class="btn" @click="addValue('3')">3</button>
    <button class="btn" @click="addValue('0')">0</button>
    <button class="btn" @click="addValue('+')">+</button>
    <button class="btn" @click="onComputeClicked">=</button>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const emits = defineEmits(['mainValue', 'compute'])

const onComputeClicked = () => {
  emits('compute')
}

const addValue = (val: String) => {
  emits('mainValue', val)
}
</script>

<style scoped>
.parent {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(4, 1fr);
  grid-column-gap: 0px;
  grid-row-gap: 0px;
}

.btn {
  background-color: gray;
  color: white;
  width: 50px;
  height: 50px;
  border: 0;
  border-radius: 10px;
  outline: none;
  margin: 5px;
}
</style>
