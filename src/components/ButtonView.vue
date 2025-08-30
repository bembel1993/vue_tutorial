<script setup>
import { ref, reactive  } from 'vue'
const count = ref(0)

const counter = reactive({
  count: 0
})

console.log(counter.count)
counter.count++

const message = ref('Hello World!')

console.log(message.value)
</script>

<template>
  <h1>{{ message }}</h1>
  <p>Count is: {{ counter.count }}</p>

  <h1>{{ msg }}</h1>
  <button @click="count++">Count is: {{ count }}</button>
</template>

<script>
export default {
  name: 'ButtonView',
  props: {
    msg: String
  }
}
</script>

<style scoped>
button {
  font-weight: bold;
}
</style>