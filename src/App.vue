<script setup>
import {ref} from 'vue'

const count = ref(0)

function increment() {
  count.value++
}


function decrement(){
  count.value--
}

function  reset(){
  count.value = 0 
}
</script>

<template>
<main>
<h1> My First Counter In Vue 3</h1>
<h5>Number of Count:{{ count }}</h5>
<button type="button"  @click="decrement" :disabled="count===0" value="-1">-1</button>
<button type="button" @click="increment" value="1+" >1+</button>
<button type="button" @click="reset" value="Reset" >Reset</button>


</main>
</template>