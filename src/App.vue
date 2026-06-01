<template>
  <div class="container">
    <header class="app-header">
      <p class="eyebrow">Daily focus</p>
      <h1>Task Manager</h1>
    </header>

    <!-- Form -->
    <div class="task-form">
      <input v-model="newTask" @keyup.enter="addTask" type="text" placeholder="Enter task" />

      <select v-model="priority">
        <option value="Low">Low</option>
        <option value="Medium">Medium</option>
        <option value="High">High</option>
      </select>

      <button @click="addTask">Add</button>
    </div>

    <!-- Done Count -->
    <p class="task-count">{{ doneCount }} of {{ tasks.length }} done</p>

    <!-- Task List -->
    <ul class="task-list">
      <li v-for="task in tasks" :key="task.id" :class="{ done: task.done }">
        <input type="checkbox" v-model="task.done" />

        <span class="task-name">{{ task.name }}</span>

        <span
          class="priority"
          :class="{
            low: task.priority === 'Low',
            medium: task.priority === 'Medium',
            high: task.priority === 'High',
          }"
        >
          {{ task.priority }}
        </span>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      newTask: '',
      priority: 'Low',
      tasks: [],
    }
  },

  computed: {
    doneCount() {
      return this.tasks.filter((task) => task.done).length
    },
  },

  methods: {
    addTask() {
      if (!this.newTask.trim()) return

      this.tasks.push({
        id: Date.now(),
        name: this.newTask,
        priority: this.priority,
        done: false,
      })

      this.newTask = ''
      this.priority = 'Low'
    },
  },
}
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  min-width: 320px;
  min-height: 100vh;
  margin: 0;
  color: #16202a;
  background:
    radial-gradient(circle at top left, rgba(23, 126, 137, 0.16), transparent 30%),
    linear-gradient(135deg, #f6f8fb 0%, #e9eef3 100%);
  font-family:
    Inter,
    ui-sans-serif,
    system-ui,
    -apple-system,
    BlinkMacSystemFont,
    'Segoe UI',
    sans-serif;
}

button,
input,
select {
  font: inherit;
}

.container {
  width: min(92vw, 620px);
  margin: 56px auto;
  padding: 32px;
  border: 1px solid rgba(22, 32, 42, 0.08);
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.88);
  box-shadow: 0 24px 60px rgba(22, 32, 42, 0.14);
}

.app-header {
  margin-bottom: 24px;
}

.eyebrow {
  margin: 0 0 8px;
  color: #177e89;
  font-size: 0.78rem;
  font-weight: 800;
  text-transform: uppercase;
}

h1 {
  margin: 0;
  font-size: clamp(2rem, 5vw, 3rem);
  line-height: 1;
}

.task-form {
  display: grid;
  grid-template-columns: 1fr 140px 88px;
  gap: 10px;
  align-items: center;
}

input[type='text'],
select {
  width: 100%;
  height: 44px;
  border: 1px solid #cfd8df;
  border-radius: 8px;
  background: #fff;
  color: #16202a;
  outline: none;
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease;
}

input[type='text'] {
  padding: 0 14px;
}

select {
  padding: 0 10px;
}

input[type='text']:focus,
select:focus {
  border-color: #177e89;
  box-shadow: 0 0 0 4px rgba(23, 126, 137, 0.14);
}

button {
  height: 44px;
  border: 0;
  border-radius: 8px;
  background: #177e89;
  color: #fff;
  font-weight: 800;
  cursor: pointer;
  transition:
    background 0.2s ease,
    transform 0.2s ease;
}

button:hover {
  background: #11656e;
  transform: translateY(-1px);
}

.task-count {
  margin: 18px 0 12px;
  color: #65717c;
  font-weight: 700;
}

ul {
  list-style: none;
  padding: 0;
}

.task-list {
  display: grid;
  gap: 10px;
  margin: 0;
}

.task-list li {
  display: grid;
  grid-template-columns: 22px 1fr auto;
  gap: 12px;
  align-items: center;
  min-height: 54px;
  padding: 12px 14px;
  border: 1px solid #e1e7ec;
  border-radius: 8px;
  background: #fff;
}

input[type='checkbox'] {
  width: 18px;
  height: 18px;
  accent-color: #177e89;
}

.task-name {
  min-width: 0;
  overflow-wrap: anywhere;
  font-weight: 700;
}

.done .task-name {
  color: #8a96a3;
  text-decoration: line-through;
}

.priority {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 72px;
  padding: 5px 9px;
  border-radius: 999px;
  font-size: 0.78rem;
  font-weight: 800;
}

.low {
  background: #e6f6ec;
  color: #187044;
}

.medium {
  background: #fff3d6;
  color: #946200;
}

.high {
  background: #ffe1df;
  color: #b8322a;
}

@media (max-width: 620px) {
  .container {
    margin: 24px auto;
    padding: 22px;
  }

  .task-form {
    grid-template-columns: 1fr;
  }

  .task-list li {
    grid-template-columns: 22px 1fr;
  }

  .priority {
    grid-column: 2;
    justify-self: start;
  }
}
</style>
