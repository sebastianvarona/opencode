# Inertia.js Svelte Patterns

## Table of Contents
- [37signals Philosophy in Svelte](#37signals-philosophy-in-svelte)
- [Entry Point Setup](#entry-point-setup)
- [Page Components](#page-components)
- [Form Patterns](#form-patterns)
- [Stores](#stores)
- [Testing](#testing)

## 37signals Philosophy in Svelte

Svelte components should be simple and delegate all business logic to Rails models.

### Key Principles

1. **Components are thin** - just render props from Rails
2. **No business logic in Svelte** - all logic in Rails models
3. **Forms use server validation** - client validation is UX only
4. **Actions trigger Rails methods** - not JavaScript functions

### Component Example

```svelte
<script>
  import { router } from '@inertiajs/svelte'

  export let article

  function handlePublish() {
    router.post(`/articles/${article.id}/publish`)
  }
</script>

<div class="article-card">
  <h2>{article.title}</h2>
  <p>{article.excerpt}</p>
  <span>{article.publishable_status}</span>
  {#if article.publishable_status === 'draft'}
    <button on:click={handlePublish}>Publish</button>
  {/if}
</div>
```

## Entry Point Setup

```javascript
// app/frontend/entrypoints/application.js
import { createInertiaApp } from '@inertiajs/svelte'
import '../styles/application.css'

createInertiaApp({
  resolve: name => {
    const pages = import.meta.glob('../pages/**/*.svelte', { eager: true })
    return pages[`../pages/${name}.svelte`]
  },

  setup({ el, App }) {
    new App({ target: el })
  },

  progress: {
    color: '#29d'
  }
})
```

## Page Components

### Complete Index Page

```svelte
<!-- app/frontend/pages/Articles/Index.svelte -->
<script>
  import { Link, router, page } from '@inertiajs/svelte'
  import { debounce } from 'lodash'
  import AppLayout from '@/layouts/AppLayout.svelte'

  export let articles = []
  export let pagination = {}
  export let filters = {}

  $: auth = $page.props.auth

  let search = filters.search || ''

  const handleSearch = debounce((value) => {
    router.get('/articles', { search: value }, {
      preserveState: true,
      replace: true
    })
  }, 300)

  $: handleSearch(search)
</script>

<AppLayout>
  <div class="container mx-auto px-4">
    <div class="flex justify-between items-center mb-6">
      <h1 class="text-3xl font-bold">Articles</h1>
      {#if auth.can?.('create', 'Article')}
        <Link href="/articles/new" class="btn btn-primary">
          New Article
        </Link>
      {/if}
    </div>

    <input
      bind:value={search}
      type="search"
      placeholder="Search articles..."
      class="form-input w-full mb-6"
    />

    <div class="grid gap-4">
      {#each articles as article (article.id)}
        <Link
          href="/articles/{article.id}"
          class="card hover:shadow-lg transition"
        >
          <h2 class="text-xl font-semibold">{article.title}</h2>
          <p class="text-gray-600">{article.excerpt}</p>
        </Link>
      {:else}
        <p class="text-gray-500">No articles found</p>
      {/each}
    </div>
  </div>
</AppLayout>
```

### Form Page

```svelte
<!-- app/frontend/pages/Articles/Form.svelte -->
<script>
  import { useForm, Link } from '@inertiajs/svelte'

  export let article = null

  $: isEdit = !!article

  let form = useForm({
    title: article?.title || '',
    body: article?.body || '',
    excerpt: article?.excerpt || '',
    published: article?.published || false
  })

  function handleSubmit() {
    if (isEdit) {
      $form.put(`/articles/${article.id}`, {
        preserveScroll: true
      })
    } else {
      $form.post('/articles', {
        preserveScroll: true
      })
    }
  }

  // Auto-generate excerpt
  $: if (!$form.excerpt && $form.body) {
    $form.excerpt = $form.body.slice(0, 200)
  }
</script>

<form on:submit|preventDefault={handleSubmit} class="space-y-6 max-w-2xl">
  <div>
    <label for="title" class="block font-semibold mb-2">Title *</label>
    <input
      id="title"
      bind:value={$form.title}
      type="text"
      class="form-input w-full"
      class:border-red-500={$form.errors.title}
      disabled={$form.processing}
    />
    {#if $form.errors.title}
      <div class="text-red-600 text-sm mt-1">{$form.errors.title}</div>
    {/if}
  </div>

  <div>
    <label for="body" class="block font-semibold mb-2">Body *</label>
    <textarea
      id="body"
      bind:value={$form.body}
      rows="15"
      class="form-input w-full"
      class:border-red-500={$form.errors.body}
      disabled={$form.processing}
    />
    {#if $form.errors.body}
      <div class="text-red-600 text-sm mt-1">{$form.errors.body}</div>
    {/if}
  </div>

  <label class="flex items-center">
    <input
      type="checkbox"
      bind:checked={$form.published}
      class="mr-2"
      disabled={$form.processing}
    />
    <span>Publish immediately</span>
  </label>

  <div class="flex gap-4">
    <button
      type="submit"
      disabled={$form.processing}
      class="btn btn-primary"
    >
      {$form.processing ? 'Saving...' : (isEdit ? 'Update' : 'Create')}
    </button>
    <Link href="/articles" class="btn btn-secondary">Cancel</Link>
  </div>
</form>
```

## Form Patterns

### `<Form>` Component (Recommended)

The `<Form>` component behaves like a classic HTML form but uses Inertia under the hood.

```svelte
<script>
  import { Form } from '@inertiajs/svelte'

  export let article = null
</script>

<Form action="/articles" method="post">
  <input type="text" name="title" defaultValue={article?.title || ''} />
  {#if errors?.title}
    <div class="error">{errors.title}</div>
  {/if}

  <textarea name="body" defaultValue={article?.body || ''} />
  {#if errors?.body}
    <div class="error">{errors.body}</div>
  {/if}

  <input type="checkbox" name="published" value="1" defaultChecked={article?.published} />

  <button type="submit">Create Article</button>
</Form>
```

### `<Form>` with Slot Props

```svelte
<script>
  import { Form } from '@inertiajs/svelte'

  export let article = null
</script>

<Form
  action={article?.id ? `/articles/${article.id}` : '/articles'}
  method={article?.id ? 'put' : 'post'}
  let:errors
  let:hasErrors
  let:processing
  let:progress
  let:wasSuccessful
  let:recentlySuccessful
  let:setError
  let:clearErrors
  let:resetAndClearErrors
  let:defaults
  let:isDirty
  let:reset
  let:submit
>
  <input type="text" name="title" defaultValue={article?.title || ''} />
  {#if errors?.title}
    <div class="error">{errors.title}</div>
  {/if}

  <textarea name="body" defaultValue={article?.body || ''} />
  {#if errors?.body}
    <div class="error">{errors.body}</div>
  {/if}

  <button type="submit" disabled={processing}>
    {processing ? 'Saving...' : 'Save'}
  </button>

  {#if wasSuccessful}
    <div class="success">Article saved successfully!</div>
  {/if}

  {#if isDirty}
    <div class="warning">You have unsaved changes</div>
  {/if}
</Form>
```

### `<Form>` with Events

```svelte
<script>
  import { Form } from '@inertiajs/svelte'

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

<Form
  action="/articles"
  method="post"
  on:before={handleBefore}
  on:start={handleStart}
  on:progress={handleProgress}
  on:success={handleSuccess}
  on:error={handleError}
  on:finish={handleFinish}
>
  <input type="text" name="title" />
  <textarea name="body" />
  <button type="submit">Create Article</button>
</Form>
```

### `<Form>` Reset Behavior

```svelte
<script>
  import { Form } from '@inertiajs/svelte'
</script>

<!-- Reset entire form on success -->
<Form action="/articles" method="post" resetOnSuccess>
  <input type="text" name="title" />
  <textarea name="body" />
  <button type="submit">Create</button>
</Form>

<!-- Reset specific fields on success -->
<Form action="/articles" method="post" resetOnSuccess={['title']}>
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
```

### `<Form>` with Transform

```svelte
<script>
  import { Form } from '@inertiajs/svelte'

  export let article = null
</script>

<Form
  action={article?.id ? `/articles/${article.id}` : '/articles'}
  method={article?.id ? 'put' : 'post'}
  transform={(data) => ({
    ...data,
    tags: data.tags ? data.tags.split(',').map(t => t.trim()) : []
  })}
>
  <input type="text" name="title" />
  <textarea name="body" />
  <input type="text" name="tags" placeholder="Ruby, Rails, Testing" />
  <button type="submit">Create Article</button>
</Form>
```

### `<Form>` with Dotted Key Notation

```svelte
<script>
  import { Form } from '@inertiajs/svelte'
</script>

<Form action="/users" method="post">
  <input type="text" name="user.name" />
  <input type="email" name="user.email" />
  <input type="text" name="user.skills[]" />
  <input type="text" name="address.street" />
  <input type="text" name="address.city" />
  <button type="submit">Create User</button>
</Form>
```

### `<Form>` with File Uploads

```svelte
<script>
  import { Form } from '@inertiajs/svelte'

  export let user
</script>

<Form
  action={`/users/${user.id}`}
  method="post"
  let:processing
  let:progress
>
  <input type="text" name="name" defaultValue={user.name} />
  <input type="file" name="avatar" />

  {#if progress}
    <progress value={progress.percentage} max="100">
      {progress.percentage}%
    </progress>
  {/if}

  <button type="submit" disabled={processing}>
    {processing ? 'Uploading...' : 'Update Profile'}
  </button>
</Form>
```

### `<Form>` with Options

```svelte
<script>
  import { Form } from '@inertiajs/svelte'

  export let article = null
</script>

<Form
  action={article?.id ? `/articles/${article.id}` : '/articles'}
  method={article?.id ? 'put' : 'post'}
  errorBag="article"
  queryStringArrayFormat="indices"
  headers={JSON.stringify({ 'X-Custom-Header': 'value' })}
  showProgress={false}
  disableWhileProcessing
  options={JSON.stringify({
    preserveScroll: true,
    preserveState: true,
    preserveUrl: true,
    replace: true,
    only: ['article', 'flash'],
    except: ['secret'],
    reset: ['page'],
  })}
>
  <input type="text" name="title" />
  <textarea name="body" />
  <button type="submit">Save</button>
</Form>
```

### useForm Helper (Advanced)

```svelte
<script>
  import { useForm } from '@inertiajs/svelte'

  export let article = null

  let form = useForm({
    title: article?.title || '',
    body: article?.body || '',
    published: article?.published || false
  })

  function handleSubmit() {
    if (article?.id) {
      $form.put(`/articles/${article.id}`, {
        preserveScroll: true,
        onSuccess: () => $form.reset('password')
      })
    } else {
      $form.post('/articles')
    }
  }
</script>

<form on:submit|preventDefault={handleSubmit}>
  <input
    bind:value={$form.title}
  />
  {#if $form.errors.title}
    <div class="error">{$form.errors.title}</div>
  {/if}

  <textarea
    bind:value={$form.body}
  />
  {#if $form.errors.body}
    <div class="error">{$form.errors.body}</div>
  {/if}

  <label class="flex items-center">
    <input
      type="checkbox"
      bind:checked={$form.published}
    />
    <span>Publish</span>
  </label>

  <button type="submit" disabled={$form.processing}>
    {$form.processing ? 'Saving...' : 'Save'}
  </button>
</form>
```

### useForm with Transform

```svelte
<script>
  import { useForm } from '@inertiajs/svelte'

  let form = useForm({
    title: '',
    body: '',
    tags: ''
  })

  function handleSubmit() {
    $form
      .transform(data => ({
        ...data,
        tags: data.tags.split(',').map(t => t.trim())
      }))
      .post('/articles')
  }
</script>

<template>
  <form on:submit|preventDefault={handleSubmit}>
    <input bind:value={$form.title} />
    <input bind:value={$form.tags} />
    <button type="submit">Create</button>
  </form>
</template>
```

### useForm with Reset and Clear Errors

```svelte
<script>
  import { useForm } from '@inertiajs/svelte'

  let form = useForm({
    title: '',
    body: ''
  })

  function handleReset() {
    $form.reset()
    $form.reset('title')
  }

  function handleClearErrors() {
    $form.clearErrors()
    $form.clearErrors('title')
  }

  function handleResetAndClear() {
    $form.resetAndClearErrors()
    $form.resetAndClearErrors('title', 'body')
  }
</script>

<form>
  <input bind:value={$form.title} />
  <button type="button" on:click={handleReset}>Reset</button>
  <button type="button" on:click={handleClearErrors}>Clear Errors</button>
  <button type="button" on:click={handleResetAndClear}>Reset All</button>
</form>
```

### useForm with Defaults

```svelte
<script>
  import { useForm } from '@inertiajs/svelte'

  export let article = null

  let form = useForm({
    title: article?.title || '',
    body: article?.body || ''
  })

  function updateDefaults() {
    $form.defaults()
    $form.defaults('title', 'Updated Title')
    $form.defaults({
      title: 'Updated Title',
      body: 'Updated Content'
    })
  }
</script>

<form>
  <input bind:value={$form.title} />
  <button type="button" on:click={updateDefaults}>Update Defaults</button>
</form>
```

### useForm with Dirty State

```svelte
<script>
  import { useForm } from '@inertiajs/svelte'

  let form = useForm({
    title: '',
    body: ''
  })
</script>

<form>
  {#if $form.isDirty}
    <div class="warning">You have unsaved changes</div>
  {/if}

  <input bind:value={$form.title} />
  <textarea bind:value={$form.body} />
</form>
```

### useForm with File Upload and Progress

```svelte
<script>
  import { useForm } from '@inertiajs/svelte'

  export let user

  let form = useForm({
    name: user.name,
    avatar: null
  })

  function handleFileSelect(event) {
    $form.avatar = event.target.files[0]
  }
</script>

<form on:submit|preventDefault={() => $form.post(`/users/${user.id}`)}>
  <input bind:value={$form.name} />
  <input
    type="file"
    on:change={handleFileSelect}
  />

  {#if $form.progress}
    <progress value={$form.progress.percentage} max="100">
      {$form.progress.percentage}%
    </progress>
  {/if}

  <button type="submit" disabled={$form.processing}>
    {$form.processing ? 'Uploading...' : 'Update'}
  </button>
</form>
```

### useForm with Manual Error Setting

```svelte
<script>
  import { useForm } from '@inertiajs/svelte'

  let form = useForm({
    title: '',
    body: ''
  })

  function handleClientValidation() {
    if ($form.title.length < 5) {
      $form.setError('title', 'Title must be at least 5 characters')
      return
    }

    $form.clearErrors('title')
  }

  function handleSetMultipleErrors() {
    $form.setError({
      title: 'Your error message for title field.',
      body: 'Some other error for body field.',
    })
  }
</script>

<form>
  <input
    bind:value={$form.title}
    on:input={handleClientValidation}
  />
  {#if $form.errors.title}
    <div class="error">{$form.errors.title}</div>
  {/if}
  <button type="button" on:click={handleSetMultipleErrors}>
    Set Errors
  </button>
</form>
```

### useForm with Success States

```svelte
<script>
  import { useForm } from '@inertiajs/svelte'

  let form = useForm({
    title: '',
    body: ''
  })
</script>

<form>
  <input bind:value={$form.title} />

  {#if $form.wasSuccessful}
    <div class="success">Article saved successfully!</div>
  {/if}

  {#if $form.recentlySuccessful}
    <div class="success-temporary">Just saved!</div>
  {/if}

  <button type="submit" disabled={$form.processing}>
    {$form.processing ? 'Saving...' : 'Save'}
  </button>
</form>
```

## Stores

### Auth Store

```javascript
// app/frontend/stores/auth.js
import { derived } from 'svelte/store'
import { page } from '@inertiajs/svelte'

export const user = derived(page, $page => $page.props.auth?.user)
export const isLoggedIn = derived(user, $user => !!$user)

export function can(action, resource) {
  let result = false
  page.subscribe($page => {
    result = $page.props.auth?.can?.(action, resource)
  })()
  return result
}
```

```svelte
<script>
  import { user, isLoggedIn, can } from '@/stores/auth'
</script>

{#if $isLoggedIn}
  Welcome, {$user.name}
  {#if can('create', 'Article')}
    <button>New Article</button>
  {/if}
{/if}
```

### Flash Store

```javascript
// app/frontend/stores/flash.js
import { derived } from 'svelte/store'
import { page } from '@inertiajs/svelte'

export const flash = derived(page, $page => $page.props.flash || {})
export const success = derived(flash, $flash => $flash.success)
export const error = derived(flash, $flash => $flash.error)
export const notice = derived(flash, $flash => $flash.notice)
```

```svelte
<script>
  import { success, error } from '@/stores/flash'
</script>

{#if $success}
  <div class="alert alert-success">{$success}</div>
{/if}

{#if $error}
  <div class="alert alert-error">{$error}</div>
{/if}
```

## Layouts

### App Layout

```svelte
<!-- app/frontend/layouts/AppLayout.svelte -->
<script>
  import { Link, page } from '@inertiajs/svelte'

  $: auth = $page.props.auth
  $: flash = $page.props.flash
</script>

<div class="min-h-screen">
  <nav class="bg-white shadow">
    <div class="container mx-auto px-4 py-3">
      <Link href="/" class="font-bold">Home</Link>

      {#if auth.user}
        <span>{auth.user.name}</span>
        <Link href="/logout" method="delete">Logout</Link>
      {:else}
        <Link href="/login">Login</Link>
      {/if}
    </div>
  </nav>

  {#if flash.success}
    <div class="alert alert-success">{flash.success}</div>
  {/if}

  {#if flash.error}
    <div class="alert alert-error">{flash.error}</div>
  {/if}

  <main class="container mx-auto px-4 py-6">
    <slot />
  </main>
</div>
```

## Advanced Patterns

### Delete Confirmation

```svelte
<script>
  import { router } from '@inertiajs/svelte'

  export let article

  function handleDelete() {
    if (confirm(`Delete "${article.title}"?`)) {
      router.delete(`/articles/${article.id}`, {
        preserveScroll: true
      })
    }
  }
</script>

<button on:click={handleDelete} class="text-red-600">
  Delete
</button>
```

### Pagination Component

```svelte
<script>
  import { Link } from '@inertiajs/svelte'

  export let pagination
  export let baseUrl = '/articles'
</script>

{#if pagination.total_pages > 1}
  <div class="flex justify-center gap-2">
    {#if pagination.current_page > 1}
      <Link
        href="{baseUrl}?page={pagination.current_page - 1}"
        class="btn btn-secondary"
      >
        Previous
      </Link>
    {/if}

    {#each Array(pagination.total_pages) as _, i}
      <Link
        href="{baseUrl}?page={i + 1}"
        class="btn"
        class:btn-primary={i + 1 === pagination.current_page}
        class:btn-secondary={i + 1 !== pagination.current_page}
      >
        {i + 1}
      </Link>
    {/each}

    {#if pagination.current_page < pagination.total_pages}
      <Link
        href="{baseUrl}?page={pagination.current_page + 1}"
        class="btn btn-secondary"
      >
        Next
      </Link>
    {/if}
  </div>
{/if}
```

## Testing

### Component Testing

```javascript
import { render, screen } from '@testing-library/svelte'
import Index from '@/pages/Articles/Index.svelte'

describe('Articles Index', () => {
  const articles = [
    { id: 1, title: 'First', excerpt: 'Excerpt 1' },
    { id: 2, title: 'Second', excerpt: 'Excerpt 2' }
  ]

  it('renders articles', () => {
    render(Index, {
      props: {
        articles,
        pagination: {},
        filters: {}
      }
    })

    expect(screen.getByText('First')).toBeInTheDocument()
    expect(screen.getByText('Second')).toBeInTheDocument()
  })

  it('shows empty state', () => {
    render(Index, {
      props: {
        articles: [],
        pagination: {},
        filters: {}
      }
    })

    expect(screen.getByText('No articles found')).toBeInTheDocument()
  })
})
```
