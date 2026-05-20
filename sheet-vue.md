```vue
<script setup>
import { computed, onMounted, ref } from 'vue'

const username = ref('Vue learner')
const count = ref(0)
const showDetails = ref(true)
const imageUrl = ref('/vite.svg')
const loading = ref(false)
const error = ref('')
const todo = ref([
  { id: 1, title: 'Render default todo data', completed: false },
  { id: 2, title: 'Click to change todo status', completed: false },
  { id: 3, title: 'Refresh todo from API', completed: false },
])

const titleStyle = computed(() => ({
  color: count.value >= 3 ? '#0f766e' : '#1f2937',
  fontWeight: '700',
}))

function increment() {
  count.value++
}

function toggleTodo(item) {
  item.completed = !item.completed
}

async function loadTodo() {
  loading.value = true
  error.value = ''

  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/todos/1')

    if (!response.ok) {
      throw new Error(`Request failed: ${response.status}`)
    }

    const apiTodo = await response.json()
    todo.value = [
      apiTodo,
      ...todo.value.filter((item) => item.id !== apiTodo.id),
    ]
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  loadTodo()
})
</script>

<template>
  <main class="page">
    <img :src="imageUrl" alt="Vue logo" class="logo" />

    <h1 :style="titleStyle">Hello, {{ username }}</h1>

    <label>
      Name
      <input v-model="username" />
    </label>

    <button @click="increment">
      Clicked {{ count }} times
    </button>

    <button @click="showDetails = !showDetails">
      Toggle details
    </button>

    <section v-if="showDetails">
      <h2>Todo</h2>

      <ul>
        <li
          v-for="item in todo"
          :key="item.id"
          :class="{ done: item.completed }"
          @click="toggleTodo(item)"
        >
          {{ item.title }}
        </li>
      </ul>
    </section>

    <p v-else>Details are hidden.</p>

    <section class="api-box">
      <h2>API result</h2>

      <button @click="loadTodo" :disabled="loading">
        {{ loading ? 'Loading...' : 'Reload todo' }}
      </button>

      <p v-if="error" class="error">{{ error }}</p>

      <article v-else>
        <strong>{{ todo[0].title }}</strong>
        <p>Status: {{ todo[0].completed ? 'Done' : 'Not done' }}</p>
      </article>
    </section>
  </main>
</template>

<style scoped>
.page {
  max-width: 520px;
  margin: auto;
}

.logo {
  width: 64px;
}

li {
  cursor: pointer;
}

.done {
  text-decoration: line-through;
}

.api-box {
  border-top: 1px solid #d1d5db;
}

.error {
  color: #b91c1c;
}
</style>
```


```vue
<script setup>
// state and functions
</script>

<template>
  <!-- HTML -->
</template>

<style scoped>
/* CSS for this component only */
</style>
```
## Classical project structure
```text
my-vue-app/
  public/                 # Static files, served directly
  src/
    main.js               # Start Vue app
    App.vue               # Root layout
    router/
      index.js            # Page routes
    stores/
      todoStore.js        # Shared state between pages
    views/
      HomeView.vue        # Page component
      TodoView.vue        # Page component
    components/
      TodoItem.vue        # Reusable child component
    assets/               # Images, CSS, local files
  package.json            # Scripts and dependencies
```

## Commands
```bash
npm create vue@latest my-vue-app
cd my-vue-app
npm install
npm run dev
```

## Parent passes variable to child

Child
```vue
<script setup>
const props = defineProps({
  item: Object,
})

const emit = defineEmits(['toggle'])
</script>

<template>
  <li
    :class="{ done: props.item.completed }"
    @click="emit('toggle', props.item)"
  >
    {{ props.item.title }}
  </li>
</template>
```

Parent
```vue
<script setup>
import TodoItem from '../components/TodoItem.vue'

const todo = [
  { id: 1, title: 'Learn props', completed: false },
]

function toggleTodo(item) {
  item.completed = !item.completed
}
</script>

<template>
  <TodoItem
    v-for="item in todo"
    :key="item.id"
    :item="item"
    @toggle="toggleTodo"
  />
</template>
```

