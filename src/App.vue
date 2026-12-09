<script setup>
import { computed, ref} from 'vue'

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

// tassk 

const tittle = ref('')
const tasks = ref([])
let nextId = 1

const remaining = computed(
  () => tasks.value.filter((task)=> !task.done).length,
)

function addTask(){
  const name= tittle.value.trim()
  if(name){
    tasks.value.push({
      id: nextId++,
      tittle :name,
      done:false
    })
    tittle.value=''
  }

}
</script>

<template>
<main>
<h1> My First Counter In Vue 3</h1>
<h5>Number of Count:{{ count }}</h5>
<button type="button"  @click="decrement" :disabled="count===0" value="-1">-1</button>
<button type="button" @click="increment" value="1+" >1+</button>
<button type="button" @click="reset" value="Reset" >Reset</button>
<h1>Task List</h1>
<form @submit.prevent ="addTask">
  <label for="tittle_name" >Task Name</label>
  <input type="text" id="tittle_name" v-model="tittle"/>
  <button type="submit">Add Task</button>

</form>
<p>বাকি {{ remaining }}টি</p>
    <p v-if="tasks.length === 0">এখনো কোনো টাস্ক নেই।</p>
    <ul v-else>
      <li v-for="task in tasks" :key="task.id">
        <label>
          <input v-model="task.done" type="checkbox" />
          {{ task.tittle }}
        </label>
      </li>
    </ul>

</main>
</template>