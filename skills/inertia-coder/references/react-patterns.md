# Inertia.js React Patterns

## Table of Contents
- [37signals Philosophy in React](#37signals-philosophy-in-react)
- [Entry Point Setup](#entry-point-setup)
- [Page Components](#page-components)
- [Form Patterns](#form-patterns)
- [Advanced Patterns](#advanced-patterns)
- [Performance](#performance)
- [Testing](#testing)

## 37signals Philosophy in React

React components should be simple and delegate all business logic to Rails models. Components focus on rendering props and triggering actions.

### Key Principles

1. **Components are thin** - just render props from Rails
2. **No business logic in React** - all logic in Rails models
3. **Forms use server validation** - client validation is UX only
4. **Actions trigger Rails methods** - not JavaScript functions
5. **Optimistic UI** - update UI immediately, revert on error

### Component Example

```jsx
export default function ArticleCard({ article }) {
  return (
    <div className="article-card">
      <h2>{article.title}</h2>
      <p>{article.excerpt}</p>
      <div className="meta">
        <span>By {article.author.name}</span>
        <span>{article.publishable_status}</span>
      </div>
      <button onClick={() => post(`/articles/${article.id}/like`)}>
        Like ({article.likes_count})
      </button>
    </div>
  )
}
```

**Backend handles logic:**

```ruby
class Article < ApplicationRecord
  def like!(user)
    likes.find_or_create_by!(user: user)
    increment!(:likes_count)
  end
end
```

## Entry Point Setup

```javascript
// app/frontend/entrypoints/application.js
import { createInertiaApp } from '@inertiajs/react'
import { createRoot } from 'react-dom/client'
import '../styles/application.css'

createInertiaApp({
  resolve: name => {
    const pages = import.meta.glob('../pages/**/*.jsx', { eager: true })
    const page = pages[`../pages/${name}.jsx`]

    if (!page) {
      throw new Error(`Page not found: ${name}`)
    }

    return page
  },

  setup({ el, App, props }) {
    createRoot(el).render(<App {...props} />)
  },

  progress: {
    delay: 250,
    color: '#29d',
    includeCSS: true,
    showSpinner: true
  }
})
```

## Page Components

### Complete Index Page

```jsx
// app/frontend/pages/Articles/Index.jsx
import { Link, usePage, router } from '@inertiajs/react'
import { useState, useMemo } from 'react'
import debounce from 'lodash/debounce'
import AppLayout from '@/layouts/AppLayout'

export default function Index({ articles, pagination, filters }) {
  const { auth } = usePage().props
  const [search, setSearch] = useState(filters.search || '')

  const handleSearch = useMemo(
    () => debounce(value => {
      router.get('/articles', { search: value }, {
        preserveState: true,
        replace: true
      })
    }, 300),
    []
  )

  function handlePublish(article) {
    post(`/articles/${article.id}/publish`)
  }

  function handleArchive(article) {
    post(`/articles/${article.id}/archive`)
  }

  return (
    <div className="container mx-auto px-4">
      <div className="flex justify-between items-center mb-6">
        <h1 className="text-3xl font-bold">Articles</h1>
        {auth.can?.('create', 'Article') && (
          <Link href="/articles/new" className="btn btn-primary">
            New Article
          </Link>
        )}
      </div>

      <input
        type="search"
        value={search}
        onChange={e => {
          setSearch(e.target.value)
          handleSearch(e.target.value)
        }}
        placeholder="Search articles..."
        className="form-input w-full mb-6"
      />

      <div className="grid gap-4">
        {articles.map(article => (
          <div key={article.id} className="card">
            <Link href={`/articles/${article.id}`}>
              <h2 className="text-xl font-semibold">{article.title}</h2>
              <p className="text-gray-600">{article.excerpt}</p>
            </Link>
            <div className="flex justify-between items-center mt-4">
              <span className="text-sm text-gray-500">
                By {article.author.name} • {article.publishable_status}
              </span>
              <div className="flex gap-2">
                {article.publishable_status === 'draft' && (
                  <button
                    onClick={() => handlePublish(article)}
                    className="btn btn-sm btn-primary"
                  >
                    Publish
                  </button>
                )}
                {article.publishable_status === 'published' && (
                  <button
                    onClick={() => handleArchive(article)}
                    className="btn btn-sm btn-secondary"
                  >
                    Archive
                  </button>
                )}
              </div>
            </div>
          </div>
        ))}
      </div>

      {pagination.total_pages > 1 && (
        <Pagination pagination={pagination} />
      )}
    </div>
  )
}

Index.layout = page => <AppLayout>{page}</AppLayout>
```

### Complete Form Page

```jsx
// app/frontend/pages/Articles/Form.jsx
import { useForm, Link } from '@inertiajs/react'
import { useEffect } from 'react'

export default function Form({ article }) {
  const isEdit = !!article

  const { data, setData, post, put, processing, errors, reset } = useForm({
    title: article?.title || '',
    body: article?.body || '',
    excerpt: article?.excerpt || '',
    published: article?.published || false
  })

  function handleSubmit(e) {
    e.preventDefault()

    if (isEdit) {
      put(`/articles/${article.id}`, {
        preserveScroll: true,
        onSuccess: () => reset()
      })
    } else {
      post('/articles', { preserveScroll: true })
    }
  }

  // Auto-generate excerpt from body
  useEffect(() => {
    if (!data.excerpt && data.body) {
      setData('excerpt', data.body.slice(0, 200))
    }
  }, [data.body])

  return (
    <form onSubmit={handleSubmit} className="space-y-6 max-w-2xl">
      <div>
        <label htmlFor="title" className="block font-semibold mb-2">
          Title *
        </label>
        <input
          id="title"
          type="text"
          value={data.title}
          onChange={e => setData('title', e.target.value)}
          className={`form-input w-full ${errors.title ? 'border-red-500' : ''}`}
          disabled={processing}
        />
        {errors.title && (
          <div className="text-red-600 text-sm mt-1">{errors.title}</div>
        )}
      </div>

      <div>
        <label htmlFor="body" className="block font-semibold mb-2">
          Body *
        </label>
        <textarea
          id="body"
          value={data.body}
          onChange={e => setData('body', e.target.value)}
          rows="15"
          className={`form-input w-full ${errors.body ? 'border-red-500' : ''}`}
          disabled={processing}
        />
        {errors.body && (
          <div className="text-red-600 text-sm mt-1">{errors.body}</div>
        )}
      </div>

      <label className="flex items-center">
        <input
          type="checkbox"
          checked={data.published}
          onChange={e => setData('published', e.target.checked)}
          className="mr-2"
          disabled={processing}
        />
        <span>Publish immediately</span>
      </label>

      <div className="flex gap-4">
        <button
          type="submit"
          disabled={processing}
          className="btn btn-primary"
        >
          {processing ? 'Saving...' : (isEdit ? 'Update' : 'Create')}
        </button>
        <Link href="/articles" className="btn btn-secondary">
          Cancel
        </Link>
      </div>
    </form>
  )
}
```

## Form Patterns

### `<Form>` Component (Recommended)

The `<Form>` component behaves like a classic HTML form but uses Inertia under the hood to avoid full page reloads. This is the simplest way to get started with forms.

```jsx
import { Form } from '@inertiajs/react'

export default function ArticleForm({ article }) {
  return (
    <Form action="/articles" method="post">
      <input type="text" name="title" defaultValue={article?.title || ''} />
      {errors.title && <div className="error">{errors.title}</div>}

      <textarea name="body" defaultValue={article?.body || ''} />
      {errors.body && <div className="error">{errors.body}</div>}

      <input type="checkbox" name="published" value="1" defaultChecked={article?.published} />

      <button type="submit">Create Article</button>
    </Form>
  )
}
```

### `<Form>` with Slot Props

Access form state and methods through default slot props:

```jsx
import { Form } from '@inertiajs/react'

export default function ArticleForm({ article }) {
  return (
    <Form
      action={article?.id ? `/articles/${article.id}` : '/articles'}
      method={article?.id ? 'put' : 'post'}
      #default={({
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
      }) => (
        <>
          <input type="text" name="title" defaultValue={article?.title || ''} />
          {errors.title && <div className="error">{errors.title}</div>}

          <textarea name="body" defaultValue={article?.body || ''} />
          {errors.body && <div className="error">{errors.body}</div>}

          <button type="submit" disabled={processing}>
            {processing ? 'Saving...' : 'Save'}
          </button>

          {wasSuccessful && (
            <div className="success">
              Article saved successfully!
            </div>
          )}

          {isDirty && (
            <div className="warning">
              You have unsaved changes
            </div>
          )}
        </>
      )}
    />
  )
}
```

### `<Form>` with Events

Handle form submission events:

```jsx
import { Form } from '@inertiajs/react'

export default function ArticleForm({ article }) {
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

  return (
    <Form
      action="/articles"
      method="post"
      onBefore={handleBefore}
      onStart={handleStart}
      onProgress={handleProgress}
      onSuccess={handleSuccess}
      onError={handleError}
      onFinish={handleFinish}
    >
      <input type="text" name="title" />
      <textarea name="body" />
      <button type="submit">Create Article</button>
    </Form>
  )
}
```

### `<Form>` Reset Behavior

Automatically reset form on success or error:

```jsx
import { Form } from '@inertiajs/react'

export default function ArticleForm() {
  return (
    <>
      {/* Reset entire form on success */}
      <Form action="/articles" method="post" resetOnSuccess>
        <input type="text" name="title" />
        <textarea name="body" />
        <button type="submit">Create</button>
      </Form>

      {/* Reset specific fields on success */}
      <Form action="/articles" method="post" resetOnSuccess={['title']}>
        <input type="text" name="title" />
        <textarea name="body" />
        <button type="submit">Create</button>
      </Form>

      {/* Reset on error */}
      <Form action="/articles" method="post" resetOnError>
        <input type="text" name="title" />
        <textarea name="body" />
        <button type="submit">Create</button>
      </Form>

      {/* Set new defaults on success */}
      <Form action="/articles" method="post" setDefaultsOnSuccess>
        <input type="text" name="title" />
        <textarea name="body" />
        <button type="submit">Create</button>
      </Form>
    </>
  )
}
```

### `<Form>` with Transform

Modify form data before submission:

```jsx
import { Form } from '@inertiajs/react'

export default function ArticleForm({ article }) {
  return (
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
  )
}
```

### `<Form>` with Dotted Key Notation

Create nested objects from flat input names:

```jsx
import { Form } from '@inertiajs/react'

export default function UserForm() {
  return (
    <Form action="/users" method="post">
      <input type="text" name="user.name" />
      <input type="email" name="user.email" />
      <input type="text" name="user.skills[]" />
      <input type="text" name="address.street" />
      <input type="text" name="address.city" />
      <button type="submit">Create User</button>
    </Form>
  )
}

// Generates:
// {
//   user: { name: 'John', email: 'john@example.com', skills: ['Ruby'] },
//   address: { street: '123 Main St', city: 'Boston' }
// }
```

### `<Form>` with File Uploads

Handle file uploads with progress tracking:

```jsx
import { Form } from '@inertiajs/react'

export default function ProfileForm({ user }) {
  return (
    <Form
      action={`/users/${user.id}`}
      method="post"
      #default={({ processing, progress }) => (
        <>
          <input type="text" name="name" defaultValue={user.name} />
          <input type="file" name="avatar" />

          {progress && (
            <progress value={progress.percentage} max="100">
              {progress.percentage}%
            </progress>
          )}

          <button type="submit" disabled={processing}>
            {processing ? 'Uploading...' : 'Update Profile'}
          </button>
        </>
      )}
    />
  )
}
```

### `<Form>` with Options

Pass additional Inertia visit options:

```jsx
import { Form } from '@inertiajs/react'

export default function ArticleForm({ article }) {
  return (
    <Form
      action={article?.id ? `/articles/${article.id}` : '/articles'}
      method={article?.id ? 'put' : 'post'}
      errorBag="article"
      queryStringArrayFormat="indices"
      headers={{ 'X-Custom-Header': 'value' }}
      showProgress={false}
      disableWhileProcessing
      options={{
        preserveScroll: true,
        preserveState: true,
        preserveUrl: true,
        replace: true,
        only: ['article', 'flash'],
        except: ['secret'],
        reset: ['page'],
      }}
    >
      <input type="text" name="title" />
      <textarea name="body" />
      <button type="submit">Save</button>
    </Form>
  )
}
```

### useForm Helper (Advanced)

For programmatic control over form data and submission behavior:

```jsx
import { useForm } from '@inertiajs/react'

export default function ArticleForm({ article }) {
  const form = useForm({
    title: article?.title || '',
    body: article?.body || '',
    published: article?.published || false
  })

  function handleSubmit(e) {
    e.preventDefault()

    if (article?.id) {
      form.put(`/articles/${article.id}`, {
        preserveScroll: true,
        onSuccess: () => form.reset('password')
      })
    } else {
      form.post('/articles')
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={form.data.title}
        onChange={e => form.setData('title', e.target.value)}
      />
      {form.errors.title && <div className="error">{form.errors.title}</div>}

      <textarea
        value={form.data.body}
        onChange={e => form.setData('body', e.target.value)}
      />
      {form.errors.body && <div className="error">{form.errors.body}</div>}

      <input
        type="checkbox"
        checked={form.data.published}
        onChange={e => form.setData('published', e.target.checked)}
      />

      <button type="submit" disabled={form.processing}>
        {form.processing ? 'Saving...' : 'Save'}
      </button>
    </form>
  )
}
```

### useForm with Transform

```jsx
import { useForm } from '@inertiajs/react'

export default function ArticleForm() {
  const form = useForm({
    title: '',
    body: '',
    tags: ''
  })

  function handleSubmit(e) {
    e.preventDefault()

    form
      .transform(data => ({
        ...data,
        tags: data.tags.split(',').map(t => t.trim())
      }))
      .post('/articles')
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={form.data.title}
        onChange={e => form.setData('title', e.target.value)}
      />
      <input
        value={form.data.tags}
        onChange={e => form.setData('tags', e.target.value)}
      />
      <button type="submit">Create</button>
    </form>
  )
}
```

### useForm with Reset and Clear Errors

```jsx
import { useForm } from '@inertiajs/react'

export default function ArticleForm() {
  const form = useForm({
    title: '',
    body: ''
  })

  function handleReset() {
    form.reset()
    // Reset specific fields
    form.reset('title')
  }

  function handleClearErrors() {
    form.clearErrors()
    // Clear specific field errors
    form.clearErrors('title')
  }

  function handleResetAndClear() {
    form.resetAndClearErrors()
    form.resetAndClearErrors('title', 'body')
  }

  return (
    <form>
      <input
        value={form.data.title}
        onChange={e => form.setData('title', e.target.value)}
      />
      <button type="button" onClick={handleReset}>Reset</button>
      <button type="button" onClick={handleClearErrors}>Clear Errors</button>
      <button type="button" onClick={handleResetAndClear}>Reset All</button>
    </form>
  )
}
```

### useForm with Defaults

```jsx
import { useForm } from '@inertiajs/react'

export default function ArticleForm({ article }) {
  const form = useForm({
    title: article?.title || '',
    body: article?.body || ''
  })

  function updateDefaults() {
    // Set form's current values as new defaults
    form.defaults()

    // Update default value of a single field
    form.defaults('title', 'Updated Title')

    // Update default value of multiple fields
    form.defaults({
      title: 'Updated Title',
      body: 'Updated Content'
    })
  }

  return (
    <form>
      <input
        value={form.data.title}
        onChange={e => form.setData('title', e.target.value)}
      />
      <button type="button" onClick={updateDefaults}>Update Defaults</button>
    </form>
  )
}
```

### useForm with Dirty State

```jsx
import { useForm } from '@inertiajs/react'

export default function ArticleForm() {
  const form = useForm({
    title: '',
    body: ''
  })

  return (
    <form>
      {form.isDirty && (
        <div className="warning">
          You have unsaved changes
        </div>
      )}

      <input
        value={form.data.title}
        onChange={e => form.setData('title', e.target.value)}
      />
      <textarea
        value={form.data.body}
        onChange={e => form.setData('body', e.target.value)}
      />
    </form>
  )
}
```

### useForm with File Upload and Progress

```jsx
import { useForm } from '@inertiajs/react'

export default function ProfileForm({ user }) {
  const form = useForm({
    name: user.name,
    avatar: null
  })

  function handleFileSelect(e) {
    form.setData('avatar', e.target.files[0])
  }

  return (
    <form onSubmit={(e) => { e.preventDefault(); form.post(`/users/${user.id}`) }}>
      <input
        value={form.data.name}
        onChange={e => form.setData('name', e.target.value)}
      />
      <input
        type="file"
        onChange={handleFileSelect}
      />

      {form.progress && (
        <progress value={form.progress.percentage} max="100">
          {form.progress.percentage}%
        </progress>
      )}

      <button type="submit" disabled={form.processing}>
        {form.processing ? 'Uploading...' : 'Update'}
      </button>
    </form>
  )
}
```

### useForm with Manual Error Setting

```jsx
import { useForm } from '@inertiajs/react'

export default function ArticleForm() {
  const form = useForm({
    title: '',
    body: ''
  })

  function handleClientValidation() {
    if (form.data.title.length < 5) {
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

  return (
    <form>
      <input
        value={form.data.title}
        onChange={e => {
          form.setData('title', e.target.value)
          handleClientValidation()
        }}
      />
      {form.errors.title && <div className="error">{form.errors.title}</div>}
      <button type="button" onClick={handleSetMultipleErrors}>
        Set Errors
      </button>
    </form>
  )
}
```

### useForm with Success States

```jsx
import { useForm } from '@inertiajs/react'

export default function ArticleForm() {
  const form = useForm({
    title: '',
    body: ''
  })

  return (
    <form>
      <input
        value={form.data.title}
        onChange={e => form.setData('title', e.target.value)}
      />

      {form.wasSuccessful && (
        <div className="success">
          Article saved successfully!
        </div>
      )}

      {form.recentlySuccessful && (
        <div className="success-temporary">
          Just saved!
        </div>
      )}

      <button type="submit" disabled={form.processing}>
        {form.processing ? 'Saving...' : 'Save'}
      </button>
    </form>
  )
}
```

### Server Validation (Required)

All validation should happen on the server. Client-side validation is for UX only.

```ruby
class Article < ApplicationRecord
  validates :title, presence: true, length: { minimum: 5, maximum: 200 }
  validates :body, presence: true, length: { minimum: 100 }

  validate :validate_published_requirements

  private

  def validate_published_requirements
    return unless published?

    errors.add(:body, 'is required for published articles') if body.blank?
    errors.add(:excerpt, 'is required for published articles') if excerpt.blank?
  end
end
```

### Server-Side Response

```ruby
class ArticlesController < ApplicationController
  def create
    @article = Article.new(article_params)

    if @article.save
      redirect_to article_path(@article), notice: 'Article created successfully'
    else
      redirect_to new_article_path, inertia: { errors: @article.errors }
    end
  end

  def update
    @article = Article.find(params[:id])

    if @article.update(article_params)
      redirect_to article_path(@article), notice: 'Article updated successfully'
    else
      render inertia: 'Articles/Edit', props: {
        article: @article.as_inertia_prop,
        errors: @article.errors
      }
    end
  end

  private

  def article_params
    params.require(:article).permit(:title, :body, :excerpt, :published)
  end
end
```

**Backend validation (required):**

```ruby
class Article < ApplicationRecord
  validates :title, presence: true, length: { minimum: 5, maximum: 200 }
  validates :body, presence: true, length: { minimum: 100 }
  
  validate :validate_published_requirements

  private

  def validate_published_requirements
    return unless published?

    errors.add(:body, 'cannot be blank when published') if body.blank?
    errors.add(:excerpt, 'is required for published articles') if excerpt.blank?
  end
end
```

### Form with Transform

```jsx
const { data, setData, transform, post } = useForm({
  title: '',
  tags: ''
})

// Transform before submission
transform(data => ({
  ...data,
  tags: data.tags.split(',').map(t => t.trim())
}))
```

### Form Reset and Dirty State

```jsx
const { data, setData, isDirty, reset, clearErrors } = useForm({
  title: ''
})

// Check if form has unsaved changes
if (isDirty) {
  // Prompt user before leaving
}

// Reset to original values
reset()

// Reset specific fields
reset('title', 'body')

// Clear validation errors
clearErrors()
clearErrors('title')
```

### Delete with Confirmation

```jsx
import { router } from '@inertiajs/react'

function handleDelete(article) {
  if (confirm(`Delete "${article.title}"?`)) {
    router.delete(`/articles/${article.id}`, {
      preserveScroll: true
    })
  }
}
```

## Advanced Patterns

### Modal Windows

```jsx
import { useState } from 'react'
import { router } from '@inertiajs/react'

export default function Index({ articles, showModal, modalArticle }) {
  function openModal(article) {
    router.get(`/articles/${article.id}/modal`, {}, {
      preserveState: true,
      only: ['showModal', 'modalArticle']
    })
  }

  function closeModal() {
    router.get('/articles', {}, {
      preserveState: true,
      only: ['showModal', 'modalArticle']
    })
  }

  return (
    <>
      {articles.map(article => (
        <button key={article.id} onClick={() => openModal(article)}>
          Quick View
        </button>
      ))}

      {showModal && (
        <Modal onClose={closeModal}>
          <h2>{modalArticle.title}</h2>
          <p>{modalArticle.body}</p>
        </Modal>
      )}
    </>
  )
}
```

### Infinite Scrolling

```jsx
import { router } from '@inertiajs/react'
import { useEffect, useState, useRef } from 'react'

export default function InfiniteList({ articles, pagination }) {
  const [allArticles, setAllArticles] = useState(articles)
  const [loading, setLoading] = useState(false)
  const sentinel = useRef()

  function loadMore() {
    if (loading || !pagination.has_next_page) return

    setLoading(true)
    router.get(`/articles?page=${pagination.current_page + 1}`, {}, {
      preserveState: true,
      preserveScroll: true,
      only: ['articles', 'pagination'],
      onSuccess: (page) => {
        setAllArticles(prev => [...prev, ...page.props.articles])
        setLoading(false)
      }
    })
  }

  useEffect(() => {
    const observer = new IntersectionObserver(entries => {
      if (entries[0].isIntersecting) loadMore()
    })

    if (sentinel.current) observer.observe(sentinel.current)
    return () => observer.disconnect()
  }, [pagination])

  return (
    <div>
      {allArticles.map(article => (
        <ArticleCard key={article.id} article={article} />
      ))}

      {pagination.has_next_page && (
        <div ref={sentinel} className="py-4 text-center">
          {loading ? 'Loading...' : 'Scroll for more'}
        </div>
      )}
    </div>
  )
}
```

### Optimistic Updates

```jsx
import { router } from '@inertiajs/react'
import { useState } from 'react'

export default function LikeButton({ article }) {
  const [liked, setLiked] = useState(article.liked_by_current_user)
  const [count, setCount] = useState(article.likes_count)

  function toggleLike() {
    // Optimistic update
    setLiked(!liked)
    setCount(liked ? count - 1 : count + 1)

    router.post(`/articles/${article.id}/like`, {}, {
      preserveScroll: true,
      onError: () => {
        // Revert on error
        setLiked(liked)
        setCount(count)
      }
    })
  }

  return (
    <button onClick={toggleLike}>
      {liked ? '❤️' : '🤍'} {count}
    </button>
  )
}
```

## Performance

### Lazy Loading Pages

```javascript
// Lazy load instead of eager
createInertiaApp({
  resolve: name => {
    const pages = import.meta.glob('../pages/**/*.jsx')
    return pages[`../pages/${name}.jsx`]()
  }
})
```

### Partial Reloads

```ruby
# Rails controller - lazy props
def index
  render inertia: 'Articles/Index', props: {
    articles: -> { Article.all.as_json },
    categories: InertiaRails.lazy(-> { Category.all.as_json })
  }
end
```

```jsx
// React - request specific data
router.reload({ only: ['articles'] })
```

### Prefetching

```jsx
function ArticleLink({ article }) {
  return (
    <Link
      href={`/articles/${article.id}`}
      onMouseEnter={() => router.prefetch(`/articles/${article.id}`)}
    >
      {article.title}
    </Link>
  )
}
```

## Testing

### Component Testing

```javascript
// Vitest + React Testing Library
import { render, screen, fireEvent } from '@testing-library/react'
import Index from '@/pages/Articles/Index'

describe('Articles Index', () => {
  const articles = [
    { id: 1, title: 'First', excerpt: 'Excerpt 1' },
    { id: 2, title: 'Second', excerpt: 'Excerpt 2' }
  ]

  it('renders articles', () => {
    render(<Index articles={articles} pagination={{}} filters={{}} />)

    expect(screen.getByText('First')).toBeInTheDocument()
    expect(screen.getByText('Second')).toBeInTheDocument()
  })

  it('handles search', async () => {
    render(<Index articles={articles} pagination={{}} filters={{}} />)

    const input = screen.getByPlaceholderText('Search articles...')
    fireEvent.change(input, { target: { value: 'test' } })

    expect(input.value).toBe('test')
  })
})
```

### Integration Testing (RSpec)

```ruby
RSpec.describe "Articles", type: :system, js: true do
  it "creates article via Inertia form" do
    visit new_article_path

    fill_in "Title", with: "My Article"
    fill_in "Body", with: "Article content"
    click_button "Create"

    expect(page).to have_text("Article created")
  end
end
```
