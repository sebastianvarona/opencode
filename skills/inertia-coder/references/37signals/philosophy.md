# 37signals Philosophy for Inertia.js

## Core Principles

### Vanilla Rails is Plenty

At 37signals, we believe vanilla Rails with its default architecture is sufficient for building maintainable, large-scale applications. This philosophy extends naturally to Inertia.js applications.

### Key Differences from Traditional DDD

| Traditional DDD | 37signals Approach |
|---------------|-------------------|
| Separate application and domain layers | Combined - rich domain models |
| Services, interactors, commands | Direct model method calls |
| Controllers → Application Layer → Domain | Controllers → Domain Models directly |
| Anemic domain models | Rich domain models |
| Stateless services | Stateful domain objects with concerns |

### The 37signals Way

**We don't separate application and domain layers.** Domain models (both ActiveRecords and POROs) expose public interfaces invoked directly from controllers or jobs.

**Controllers access domain models directly.** For simple CRUD, we access models directly. For more complex operations, we call methods exposed by domain models.

**Rich domain models.** We build rich domain models with natural APIs. Models feel like application APIs themselves.

### Why This Works with Inertia.js

Inertia.js bridges server-side Rails and client-side frameworks (React/Vue/Svelte) by:

1. **Server renders initial page** with props from models
2. **Client-side navigation** fetches new props from controllers
3. **No API layer needed** - controllers return props directly

This aligns perfectly with 37signals' philosophy:
- Controllers stay minimal - just prepare and pass props
- Models handle all business logic
- Components just render props and trigger actions

## Core Patterns

### 1. Minimal Controllers with Direct Model Access

```ruby
class ArticlesController < ApplicationController
  def index
    articles = Article.published.order(created_at: :desc)
    
    render inertia: 'Articles/Index', props: {
      articles: articles.as_json(only: [:id, :title, :excerpt])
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

  def update
    @article = Article.find(params[:id])
    
    if @article.update(article_params)
      redirect_to article_path(@article), notice: 'Article updated'
    else
      render inertia: 'Articles/Edit', props: {
        article: @article.as_json,
        errors: @article.errors
      }
    end
  end
end
```

### 2. Rich Domain Models with Concerns

```ruby
class Article < ApplicationRecord
  include Publishable, Archivable, Taggable
  
  def publish!
    update!(published: true, published_at: Time.current)
  end

  def archive!
    update!(archived: true, archived_at: Time.current)
  end

  def add_tag(tag_name)
    tags.find_or_create_by!(name: tag_name)
  end
end

module Article::Publishable
  extend ActiveSupport::Concern

  included do
    scope :published, -> { where(published: true) }
    scope :draft, -> { where(published: false) }
  end
end
```

### 3. Complex Operations Delegate to POROs

```ruby
class Recording < ApplicationRecord
  include Incineratable, Copyable

  def incinerate
    Incineration.new(self).run
  end

  def copy_to(destination_bucket, parent: nil)
    copies.create! destination_bucket: bucket, destination_parent: parent
  end
end

module Recording::Incineratable
  def incinerate
    Incineration.new(self).run
  end
end

class Recording::Incineration
  def initialize(recording)
    @recording = recording
  end

  def run
    ActiveRecord::Base.transaction do
      @recording.update!(incinerated: true)
      @recording.comments.delete_all
      @recording.files.purge
    end
  end
end
```

### 4. POROs as Domain Models

```ruby
class Project::InvitationToken::Signup
  include ActiveModel::Model

  attr_accessor :name, :email_address, :password, :time_zone_name, :account

  validate :validate_email_address, :validate_identity

  def create_identity!
    ActiveRecord::Base.transaction do
      user = User.create!(
        name: name,
        email_address: email_address,
        password: password,
        time_zone_name: time_zone_name
      )
      
      account.memberships.create!(user: user, role: :member)
      
      user
    end
  end

  private

  def validate_email_address
    errors.add(:email_address, 'is invalid') unless email_address =~ /\A[^@]+@[^@]+\z/
  end
end
```

## Anti-Patterns to Avoid

### ❌ Application Services

```ruby
# DON'T: Create service classes
class ArticlePublishingService
  def self.execute(article_id)
    article = Article.find(article_id)
    article.update!(published: true)
    # publish to social media, send notifications, etc.
  end
end

class ArticlesController < ApplicationController
  def publish
    ArticlePublishingService.execute(params[:id])
    redirect_to article_path(params[:id])
  end
end
```

```ruby
# DO: Use rich domain models
class Article < ApplicationRecord
  include Publishable
end

class ArticlesController < ApplicationController
  def publish
    @article = Article.find(params[:id])
    @article.publish!
    redirect_to @article
  end
end
```

### ❌ Interactors/Use Cases

```ruby
# DON'T: Create interactors
class CreateArticleInteractor
  def self.call(params)
    Article.create!(params)
  end
end
```

