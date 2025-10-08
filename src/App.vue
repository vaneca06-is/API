<template>
 <counter title="es una prueba" name="Vanessa" @incrementar="mensaje"/> <!--mensaje es una funcion y se debe definir un metodo-->
</template>

<script>
import counter from "./components/CounterDemo.vue"
export default {
  name: 'App',
  components: {
    counter
  },
  methods: {
    mensaje(value){
      console.log("Valor Incrementado " + value);
      alert("Valor Incrementado " + value)
    }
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
