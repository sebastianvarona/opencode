# Inertia.js Vue 3 Patterns

## Table of Contents
- [37signals Philosophy in Vue](#37signals-philosophy-in-vue)
- [Entry Point Setup](#entry-point-setup)
- [Page Components](#page-components)
- [Form Patterns](#form-patterns)
- [Composables](#composables)
- [Testing](#testing)

## 37signals Philosophy in Vue

Vue components should be simple and delegate all business logic to Rails models.

### Key Principles

1. **Components are thin** - just render props from Rails
2. **No business logic in Vue** - all logic in Rails models
3. **Forms use server validation** - client validation is UX only
4. **Actions trigger Rails methods** - not JavaScript functions

### Component Example

```vue
<script setup>
import { router } from '@inertiajs/vue3'

const props = defineProps({
  article: Object
})

function handlePublish() {
  router.post(`/articles/${props.article.id}/publish`)
}
</script>

<template>
  <div class="article-card">
    <h2>{{ article.title }}</h2>
    <p>{{ article.excerpt }}</p>
    <span>{{ article.publishable_status }}</span>
    <button
      v-if="article.publishable_status === 'draft'"
      @click="handlePublish"
    >
      Publish
    </button>
  </div>
</template>
```

## Entry Point Setup

```javascript
// app/frontend/entrypoints/application.js
import { createInertiaApp } from '@inertiajs/vue3'
import { createApp, h } from 'vue'
import '../styles/application.css'

createInertiaApp({
  resolve: name => {
    const pages = import.meta.glob('../pages/**/*.vue', { eager: true })
    return pages[`../pages/${name}.vue`]
  },

  setup({ el, App, props, plugin }) {
    createApp({ render: () => h(App, props) })
      .use(plugin)
      .mount(el)
  },

  progress: {
    color: '#29d'
  }
})
```

## Page Components

### Complete Index Page

```vue
<!-- app/frontend/pages/Articles/Index.vue -->
<script setup>
import { Link, router, usePage } from '@inertiajs/vue3'
import { ref, computed } from 'vue'
import { debounce } from 'lodash'
import AppLayout from '@/layouts/AppLayout.vue'

const props = defineProps({
  articles: Array,
  pagination: Object,
  filters: Object
})

const page = usePage()
const auth = computed(() => page.props.auth)

const search = ref(props.filters.search || '')

const handleSearch = debounce((value) => {
  router.get('/articles', { search: value }, {
    preserveState: true,
    replace: true
  })
}, 300)
</script>

<template>
  <AppLayout>
    <div class="container mx-auto px-4">
      <div class="flex justify-between items-center mb-6">
        <h1 class="text-3xl font-bold">Articles</h1>
        <Link
          v-if="auth.can?.('create', 'Article')"
          href="/articles/new"
          class="btn btn-primary"
        >
          New Article
        </Link>
      </div>

      <input
        v-model="search"
        @input="handleSearch(search)"
        type="search"
        placeholder="Search articles..."
        class="form-input w-full mb-6"
      />

      <div class="grid gap-4">
        <Link
          v-for="article in articles"
          :key="article.id"
          :href="`/articles/${article.id}`"
          class="card hover:shadow-lg transition"
        >
          <h2 class="text-xl font-semibold">{{ article.title }}</h2>
          <p class="text-gray-600">{{ article.excerpt }}</p>
        </Link>
      </div>
    </div>
  </AppLayout>
</template>
```

### Form Page

```vue
<!-- app/frontend/pages/Articles/Form.vue -->
<script setup>
import { useForm, Link } from '@inertiajs/vue3'
import { computed, watch } from 'vue'

const props = defineProps({
  article: Object
})

const isEdit = computed(() => !!props.article)

const form = useForm({
  title: props.article?.title || '',
  body: props.article?.body || '',
  excerpt: props.article?.excerpt || '',
  published: props.article?.published || false
})

function handleSubmit() {
  if (isEdit.value) {
    form.put(`/articles/${props.article.id}`, {
      preserveScroll: true
    })
  } else {
    form.post('/articles', {
      preserveScroll: true
    })
  }
}

// Auto-generate excerpt
watch(() => form.body, (newBody) => {
  if (!form.excerpt && newBody) {
    form.excerpt = newBody.slice(0, 200)
  }
})
</script>

<template>
  <form @submit.prevent="handleSubmit" class="space-y-6 max-w-2xl">
    <div>
      <label for="title" class="block font-semibold mb-2">Title *</label>
      <input
        id="title"
        v-model="form.title"
        type="text"
        :class="['form-input w-full', { 'border-red-500': form.errors.title }]"
        :disabled="form.processing"
      />
      <div v-if="form.errors.title" class="text-red-600 text-sm mt-1">
        {{ form.errors.title }}
      </div>
    </div>

    <div>
      <label for="body" class="block font-semibold mb-2">Body *</label>
      <textarea
        id="body"
        v-model="form.body"
        rows="15"
        :class="['form-input w-full', { 'border-red-500': form.errors.body }]"
        :disabled="form.processing"
      />
      <div v-if="form.errors.body" class="text-red-600 text-sm mt-1">
        {{ form.errors.body }}
      </div>
    </div>

    <label class="flex items-center">
      <input
        type="checkbox"
        v-model="form.published"
        class="mr-2"
        :disabled="form.processing"
      />
      <span>Publish immediately</span>
    </label>

    <div class="flex gap-4">
      <button
        type="submit"
        :disabled="form.processing"
        class="btn btn-primary"
      >
        {{ form.processing ? 'Saving...' : (isEdit ? 'Update' : 'Create') }}
      </button>
      <Link href="/articles" class="btn btn-secondary">Cancel</Link>
    </div>
  </form>
</template>
```

## Form Patterns

### `<Form>` Component (Recommended)

The `<Form>` component behaves like a classic HTML form but uses Inertia under the hood.

```vue
<script setup>
import { Form } from '@inertiajs/vue3'

const props = defineProps({
  article: Object
})
</script>

<template>
  <Form action="/articles" method="post">
    <input type="text" name="title" :defaultValue="article?.title || ''" />
    <div v-if="errors.title" class="error">{{ errors.title }}</div>

    <textarea name="body" :defaultValue="article?.body || ''" />
    <div v-if="errors.body" class="error">{{ errors.body }}</div>

    <input type="checkbox" name="published" value="1" :defaultChecked="article?.published" />

    <button type="submit">Create Article</button>
  </Form>
</template>
```

### `<Form>` with Slot Props

```vue
<script setup>
import { Form } from '@inertiajs/vue3'

const props = defineProps({
  article: Object
})
</script>

<template>
  <Form
    :action="article?.id ? `/articles/${article.id}` : '/articles'"
    :method="article?.id ? 'put' : 'post'"
    #default="{
      errors,
      hasErrors,
      processing,
      progress,
      wasSuccessful,
      recentlySuccessful,
      setError,
      clearErrors,
      resetAndClearErrors,
      defaults,
      isDirty,
      reset,
      submit
    }"
  >
    <input type="text" name="title" :defaultValue="article?.title || ''" />
    <div v-if="errors.title" class="error">{{ errors.title }}</div>

    <textarea name="body" :defaultValue="article?.body || ''" />
    <div v-if="errors.body" class="error">{{ errors.body }}</div>

    <button type="submit" :disabled="processing">
      {{ processing ? 'Saving...' : 'Save' }}
    </button>

    <div v-if="wasSuccessful" class="success">
      Article saved successfully!
    </div>

    <div v-if="isDirty" class="warning">
      You have unsaved changes
    </div>
  </Form>
</template>
```

### `<Form>` with Events

```vue
<script setup>
import { Form } from '@inertiajs/vue3'

function handleBefore(event) {
  console.log('Before submission:', event)
}

function handleStart(event) {
  console.log('Submission started:', event)
}

function handleProgress(event) {
  console.log('Progress:', event.detail.progress)
}

function handleSuccess(event) {
  console.log('Success:', event)
}

function handleError(event) {
  console.log('Error:', event)
}

function handleFinish(event) {
  console.log('Finished:', event)
}
</script>

<template>
  <Form
    action="/articles"
    method="post"
    @before="handleBefore"
    @start="handleStart"
    @progress="handleProgress"
    @success="handleSuccess"
    @error="handleError"
    @finish="handleFinish"
  >
    <input type="text" name="title" />
    <textarea name="body" />
    <button type="submit">Create Article</button>
  </Form>
</template>
```

### `<Form>` Reset Behavior

```vue
<script setup>
import { Form } from '@inertiajs/vue3'
</script>

<template>
  <!-- Reset entire form on success -->
  <Form action="/articles" method="post" resetOnSuccess>
    <input type="text" name="title" />
    <textarea name="body" />
    <button type="submit">Create</button>
  </Form>

  <!-- Reset specific fields on success -->
  <Form action="/articles" method="post" :resetOnSuccess="['title']">
    <input type="text" name="title" />
    <textarea name="body" />
    <button type="submit">Create</button>
  </Form>

  <!-- Reset on error -->
  <Form action="/articles" method="post" resetOnError>
    <input type="text" name="title" />
    <textarea name="body" />
    <button type="submit">Create</button>
  </Form>

  <!-- Set new defaults on success -->
  <Form action="/articles" method="post" setDefaultsOnSuccess>
    <input type="text" name="title" />
    <textarea name="body" />
    <button type="submit">Create</button>
  </Form>
</template>
```

### `<Form>` with Transform

```vue
<script setup>
import { Form } from '@inertiajs/vue3'

const props = defineProps({
  article: Object
})
</script>

<template>
  <Form
    :action="article?.id ? `/articles/${article.id}` : '/articles'"
    :method="article?.id ? 'put' : 'post'"
    :transform="(data) => ({
      ...data,
      tags: data.tags ? data.tags.split(',').map(t => t.trim()) : []
    })"
  >
    <input type="text" name="title" />
    <textarea name="body" />
    <input type="text" name="tags" placeholder="Ruby, Rails, Testing" />
    <button type="submit">Create Article</button>
  </Form>
</template>
```

### `<Form>` with Dotted Key Notation

```vue
<script setup>
import { Form } from '@inertiajs/vue3'
</script>

<template>
  <Form action="/users" method="post">
    <input type="text" name="user.name" />
    <input type="email" name="user.email" />
    <input type="text" name="user.skills[]" />
    <input type="text" name="address.street" />
    <input type="text" name="address.city" />
    <button type="submit">Create User</button>
  </Form>
</template>
```

### `<Form>` with File Uploads

```vue
<script setup>
import { Form } from '@inertiajs/vue3'

const props = defineProps({
  user: Object
})
</script>

<template>
  <Form
    :action="`/users/${user.id}`"
    method="post"
    #default="{ processing, progress }"
  >
    <input type="text" name="name" :defaultValue="user.name" />
    <input type="file" name="avatar" />

    <progress v-if="progress" :value="progress.percentage" max="100">
      {{ progress.percentage }}%
    </progress>

    <button type="submit" :disabled="processing">
      {{ processing ? 'Uploading...' : 'Update Profile' }}
    </button>
  </Form>
</template>
```

### `<Form>` with Options

```vue
<script setup>
import { Form } from '@inertiajs/vue3'

const props = defineProps({
  article: Object
})
</script>

<template>
  <Form
    :action="article?.id ? `/articles/${article.id}` : '/articles'"
    :method="article?.id ? 'put' : 'post'"
    errorBag="article"
    queryStringArrayFormat="indices"
    :headers="{ 'X-Custom-Header': 'value' }"
    :showProgress="false"
    disableWhileProcessing
    :options="{
      preserveScroll: true,
      preserveState: true,
      preserveUrl: true,
      replace: true,
      only: ['article', 'flash'],
      except: ['secret'],
      reset: ['page'],
    }"
  >
    <input type="text" name="title" />
    <textarea name="body" />
    <button type="submit">Save</button>
  </Form>
</template>
```

### useForm Helper (Advanced)

```vue
<script setup>
import { useForm } from '@inertiajs/vue3'

const props = defineProps({
  article: Object
})

const form = useForm({
  title: props.article?.title || '',
  body: props.article?.body || '',
  published: props.article?.published || false
})

function handleSubmit() {
  if (props.article?.id) {
    form.put(`/articles/${props.article.id}`, {
      preserveScroll: true,
      onSuccess: () => form.reset('password')
    })
  } else {
    form.post('/articles')
  }
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <input
      v-model="form.title"
    />
    <div v-if="form.errors.title" class="error">{{ form.errors.title }}</div>

    <textarea
      v-model="form.body"
    />
    <div v-if="form.errors.body" class="error">{{ form.errors.body }}</div>

    <label class="flex items-center">
      <input
        type="checkbox"
        v-model="form.published"
      />
      <span>Publish</span>
    </label>

    <button type="submit" :disabled="form.processing">
      {{ form.processing ? 'Saving...' : 'Save' }}
    </button>
  </form>
</template>
```

### useForm with Transform

```vue
<script setup>
import { useForm } from '@inertiajs/vue3'

const form = useForm({
  title: '',
  body: '',
  tags: ''
})

function handleSubmit() {
  form
    .transform(data => ({
      ...data,
      tags: data.tags.split(',').map(t => t.trim())
    }))
    .post('/articles')
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <input v-model="form.title" />
    <input v-model="form.tags" />
    <button type="submit">Create</button>
  </form>
</template>
```

### useForm with Reset and Clear Errors

```vue
<script setup>
import { useForm } from '@inertiajs/vue3'

const form = useForm({
  title: '',
  body: ''
})

function handleReset() {
  form.reset()
  form.reset('title')
}

function handleClearErrors() {
  form.clearErrors()
  form.clearErrors('title')
}

function handleResetAndClear() {
  form.resetAndClearErrors()
  form.resetAndClearErrors('title', 'body')
}
</script>

<template>
  <form>
    <input v-model="form.title" />
    <button type="button" @click="handleReset">Reset</button>
    <button type="button" @click="handleClearErrors">Clear Errors</button>
    <button type="button" @click="handleResetAndClear">Reset All</button>
  </form>
</template>
```

### useForm with Defaults

```vue
<script setup>
import { useForm } from '@inertiajs/vue3'

const props = defineProps({
  article: Object
})

const form = useForm({
  title: props.article?.title || '',
  body: props.article?.body || ''
})

function updateDefaults() {
  form.defaults()
  form.defaults('title', 'Updated Title')
  form.defaults({
    title: 'Updated Title',
    body: 'Updated Content'
  })
}
</script>

<template>
  <form>
    <input v-model="form.title" />
    <button type="button" @click="updateDefaults">Update Defaults</button>
  </form>
</template>
```

### useForm with Dirty State

```vue
<script setup>
import { useForm } from '@inertiajs/vue3'

const form = useForm({
  title: '',
  body: ''
})
</script>

<template>
  <form>
    <div v-if="form.isDirty" class="warning">
      You have unsaved changes
    </div>

    <input v-model="form.title" />
    <textarea v-model="form.body" />
  </form>
</template>
```

### useForm with File Upload and Progress

```vue
<script setup>
import { useForm } from '@inertiajs/vue3'

const props = defineProps({
  user: Object
})

const form = useForm({
  name: props.user.name,
  avatar: null
})

function handleFileSelect(event) {
  form.avatar = event.target.files[0]
}
</script>

<template>
  <form @submit.prevent="form.post(`/users/${props.user.id}`)">
    <input v-model="form.name" />
    <input
      type="file"
      @change="handleFileSelect"
    />

    <progress v-if="form.progress" :value="form.progress.percentage" max="100">
      {{ form.progress.percentage }}%
    </progress>

    <button type="submit" :disabled="form.processing">
      {{ form.processing ? 'Uploading...' : 'Update' }}
    </button>
  </form>
</template>
```

### useForm with Manual Error Setting

```vue
<script setup>
import { useForm } from '@inertiajs/vue3'

const form = useForm({
  title: '',
  body: ''
})

function handleClientValidation() {
  if (form.title.length < 5) {
    form.setError('title', 'Title must be at least 5 characters')
    return
  }

  form.clearErrors('title')
}

function handleSetMultipleErrors() {
  form.setError({
    title: 'Your error message for title field.',
    body: 'Some other error for body field.',
  })
}
</script>

<template>
  <form>
    <input
      v-model="form.title"
      @input="handleClientValidation"
    />
    <div v-if="form.errors.title" class="error">{{ form.errors.title }}</div>
    <button type="button" @click="handleSetMultipleErrors">
      Set Errors
    </button>
  </form>
</template>
```

### useForm with Success States

```vue
<script setup>
import { useForm } from '@inertiajs/vue3'

const form = useForm({
  title: '',
  body: ''
})
</script>

<template>
  <form>
    <input v-model="form.title" />

    <div v-if="form.wasSuccessful" class="success">
      Article saved successfully!
    </div>

    <div v-if="form.recentlySuccessful" class="success-temporary">
      Just saved!
    </div>

    <button type="submit" :disabled="form.processing">
      {{ form.processing ? 'Saving...' : 'Save' }}
    </button>
  </form>
</template>
```

## Composables

### useAuth Composable

```javascript
// app/frontend/composables/useAuth.js
import { computed } from 'vue'
import { usePage } from '@inertiajs/vue3'

export function useAuth() {
  const page = usePage()

  const user = computed(() => page.props.auth?.user)
  const isLoggedIn = computed(() => !!user.value)

  function can(action, resource) {
    return page.props.auth?.can?.(action, resource)
  }

  return {
    user,
    isLoggedIn,
    can
  }
}
```

```vue
<script setup>
import { useAuth } from '@/composables/useAuth'

const { user, isLoggedIn, can } = useAuth()
</script>

<template>
  <div v-if="isLoggedIn">
    Welcome, {{ user.name }}
    <button v-if="can('create', 'Article')">New Article</button>
  </div>
</template>
```

### useFlash Composable

```javascript
// app/frontend/composables/useFlash.js
import { computed, watch } from 'vue'
import { usePage } from '@inertiajs/vue3'

export function useFlash() {
  const page = usePage()

  const flash = computed(() => page.props.flash)

  function hasMessage(type) {
    return !!flash.value?.[type]
  }

  return {
    flash,
    hasMessage,
    success: computed(() => flash.value?.success),
    error: computed(() => flash.value?.error),
    notice: computed(() => flash.value?.notice)
  }
}
```

## Testing

### Component Testing (Vitest)

```javascript
import { mount } from '@vue/test-utils'
import Index from '@/pages/Articles/Index.vue'

describe('Articles Index', () => {
  const articles = [
    { id: 1, title: 'First', excerpt: 'Excerpt 1' },
    { id: 2, title: 'Second', excerpt: 'Excerpt 2' }
  ]

  it('renders articles', () => {
    const wrapper = mount(Index, {
      props: {
        articles,
        pagination: {},
        filters: {}
      }
    })

    expect(wrapper.text()).toContain('First')
    expect(wrapper.text()).toContain('Second')
  })

  it('handles search input', async () => {
    const wrapper = mount(Index, {
      props: {
        articles,
        pagination: {},
        filters: {}
      }
    })

    const input = wrapper.find('input[type="search"]')
    await input.setValue('test')

    expect(input.element.value).toBe('test')
  })
})
```