```ruby
# DO: Use Active Record
class Article < ApplicationRecord
  validates :title, presence: true
  validates :body, presence: true
end

class ArticlesController < ApplicationController
  def create
    @article = Article.new(article_params)
    
    if @article.save
      redirect_to @article
    else
      render :new
    end
  end
end
```

### ❌ Anemic Domain Models

```ruby
# DON'T: Put business logic in controller or service
class ArticlesController < ApplicationController
  def publish
    @article = Article.find(params[:id])
    
    # Business logic in controller
    if @article.draft? && @article.author.active?
      @article.update!(published: true)
      ArticleNotificationJob.perform_later(@article)
    end
    
    redirect_to @article
  end
end
```

```ruby
# DO: Encapsulate in model
class Article < ApplicationRecord
  def publish!
    return unless can_publish?
    
    update!(published: true, published_at: Time.current)
    ArticleNotificationJob.perform_later(self)
  end

  def can_publish?
    draft? && author.active?
  end
end
```

## Inertia.js Integration Patterns

### Shared Props with 37signals Patterns

```ruby
# config/initializers/inertia_rails.rb
InertiaRails.configure do |config|
  config.version = ViteRuby.digest

  config.share do |controller|
    {
      auth: {
        user: controller.current_user&.as_json(only: [:id, :name, :email]),
        permissions: controller.current_user&.permissions
      },
      flash: controller.flash.to_hash
    }
  end
end
```

### Controller Patterns

```ruby
# Simple CRUD
class ArticlesController < ApplicationController
  def index
    articles = Article.published.includes(:author, :tags)
    
    render inertia: 'Articles/Index', props: {
      articles: articles.as_json(
        only: [:id, :title, :excerpt, :created_at],
        include: {
          author: { only: [:id, :name] },
          tags: { only: [:id, :name] }
        }
      )
    }
  end

  def show
    article = Article.includes(:author, :comments).find(params[:id])
    
    render inertia: 'Articles/Show', props: {
      article: article.as_json(
        only: [:id, :title, :body, :published_at],
        include: {
          author: { only: [:id, :name] },
          comments: {
            only: [:id, :body, :created_at],
            include: {
              author: { only: [:id, :name] }
            }
          }
        }
      )
    }
  end

  def create
    @article = Article.new(article_params)
    
    if @article.save
      redirect_to article_path(@article), notice: 'Article created successfully'
    else
      redirect_to new_article_path, inertia: { errors: @article.errors }
    end
  end
end
```

### Domain Model as Prop Source

```ruby
class Article < ApplicationRecord
  include Publishable, Archivable, Taggable
  
  def as_inertia_prop(options = {})
    as_json({
      only: [:id, :title, :excerpt, :published_at],
      methods: [:publishable_status, :archived_status],
      include: {
        author: { only: [:id, :name, :avatar_url] },
        tags: { only: [:id, :name, :slug] }
      }
    }.deep_merge(options))
  end

  def publishable_status
    published? ? 'published' : 'draft'
  end

  def archived_status
    archived? ? 'archived' : 'active'
  end
end
```

## Validation Patterns

### Server-Side Validation (Required)

```ruby
class Article < ApplicationRecord
  include ActiveModel::Validations

  validates :title, presence: true, length: { maximum: 200 }
  validates :body, presence: true, length: { maximum: 10_000 }
  validates :excerpt, length: { maximum: 500 }

  validate :validate_published_content

  private

  def validate_published_content
    if published? && body.blank?
      errors.add(:body, 'cannot be blank when published')
    end
  end
end
```

### Client-Side Validation (Optional, UX Only)

```jsx
// React component - client validation is for UX, not security
export default function ArticleForm({ article, errors }) {
  const { data, setData, post, put, processing } = useForm({
    title: article?.title || '',
    body: article?.body || ''
  })

  function handleSubmit(e) {
    e.preventDefault()
    
    if (data.title.length > 200) {
      alert('Title is too long')
      return
    }
    
    if (article?.id) {
      put(`/articles/${article.id}`)
    } else {
      post('/articles')
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={data.title}
        onChange={e => setData('title', e.target.value)}
        maxLength={200}
      />
      {errors.title && <div className="error">{errors.title}</div>}
      
      <textarea
        value={data.body}
        onChange={e => setData('body', e.target.value)}
      />
      {errors.body && <div className="error">{errors.body}</div>}
    </form>
  )
}
```

## Error Handling

### Rails-Level Error Handling

```ruby
class ApplicationController < ActionController::Base
  rescue_from ActiveRecord::RecordNotFound, with: :not_found
  rescue_from ActiveRecord::RecordInvalid, with: :unprocessable_entity

  private

  def not_found
    render inertia: 'Errors/NotFound', status: :not_found, props: {
      message: 'Resource not found'
    }
  end

  def unprocessable_entity(exception)
    render inertia: 'Errors/Unprocessable', status: :unprocessable_entity, props: {
      message: exception.message,
      errors: exception.record.errors
    }
  end
end
```

