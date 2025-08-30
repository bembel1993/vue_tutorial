<template>
  <!-- <img alt="Vue logo" src="./assets/logo.png"> -->
  <!-- <HelloWorld msg="Welcome to Your Vue.js App"/> -->
  <CongratulationView msg="CONGRATULATION"/>
  <HideCompleted msg="Hide Completed"/>
  <AddTodo msg="Add Todo"/>
  <ButtonToggle msg="TOGGLE"/>
  <ButtonView msg="COUNTER"/>
</template>


<script>
// import HelloWorld from './components/HelloWorld.vue'
import ButtonView from './components/ButtonView.vue'
import ButtonToggle from './components/ButtonToggle.vue'
import AddTodo from './components/AddTodo.vue'
import HideCompleted from './components/HideCompleted.vue'
import CongratulationView from './components/CongratulationView.vue'

export default {
  name: 'App',
  components: {
    // HelloWorld,
    ButtonView,
    ButtonToggle,
    AddTodo,
    HideCompleted,
    CongratulationView
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
