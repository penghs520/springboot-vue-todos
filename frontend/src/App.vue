<template>
  <div id="app">
    <h1>Todo App</h1>
    <div class="todo-container">
      <div class="add-todo">
        <input 
          v-model="newTodo" 
          @keyup.enter="addTodo"
          placeholder="Add a new todo..."
          class="todo-input"
        />
        <button @click="addTodo" class="add-button">Add</button>
      </div>
      
      <div class="todo-list">
        <div 
          v-for="todo in todos" 
          :key="todo.id" 
          class="todo-item"
          :class="{ completed: todo.completed }"
        >
          <input 
            type="checkbox" 
            v-model="todo.completed"
            @change="updateTodo(todo)"
            class="todo-checkbox"
          />
          <span class="todo-title">{{ todo.title }}</span>
          <button @click="deleteTodo(todo.id)" class="delete-button">Delete</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'App',
  data() {
    return {
      todos: [],
      newTodo: ''
    }
  },
  async mounted() {
    await this.loadTodos()
  },
  methods: {
    async loadTodos() {
      try {
        const response = await axios.get('/api/todos')
        this.todos = response.data
      } catch (error) {
        console.error('Error loading todos:', error)
      }
    },
    async addTodo() {
      if (this.newTodo.trim()) {
        try {
          const response = await axios.post('/api/todos', {
            title: this.newTodo,
            completed: false
          })
          this.todos.push(response.data)
          this.newTodo = ''
        } catch (error) {
          console.error('Error adding todo:', error)
        }
      }
    },
    async updateTodo(todo) {
      try {
        await axios.put(`/api/todos/${todo.id}`, todo)
      } catch (error) {
        console.error('Error updating todo:', error)
      }
    },
    async deleteTodo(id) {
      try {
        await axios.delete(`/api/todos/${id}`)
        this.todos = this.todos.filter(todo => todo.id !== id)
      } catch (error) {
        console.error('Error deleting todo:', error)
      }
    }
  }
}
</script>

<style>
#app {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
}

.todo-container {
  background: #f9f9f9;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.add-todo {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.todo-input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
}

.add-button {
  padding: 10px 20px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.add-button:hover {
  background: #0056b3;
}

.todo-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
  background: white;
  border-radius: 4px;
  border: 1px solid #eee;
}

.todo-item.completed {
  opacity: 0.6;
}

.todo-checkbox {
  width: 18px;
  height: 18px;
}

.todo-title {
  flex: 1;
  font-size: 16px;
}

.todo-item.completed .todo-title {
  text-decoration: line-through;
}

.delete-button {
  padding: 5px 10px;
  background: #dc3545;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.delete-button:hover {
  background: #c82333;
}
</style>