### Inertia-Specific Error Handling

```ruby
class ArticlesController < ApplicationController
  def create
    @article = Article.new(article_params)

    if @article.save
      redirect_to article_path(@article), notice: 'Article created'
    else
      respond_to do |format|
        format.html { redirect_to new_article_path, inertia: { errors: @article.errors } }
        format.json { render json: { errors: @article.errors }, status: :unprocessable_entity }
      end
    end
  end
end
```

## Common Gotchas

### Mistakes Agents Frequently Make

| ❌ Anti-Pattern | ✅ Correct Pattern | Why It Fails |
|----------------|-------------------|---------------|
| `ArticlePublishingService.execute(article)` | `article.publish!` | Violates 37signals philosophy - services are unnecessary |
| Logic in controller: `if @article.draft? && @article.author.active?` | `article.can_publish?` method in model | Business logic belongs in domain, not controllers |
| Anemic model with only getters/setters | Rich model with `publish!`, `archive!`, etc. | Poor encapsulation, code spread across layers |
| Validation duplicated in frontend | Server-side validation only | Creates inconsistency, double maintenance |
| `window.location.href = '/articles'` | `router.visit('/articles')` or `<Link>` | Breaks Inertia's SPA behavior, loses client state |
| `render json: { article: @article }` | `render inertia: 'Articles/Show', props: { article: @article.as_json }` | Inertia expects proper component/props response |
| Skipping `includes(:author)` | `Article.includes(:author)` | N+1 query problem kills performance |
| Mixing HTML and Inertia responses | Consistent response type in controller | Confuses Inertia middleware, breaks client |

### Inertia-Specific Pitfalls

1. **Never use `render json:` in Inertia controllers**
   ```ruby
   # ❌ WRONG
   def show
     render json: { article: @article }
   end

   # ✅ CORRECT
   def show
     render inertia: 'Articles/Show', props: { article: @article.as_json }
   end
   ```

2. **Never bypass Inertia router**
   ```jsx
   // ❌ WRONG - breaks SPA behavior
   window.location.href = '/articles'

   // ✅ CORRECT
   import { router } from '@inertiajs/react'
   router.visit('/articles')

   // OR use Link component
   import { Link } from '@inertiajs/react'
   <Link href="/articles">Articles</Link>
   ```

3. **Never mix response formats in same action**
   ```ruby
   # ❌ WRONG - confusing response
   def create
     if @article.save
       redirect_to @article  # HTML redirect
     else
       render inertia: 'New', props: { errors: @article.errors }  # Inertia response
     end
   end

   # ✅ CORRECT - consistent Inertia response
   def create
     if @article.save
       redirect_to @article, notice: 'Created'  # Works with Inertia
     else
       redirect_to new_article_path, inertia: { errors: @article.errors }  # Inertia redirect
     end
   end
   ```

4. **Never forget eager loading**
   ```ruby
   # ❌ WRONG - N+1 queries
   def index
     articles = Article.all
     render inertia: 'Index', props: { articles: articles.map(&:as_json) }
   end

   # ✅ CORRECT - eager loaded
   def index
     articles = Article.includes(:author, :category).all
     render inertia: 'Index', props: { articles: articles.map(&:as_inertia_prop) }
   end
   ```

5. **Never create services for simple CRUD**
   ```ruby
   # ❌ WRONG - unnecessary abstraction
   class ArticleCreationService
     def self.execute(params)
       Article.create!(params)
     end
   end

   # ✅ CORRECT - direct model access
   def create
     @article = Article.new(article_params)
     if @article.save
       redirect_to @article
     else
       render :new
     end
   end
   ```

## Best Practices

### DO

- Keep controllers minimal - just prepare and pass props
- Push business logic to models and concerns
- Use rich domain models with natural APIs
- Delegate complex operations to POROs
- Validate on server - client validation is UX only
- Use layouts for consistent UI structure
- Share common data via `inertia_share`
- Use `inertia_share` for auth, flash, feature flags

### DON'T

- Create service classes, interactors, or use cases
- Put business logic in controllers
- Create application layer between controllers and models
- Use anemic domain models
- Duplicate validation logic on client and server
- Create REST APIs just for Inertia
- Bypass Inertia router with `window.location`
- Create unnecessary POROs for simple operations

## Reference Implementation

For a complete example of these patterns, see:

- Basecamp: `app/models/recording.rb` - rich domain model with concerns
- HEY: `app/controllers/boxes/designations_controller.rb` - minimal controller
- Basecamp: `app/models/project/invitation_token/signup.rb` - PORO as domain model

## Further Reading

- [Vanilla Rails is plenty](https://dev.37signals.com/vanilla-rails-is-plenty/)
- [The Rails Delegated Type Pattern](https://dev.37signals.com/the-rails-delegated-type-pattern/)
- [Rails 7+ patterns](https://github.com/rails/rails)
