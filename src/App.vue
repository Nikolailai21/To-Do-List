<template>
  <div id="app">
    <div class="todo-container">
      <header>
        <h1>My Tasks</h1>
        <p>Stay organized, stay creative.</p>
      </header>

      <div class="input-section">
        <input 
          v-model="newTodo" 
          @keyup.enter="addTodo" 
          placeholder="What needs to be done?" 
          class="todo-input"
        />
        <button @click="addTodo" class="add-btn">Add</button>
      </div>

      <transition-group name="list" tag="ul" class="todo-list">
        <li 
          v-for="todo in todos" 
          :key="todo.id" 
          :class="{ completed: todo.completed, editing: todo === editingTodo }"
        >
          <div class="view" v-if="todo !== editingTodo">
            <label class="checkbox-container">
              <input type="checkbox" v-model="todo.completed" />
              <span class="checkmark"></span>
            </label>
            <span class="todo-text" @dblclick="editTodo(todo)" title="Double-click to edit">{{ todo.title }}</span>
            <div class="actions">
              <button class="edit-btn" @click="editTodo(todo)" title="Edit">✎</button>
              <button class="destroy-btn" @click="removeTodo(todo)" title="Delete">×</button>
            </div>
          </div>
          
          <div class="edit-view" v-else>
            <input 
              class="edit-input" 
              v-model="editingTitle"
              @keyup.enter="updateTodo" 
              @keyup.esc="cancelEdit"
              ref="editInput"
            />
            <div class="actions edit-actions">
              <button class="edited-btn" @mousedown.prevent @click="updateTodo" title="Save">🗸</button>
              <button class="destroy-btn" @mousedown.prevent @click="cancelEdit" title="Cancel">×</button>
            </div>
          </div>
        </li>
      </transition-group>
      
      <div v-if="todos.length === 0" class="empty-state">
        <span class="icon">✨</span>
        <p>Your task list is empty. Time to relax!</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      todos: [
        { id: 1, title: 'Learn Vue 2 Options API', completed: false },
        { id: 2, title: 'Design beautiful UI', completed: true }
      ],
      newTodo: '',
      editingTodo: null,
      editingTitle: '',
      nextId: 3
    }
  },
  methods: {
    addTodo() {
      const value = this.newTodo && this.newTodo.trim()
      if (!value) {
        return
      }
      this.todos.push({
        id: this.nextId++,
        title: value,
        completed: false
      })
      this.newTodo = ''
    },
    removeTodo(todo) {
      const index = this.todos.indexOf(todo)
      this.todos.splice(index, 1)
    },
    editTodo(todo) {
      this.editingTodo = todo
      this.editingTitle = todo.title
      
      // Focus input on next tick once element is rendered
      this.$nextTick(() => {
        const input = this.$refs.editInput
        if (input && input.length > 0) {
          input[0].focus()
        } else if (input) {
          input.focus()
        }
      })
    },
    updateTodo() {
      if (!this.editingTodo) {
        return
      }
      const value = this.editingTitle && this.editingTitle.trim()
      if (value) {
        this.editingTodo.title = value
      } else {
        this.removeTodo(this.editingTodo)
      }
      this.editingTodo = null
      this.editingTitle = ''
    },
    cancelEdit() {
      this.editingTodo = null
      this.editingTitle = ''
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

:root {
  --primary: #6366f1;
  --primary-hover: #4f46e5;
  --bg-color: #f8fafc;
  --card-bg: #ffffff;
  --text-main: #1e293b;
  --text-muted: #64748b;
  --danger: #ef4444;
  --danger-hover: #dc2626;
  --border: #e2e8f0;
  
}

body {
  margin: 0;
  padding: 0;
  background-color: var(--bg-color);
  font-family: 'Inter', sans-serif;
  color: var(--text-main);
  background-image: radial-gradient(circle at top left, #f3f4f6 0%, #e5e7eb 100%);
  min-height: 100vh;
}

#app {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px 20px;
  min-height: 100vh;
  box-sizing: border-box;
}

.todo-container {
  background: var(--card-bg);
  width: 100%;
  max-width: 500px;
  border-radius: 24px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08), 0 1px 3px rgba(0,0,0,0.05);
  padding: 40px 32px;
  box-sizing: border-box;
}

header {
  margin-bottom: 30px;
  text-align: center;
}

header h1 {
  margin: 0;
  font-size: 32px;
  font-weight: 700;
  color: var(--text-main);
  background: -webkit-linear-gradient(45deg, #6366f1, #a855f7);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  line-height: 1.3;
  padding-bottom: 6px;
}

header p {
  margin: 8px 0 0;
  color: var(--text-muted);
  font-size: 15px;
}

.input-section {
  display: flex;
  gap: 12px;
  margin-bottom: 30px;
}

.todo-input {
  flex: 1;
  padding: 14px 20px;
  border: 2px solid var(--border);
  border-radius: 12px;
  font-size: 16px;
  font-family: 'Inter', sans-serif;
  transition: all 0.3s ease;
  outline: none;
  background: #f8fafc;
  color: var(--text-main);
}

.todo-input::placeholder {
  color: #94a3b8;
}

.todo-input:focus {
  border-color: var(--primary);
  background: #ffffff;
  box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.1);
}

.add-btn {
  background: var(--primary);
  color: white;
  border: none;
  padding: 0 24px;
  border-radius: 12px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.add-btn:hover {
  background: var(--primary-hover);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.add-btn:active {
  transform: translateY(0);
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.todo-list li {
  background: #ffffff;
  border: 1px solid var(--border);
  margin-bottom: 12px;
  border-radius: 12px;
  transition: all 0.3s ease;
}

.todo-list li:hover {
  border-color: #cbd5e1;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  transform: translateY(-2px);
}

.todo-list li.editing {
  border-color: var(--primary);
  box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.1);
  padding: 0;
}

.view {
  display: flex;
  align-items: center;
  padding: 16px;
}

.checkbox-container {
  display: flex;
  align-items: center;
  cursor: pointer;
  position: relative;
  padding-left: 28px;
  margin-right: 15px;
}

.checkbox-container input {
  position: absolute;
  opacity: 0;
  cursor: pointer;
  height: 0;
  width: 0;
}

.checkmark {
  position: absolute;
  top: 50%;
  left: 0;
  transform: translateY(-50%);
  height: 22px;
  width: 22px;
  background-color: #f1f5f9;
  border: 2px solid #cbd5e1;
  border-radius: 6px;
  transition: all 0.2s;
}

.checkbox-container:hover input ~ .checkmark {
  background-color: #e2e8f0;
}

.checkbox-container input:checked ~ .checkmark {
  background-color: var(--primary);
  border-color: var(--primary);
}

.checkmark:after {
  content: "";
  position: absolute;
  display: none;
}

.checkbox-container input:checked ~ .checkmark:after {
  display: block;
}

.checkbox-container .checkmark:after {
  left: 7px;
  top: 3px;
  width: 5px;
  height: 10px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

.todo-text {
  flex: 1;
  font-size: 16px;
  font-weight: 500;
  transition: all 0.3s ease;
  word-break: break-word;
  user-select: none;
}

li.completed .todo-text {
  text-decoration: line-through;
  color: var(--text-muted);
  opacity: 0.7;
}

.actions {
  display: flex;
  gap: 8px;
  opacity: 0;
  transition: opacity 0.2s ease;
}

.todo-list li:hover .actions {
  opacity: 1;
}

.actions button {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 18px;
  padding: 0;
  border-radius: 6px;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  color: var(--text-muted);
}

.edit-btn:hover {
  background: #f1f5f9;
  color: var(--primary);
}

.destroy-btn:hover {
  background: #fee2e2;
  color: var(--danger);
  transform: scale(1.1);
}
.edited-btn:hover {
  background: #dcfce7; 
  color: #22c55e;       
  transform: scale(1.1);
}

.edit-actions {
  opacity: 1 !important;
  margin-right: 12px;
}

.edit-view {
  padding: 0;
  height: 100%;
  display: flex;
  align-items: center;
}

.edit-input {
  flex: 1;
  padding: 16px 20px;
  border: none;
  border-radius: 12px;
  font-size: 16px;
  font-family: 'Inter', sans-serif;
  outline: none;
  box-sizing: border-box;
  color: var(--text-main);
  background: transparent;
}

.empty-state {
  text-align: center;
  color: var(--text-muted);
  padding: 40px 0 20px;
  animation: fadeIn 0.5s ease;
}

.empty-state .icon {
  font-size: 40px;
  display: block;
  margin-bottom: 16px;
  opacity: 0.8;
}

.empty-state p {
  margin: 0;
  font-size: 15px;
}

/* Animations */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.list-enter-active, .list-leave-active {
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}
.list-enter, .list-leave-to {
  opacity: 0;
  transform: scale(0.95) translateY(10px);
}
</style>
