<template>
  <div class="main-container">
    <p>
      <span v-show="firstValue">{{ firstValue }}</span> <span v-show="secondValue">+</span>
      <span v-show="secondValue">{{ secondValue }}</span>
    </p>
    <p v-if="result">Result: {{ result }}</p>
    <NumberGrid
      @first-value="onFirstValueEmitted"
      @second-value="onSecondValueEmitted"
      @compute="onCompute"
    />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import NumberGrid from './NumberGrid.vue'

const mainInput = ref()

const firstValue = ref(0)
const secondValue = ref(0)

const result = ref()

const onFirstValueEmitted = (val) => {
  console.log('First value emitted:', val.value)
  firstValue.value = val.value
  // mainInput.value =
}

const onSecondValueEmitted = (val) => {
  console.log('Second value emitted:', val.value)
  secondValue.value = val.value
}

const onCompute = () => {
  console.log(firstValue.value)
  console.log(secondValue.value)
  result.value = +firstValue.value + +secondValue.value
  console.log(result.value)
}
</script>

<style scoped>
.main-container {
  border: 1px solid black;
  width: 500px;
  height: 500px;
  display: flex;
  justify-content: center;
  flex-direction: column;
}
</style>
