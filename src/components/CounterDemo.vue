<template>
    <div>
        <h1>{{ props.title }}</h1>
        <p>Contador: {{ counter }}</p>
        <p>Nombre: {{ name }}</p>
        <p>Computed: {{ nombreContador }}</p>
        <p>Funcion: {{ funcionNombreContador() }}</p>

        <!--vi-on = @-->
        <button @click="incrementar">Incrementar</button>

        <!--vi-if-->
        <p v-if="counter > 10">El contador es mayor a 10</p>
        <p v-else>El contador es menor a 10</p>     

        <!--vi-for-->
        <ul>
            <li v-for="item in items" :key="item.id">{{item.name}}</li>
        </ul>

        <!--vi-bind = : -->
        <img :src="image">

    </div>
</template>

<!-- 
Formato Vue2  = OPTIONS API

<script>    
export default{
    name: "CounterDemo",
    props: {
        title: String
    },
data(){
    return {
        counter: 0
    }
},
methods:{
 incrementar(){
    this.counter++;
 },
},
}
</script>-->

<!-- 
Formato Vue3  = COMPOSITION API
-->
<script setup> 
import { ref, defineProps, defineEmits, computed } from "vue";

const emits = defineEmits(["incrementar"]);

const counter = ref(0);
const props = defineProps({
    title: String,
    name: String,
});
const name = ref(props.name);
const incrementar = async () => {
const newvalue = await fetch('http://localhost:3099/incrementar',{
        method: 'POST',
        headers: {
      "Content-Type": "application/json",
    },
        body: JSON.stringify({
            numero: counter.value,
        }),
    }).then((response) => response.json());

    console.log(newvalue)
    counter.value = newvalue.numero
    emits("incrementar", nombreContador.value)
};

// v-for
const items = ref ([
    {id: 1, name: "Item 1"},
    {id: 2, name: "Item 2"},
    {id: 3, name: "Item 3"},
])

// v-bind
const image = ref ("https://blog.evanyou.me/images/logo.png");

//compute
const nombreContador = computed(() => {
    return `Nombre y contador: ${name.value} ${counter.value}`
    });

const funcionNombreContador = () => {
    return `Nombre y contador: ${name.value} ${counter.value}`
    };
</script>