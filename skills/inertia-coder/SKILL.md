---
name: inertia-coder
description: Build modern SPAs with Inertia.js and Rails using React, Vue, or Svelte. Use when creating Inertia pages, handling forms with useForm, managing shared props, or implementing client-side routing. Triggers on Inertia.js setup, SPA development, or React/Vue/Svelte with Rails.
---

# Inertia.js + Rails

Quick reference for building SPAs with Inertia.js + Rails following 37signals patterns.

**See `references/` directory for detailed guides on each topic.**

## When to Use This Skill

- Setting up Inertia.js with Rails
- Creating Inertia page components
- Handling forms with useForm or Form component
- Managing shared props and flash messages
- Client-side routing without API complexity
- File uploads with progress tracking
- Implementing 37signals patterns (rich domain models, minimal controllers, POROs)

## Quick Decision Tables

| Scenario | Pattern | Reference |
|----------|----------|-----------|
| Simple form, HTML-like behavior | `<Form>` component | `references/react-patterns.md` |
| Programmatic form control | `useForm` helper | `references/react-patterns.md` |
| Nested attributes (user.name) | Dotted notation in `<Form>` | `references/react-patterns.md` |
| File uploads with progress | Either pattern works | `references/react-patterns.md` |
| Complex domain operation | PORO as domain model | `references/37signals/poros-in-inertia.md` |
| Rich domain model logic | Concern-based organization | `references/37signals/models-in-inertia.md` |

| Framework | When to Choose | Reference |
|-----------|----------------|-----------|
| React | Existing React codebase, largest ecosystem | `references/react-patterns.md` |
| Vue | Preference for Composition API, simpler reactivity | `references/vue-patterns.md` |
| Svelte | Best performance, compile-time framework | `references/svelte-patterns.md` |

## Scope & Boundaries

**This skill covers:**
- Inertia.js patterns with Rails backend
- React, Vue, and Svelte frontend implementations
- 37signals/Rails-style architecture (rich domain models, minimal controllers, POROs)
- Form handling with `<Form>` and `useForm`
- Shared props and layouts
- Testing strategies (RSpec + Vitest)

**Requires additional skills for:**
- Rails deployment and configuration
- Database migrations and schema design
- Third-party integrations (Stripe, AWS, etc.)
- Authentication libraries (Devise, Sorcery, etc.)

## Common Gotchas

| ❌ Don't | ✅ Do | Why |
|-----------|-------|-----|
| `window.location.href = ...` | `router.visit()` or `<Link>` | Breaks SPA behavior |
| Mix HTML and Inertia responses | Consistent response type | Confuses Inertia middleware |
| Skip `includes` | Eager load associations | N+1 queries |
| Create service classes | Use rich domain models | Violates 37signals philosophy |
| Duplicate validation client-side | Server validation only | Redundant, creates bugs |
| Fetch data client-side | Server provides props | Defeats Inertia purpose |
| Use anemic domain models | Rich models with natural APIs | Poor code organization |
| Put business logic in components | Delegate to Rails models | Unmaintainable frontend |

**Additional pitfalls:**
- **Never** use `render json:` with Inertia - it won't work
- **Never** bypass Inertia router with `window.location` - breaks client state
- **Always** use `<Link>` instead of `<a>` - maintains SPA
- **Always** eager load associations in controllers - prevents N+1

## Quick Setup

```bash
# Add gems
gem 'inertia_rails'
gem 'vite_rails'

bundle install
rails inertia:install  # Choose: React, Vue, or Svelte
```

```ruby
# config/initializers/inertia_rails.rb
InertiaRails.configure do |config|
  config.version = ViteRuby.digest

  config.share do |controller|
    {
      auth: {
        user: controller.current_user&.as_json(only: [:id, :name, :email])
      },
      flash: controller.flash.to_hash
    }
  end
end
```

## Core Patterns

### Controller Pattern (Minimal)

```ruby
class ArticlesController < ApplicationController
  def index
    articles = Article.published.includes(:author).order(created_at: :desc)
    render inertia: 'Articles/Index', props: {
      articles: articles.map(&:as_inertia_prop)
    }
  end

  def create
    @article = Article.new(article_params)
    if @article.save
      redirect_to article_path(@article), notice: 'Article created'
    else
      redirect_to new_article_path, inertia: { errors: @article.errors }
    end
  end

  def publish
    @article = Article.find(params[:id])
    @article.publish!  # Business logic in model
    redirect_to @article, notice: 'Article published'
  end
end
```

### Rich Domain Model

