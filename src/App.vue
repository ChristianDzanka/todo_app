<script setup lang="ts">
import { ref, watch, onMounted} from 'vue';

interface Todo {
  id: number;
  title: string;
  completed: boolean;
  createdAt: number;
}

const todos = ref<Todo[]>([]);
const newTodo = ref('');

function addTodo(title: string) {
  if (newTodo.value.trim() ==="") return;

  todos.value.push({
    id: Date.now(),         
    title: title,           
    completed: false,  
    createdAt: Date.now()    
  });
  newTodo.value = '';
}

const deleteTodo = (id: number): void => {
  todos.value = todos.value.filter(todo => todo.id !== id);
};

watch(
  todos,
  (newTodos) => {
    localStorage.setItem("todos", JSON.stringify(newTodos));
  },
  { deep: true }
);

onMounted(() => {
  const savedTodos = localStorage.getItem("todos");
  if (savedTodos) {
    todos.value = JSON.parse(savedTodos);
  }
});



</script>

<template>
  <div class="container-lg mt-5">
    <h1 class="text-center text-muted mb-4">Todo App</h1>

    <div class="card shadow-sm mb-4">
      <div class="card-body">
        <form class="d-flex" @submit.prevent="addTodo(newTodo)">
          <input 
            v-model="newTodo"
            type="text"
            placeholder="Add a todo"
            class="form-control me-2"
          />

          <button type="submit" class="btn btn-primary">Add</button>
        </form>
      </div>
    </div>


    <h2 class="mb-3 text-center">Todo List</h2>
    <ul class="list-group">
      <li 
        v-for="todo in todos" 
        :key="todo.id"
        class="list-group-item d-flex align-items-center"
      >
        <input 
          type="checkbox" 
          v-model="todo.completed"
          class="form-check-input me-2"
        />

        <span 
          :class="{ 'text-decoration-line-through': todo.completed }"
          class="flex-grow-1"
        >
          {{ todo.title }}
        </span>

        <button class="btn btn-sm btn-outline-danger" @click="deleteTodo(todo.id)">Delete</button>
      </li>
    </ul>
  </div>
</template>


<style scoped>

</style>