- Parent to child: props.
- Child to parent: emits.
- Many pages: Pinia store.

## Key things to know
- `ref()` creates reactive values.
- `reactive()` creates reactive objects.
- `computed()` creates a value based on other reactive values.
- `watch()` runs when a value changes.
- `onMounted()` runs after the component appears.
- `{{ value }}` renders JavaScript values in HTML.
- `@click="handler"` handles click events.
- `:src="imageUrl"` binds an attribute.
- `:class="{ done: item.completed }"` binds a class.
- `:style="{ color: textColor }"` binds inline styles.
- `v-model="name"` connects input value to state.
- `v-if="condition"` shows something conditionally.
- `v-for="item in items"` renders a list.
- Always use `:key` with `v-for`.

## Common functions
- `ref()` creates reactive state.
- `reactive()` creates reactive object state.
- `computed()` creates derived state.
- `watch()` reacts to state changes.
- `watchEffect()` reacts automatically to used state.
- `onMounted()` runs after page/component loads.
- `onUpdated()` runs after Vue updates the HTML.
- `onUnmounted()` runs before component removal.
- `defineProps()` receives parent data.
- `defineEmits()` sends child events.
- `nextTick()` waits for DOM update.
- `useRoute()` reads route information.
- `useRouter()` navigates with JavaScript.
- `defineStore()` creates a Pinia store.
- `fetch()` sends a web request.
- `response.json()` reads JSON response data.
- `map()` changes every item and returns a new array.
- `filter()` keeps matching items.
- `find()` returns the first matching item.
- `some()` checks if at least one item matches.
- `every()` checks if all items match.
- `reduce()` combines many items into one result.
- `sort()` orders items.
- `includes()` checks if an array contains a value.
- `push()` adds an array item.
- `splice()` adds, removes, or replaces array items.
- `slice()` copies part of an array.

## Routing

`src/router/index.js`
```js
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'
import TodoView from '../views/TodoView.vue'

const routes = [
  { path: '/', name: 'home', component: HomeView },
  { path: '/todos', name: 'todos', component: TodoView },
  { path: '/todos/:id', name: 'todo-detail', component: TodoView },
]

export default createRouter({
  history: createWebHistory(),
  routes,
})
```

`src/main.js`
```js
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

createApp(App).use(router).mount('#app')
```

`src/App.vue`
```vue
<template>
  <nav>
    <RouterLink to="/">Home</RouterLink>
    <RouterLink to="/todos">Todos</RouterLink>
  </nav>

  <RouterView />
</template>
```

Important routing parts:

- `RouterLink` changes page without full browser reload.
- `RouterView` is where the matched page appears.
- `useRoute()` reads current route info.
- `useRouter()` moves to another page from JavaScript.
- `:id` means a dynamic value in the URL, such as `/todos/3`.

Read route params inside a page:

```vue
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()
const todoId = route.params.id
</script>
```

## Keep variables across pages

Local component variables disappear when the page/component is removed. For variables used by multiple pages, use a shared store.

Most common choice: Pinia.

```bash
npm install pinia
```

`src/main.js`

```js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import router from './router'

createApp(App).use(createPinia()).use(router).mount('#app')
```

`src/stores/todoStore.js`

```js
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useTodoStore = defineStore('todo', () => {
  const todo = ref([
    { id: 1, title: 'Learn Vue', completed: false },
    { id: 2, title: 'Use Vue Router', completed: false },
  ])

  function addTodo(title) {
    todo.value.push({ id: Date.now(), title, completed: false })
  }

  function toggleTodo(item) {
    item.completed = !item.completed
  }

  return { todo, addTodo, toggleTodo }
})
```

Use it in any page:

```vue
<script setup>
import { useTodoStore } from '../stores/todoStore'

const todoStore = useTodoStore()
</script>

<template>
  <li v-for="item in todoStore.todo" :key="item.id">
    {{ item.title }}
  </li>
</template>
```

Use a store for:

- Logged-in user info.
- Todo lists.
- Cart items.
- Theme settings.
- Data needed across multiple pages.

Use component state for:

- Input text used only on one page.
- Toggle open/closed state.
- Temporary loading or error state.
