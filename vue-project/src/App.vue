<script>
import TodoItem from './components/TodoItem.vue'
export default{
  components:{TodoItem},
  data(){return {newTodo:'', todos:[]}},
  methods:{
    addTodo(){
      if(this.newTodo.trim()!==''){
        this.todos.push({text:this.newTodo.trim(), done:false})
        this.newTodo=''
      }
    },
    deleteTodo(index){this.todos.splice(index,1)},
    toggleTodo(index){
      this.todos[index].done = !this.todos[index].done
    }
  }
}
</script>

<template>
  <div class="container">
    <h1>Todo List</h1>

    <div class="input-area">
      <input v-model="newTodo" placeholder="할 일 입력">
      <button @click="addTodo">추가</button>
    </div>

    <ul>
      <TodoItem
        v-for="(todo,index) in todos"
        :key="index"
        :todo="todo"
        :index="index"
        @delete-todo="deleteTodo"
        @toggle-todo="toggleTodo"
      />
    </ul>
  </div>
</template>

<style>
  .container{
    width: 700px;
    margin: 50px auto;   
}

h1{
    margin-bottom: 20px;
}

.input-area{
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
}

.input-area input{
    flex: 1;
    height: 40px;
    padding-left: 10px;
}

.input-area button{
    width: 80px;
}

ul {
    list-style: none;
    padding: 0;
}
</style>