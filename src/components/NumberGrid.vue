<template>
  <section class="parent">
    <button class="btn" @click="addValue(7)">7</button>
    <button class="btn" @click="addValue(8)">8</button>
    <button class="btn" @click="addValue(9)">9</button>
    <button class="btn" @click="addValue(4)">4</button>
    <button class="btn" @click="addValue(5)">5</button>
    <button class="btn" @click="addValue(6)">6</button>
    <button class="btn" @click="addValue(1)">1</button>
    <button class="btn" @click="addValue(2)">2</button>
    <button class="btn" @click="addValue(3)">3</button>
    <button class="btn" @click="addValue(0)">0</button>
    <button class="btn" @click="onPlusClicked">+</button>
    <button class="btn" @click="onComputeClicked">=</button>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const emits = defineEmits(['firstValue', 'secondValue', 'compute'])

const firstValue = ref('')
const secondValue = ref('')
const secondValueFlag = ref(false)

const onPlusClicked = () => {
  secondValueFlag.value = true
}

const onComputeClicked = () => {
  emits('compute')
}

const addValue = (val: Number) => {
  console.log('Adds value')
  if (secondValueFlag.value === true) {
    secondValue.value = `${secondValue.value}${val.toString()}`
    emits('secondValue', secondValue)
  } else {
    firstValue.value = `${firstValue.value}${val.toString()}`
    emits('firstValue', firstValue)
  }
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
  background-color: red;
  color: white;
  width: 50px;
  height: 50px;
  border-radius: 10px;
}
</style>