```ruby
class Article < ApplicationRecord
  include Publishable, Archivable, Taggable

  validates :title, presence: true, length: { maximum: 200 }
  validates :body, presence: true, length: { maximum: 10_000 }

  def as_inertia_prop(options = {})
    as_json({
      only: [:id, :title, :excerpt, :created_at],
      methods: [:publishable_status, :read_time, :url],
      include: { author: { only: [:id, :name] } }
    }.deep_merge(options))
  end

  def publish!
    ActiveRecord::Base.transaction do
      update!(published: true, published_at: Time.current)
      create_activity!('published')
      notify_subscribers!
    end
  end
end
```

### React Page Component

```jsx
import { Link, usePage } from '@inertiajs/react'

export default function Index({ articles }) {
  const { auth } = usePage().props

  return (
    <div>
      <h1>Articles</h1>
      {articles.map(article => (
        <Link key={article.id} href={`/articles/${article.id}`}>
          <h2>{article.title}</h2>
          <p>{article.excerpt}</p>
        </Link>
      ))}
    </div>
  )
}
```

### Form Patterns

```jsx
// Simple: <Form> component (recommended)
import { Form } from '@inertiajs/react'

<Form action="/articles" method="post">
  <input type="text" name="title" defaultValue={article?.title || ''} />
  {errors.title && <div className="error">{errors.title}</div>}
  <input type="text" name="body" defaultValue={article?.body || ''} />
  {errors.body && <div className="error">{errors.body}</div>}
  <button type="submit">Create</button>
</Form>

// Advanced: useForm helper
import { useForm } from '@inertiajs/react'

const form = useForm({
  title: article?.title || '',
  body: article?.body || ''
})

function handleSubmit(e) {
  e.preventDefault()
  form.post('/articles')
}

<form onSubmit={handleSubmit}>
  <input value={form.data.title} onChange={e => form.setData('title', e.target.value)} />
  {form.errors.title && <div>{form.errors.title}</div>}
  <button disabled={form.processing}>{form.processing ? 'Saving...' : 'Create'}</button>
</form>
```

### Shared Layout

```jsx
import { Link, usePage } from '@inertiajs/react'

export default function AppLayout({ children }) {
  const { auth, flash } = usePage().props

  return (
    <div>
      <nav>
        <Link href="/">Home</Link>
        {auth.user ? <Link href="/logout" method="delete">Logout</Link> : <Link href="/login">Login</Link>}
      </nav>
      {flash.success && <div className="alert-success">{flash.success}</div>}
      <main>{children}</main>
    </div>
  )
}

// Assign to page: Index.layout = page => <AppLayout>{page}</AppLayout>
```

## 37signals Philosophy Key Points

1. **No application layer** - controllers talk to domain models directly
2. **Rich domain models** - models contain business logic (`article.publish!`)
3. **Concerns for organization** - compose behavior with concerns
4. **POROs for complexity** - delegate to POROs when justified
5. **Server validation** - validate on server, client validation is UX only

**Anti-patterns to avoid:**
- ❌ Service classes, interactors, use cases
- ❌ Anemic domain models (getter/setter only)
- ❌ Business logic in controllers or components
- ❌ Application layer between controllers and models

## Best Practices Summary

### DO
- Use `<Link>` instead of `<a>` tags
- Share common data via `inertia_share` (auth, flash)
- Validate on server - client validation is UX only
- Show loading states with `processing` prop
- Use layouts for consistent navigation
- Keep components thin - delegate logic to Rails models
- Use rich domain models with natural APIs
- Implement `as_inertia_prop` for consistent serialization
- Eager load associations (`includes(:author)`)
- Use concerns for model organization

### DON'T
- Use `window.location` - breaks SPA
- Create REST APIs - Inertia doesn't need them
- Fetch data client-side - server provides props
- Bypass Inertia router - breaks behavior
- Create service classes or interactors
- Put business logic in components
- Duplicate validation logic client-side
- Use anemic domain models
- Skip `includes` - causes N+1 queries
- Mix HTML and Inertia responses

## Detailed References

### 37signals Patterns
- `references/37signals/philosophy.md` - **Core Guide**: 37signals philosophy applied to Inertia.js
- `references/37signals/rails-patterns.md` - Rails patterns (controllers, models, concerns, validation)
- `references/37signals/models-in-inertia.md` - Rich domain models, `as_inertia_prop` pattern
- `references/37signals/controllers-in-inertia.md` - Minimal controllers, lazy props, error handling
- `references/37signals/poros-in-inertia.md` - POROs as domain models (form objects, query objects, value objects)

### Framework-Specific Patterns
- `references/react-patterns.md` - React hooks, `<Form>` vs `useForm`, advanced patterns, optimization
- `references/vue-patterns.md` - Vue 3 Composition API, `<Form>` component, useForm, composables
- `references/svelte-patterns.md` - Svelte stores, `<Form>` component, useForm, layouts

### Testing
- `references/testing.md` - Backend (RSpec) and frontend (Vitest) testing strategies with Inertia Rails matchers
