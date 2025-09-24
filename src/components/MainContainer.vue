<template>
  <div class="main-container">
    <input type="string" v-model="mainInput" />
    <NumberGrid @mainValue="onMainValueEmitted" @compute="onCompute" />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import NumberGrid from './NumberGrid.vue'

const mainInput = ref('')

const result = ref()

const onMainValueEmitted = (val: String) => {
  if (result.value) {
    mainInput.value = ''
    result.value = null
  }
  mainInput.value = mainInput.value + val
}

const onCompute = () => {
  result.value = eval(mainInput.value)
  mainInput.value = result.value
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
  align-items: center;
}

input {
  background-color: gray;
  color: white;
  margin-bottom: 10px;
  width:;
}
</style>
