# Controllers in Inertia.js Context

This guide covers how to write minimal, effective controllers that work seamlessly with Inertia.js following 37signals conventions.

## Table of Contents
- [Minimal Controller Principle](#minimal-controller-principle)
- [CRUD Patterns](#crud-patterns)
- [Shared Props](#shared-props)
- [Error Handling](#error-handling)
- [Redirect Patterns](#redirect-patterns)
- [Partial Updates](#partial-updates)
- [Lazy Loading](#lazy-loading)
- [Performance](#performance)

## Minimal Controller Principle

Controllers should be thin - just prepare props and render Inertia pages. Business logic belongs in models.

### The 37signals Way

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
end
```

### Wrong Way (Too Much Logic)

```ruby
class ArticlesController < ApplicationController
  def create
    @article = Article.new(article_params)
    
    # Business logic in controller - WRONG
    if @article.title.present? && @article.body.present? && @article.author.active?
      if @article.title.length < 200
        @article.save!
        NotificationJob.perform_later(@article)
        redirect_to @article, notice: 'Article created'
      else
        redirect_to new_article_path, inertia: { errors: { title: ['Too long'] } }
      end
    else
      redirect_to new_article_path, inertia: { errors: @article.errors }
    end
  end
end
```

## CRUD Patterns

### Index with Pagination and Filtering

```ruby
class ArticlesController < ApplicationController
  def index
    articles = build_articles_query
    pagination = pagination_data(articles)
    
    render inertia: 'Articles/Index', props: {
      articles: articles.map(&:as_inertia_prop),
      pagination: pagination,
      filters: current_filters
    }
  end

  private

  def build_articles_query
    query = Article.published.includes(:author, :category, :tags)
    query = apply_search(query)
    query = apply_filters(query)
    query = apply_sorting(query)
    query.page(params[:page]).per(25)
  end

  def apply_search(query)
    return query if params[:search].blank?
    query.search(params[:search])
  end

  def apply_filters(query)
    query = query.where(category_id: params[:category_id]) if params[:category_id].present?
    query = query.by_author_id(params[:author_id]) if params[:author_id].present?
    query
  end

  def apply_sorting(query)
    case params[:sort]
    when 'oldest'
      query.order(created_at: :asc)
    when 'popular'
      query.order(likes_count: :desc)
    else
      query.order(created_at: :desc)
    end
  end

  def pagination_data(articles)
    {
      current_page: articles.current_page,
      total_pages: articles.total_pages,
      total_count: articles.total_count,
      next_page: articles.next_page,
      prev_page: articles.prev_page,
      has_next_page: !articles.last_page?,
      has_prev_page: articles.current_page > 1
    }
  end

  def current_filters
    {
      search: params[:search],
      category_id: params[:category_id],
      author_id: params[:author_id],
      sort: params[:sort]
    }.compact
  end
end
```

### Show with Associations

```ruby
class ArticlesController < ApplicationController
  def show
    article = Article.includes(:author, :comments, :tags, :category).find(params[:id])
    
    authorize! :read, article
    
    render inertia: 'Articles/Show', props: {
      article: article.as_inertia_prop(include_body: true),
      comments: article.comments.includes(:author).map(&:as_inertia_prop),
      related_articles: article.related_articles(limit: 5).map(&:as_inertia_prop)
    }
  end
end
```

### Create with Error Handling

```ruby
class ArticlesController < ApplicationController
  def create
    @article = Article.new(article_params.merge(author: current_user))
    
    if @article.save
      redirect_to article_path(@article), notice: 'Article created successfully'
    else
      redirect_to new_article_path, inertia: { errors: @article.errors }
    end
  end

  private

  def article_params
    params.require(:article).permit(:title, :body, :excerpt, :published, :category_id, tag_names: [])
  end
end
```

### Update with Versioning

```ruby
class ArticlesController < ApplicationController
  def update
    @article = Article.find(params[:id])
    
    authorize! :update, @article
    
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
    params.require(:article).permit(:title, :body, :excerpt, :published, :category_id, tag_names: [])
  end
end
```

### Destroy with Confirmation

```ruby
class ArticlesController < ApplicationController
  def destroy
    @article = Article.find(params[:id])
    
    authorize! :destroy, @article
    
    if @article.can_destroy?
      @article.destroy!
      redirect_to articles_path, notice: 'Article deleted successfully'
    else
      redirect_to @article, alert: 'Cannot delete published article'
    end
  end
end
```

## Shared Props

### Global Shared Props (Config)

```ruby
# config/initializers/inertia_rails.rb
InertiaRails.configure do |config|
  config.version = ViteRuby.digest

  config.share do |controller|
    {
      version: Rails.env,
      flash: controller.flash.to_hash
    }
  end
end
```

### Controller-Level Shared Props

```ruby
class ArticlesController < ApplicationController
  inertia_share do
    {
      categories: Category.all.as_json(only: [:id, :name, :slug]),
      popular_tags: Tag.popular.limit(10).as_json(only: [:id, :name, :slug])
    }
  end

  inertia_share if: -> { current_user&.admin? } do
    {
      admin_panel: true,
      all_categories: Category.all.as_json
    }
  end

  inertia_share only: [:index] do
    {
      featured_articles: Article.featured.limit(3).map(&:as_inertia_prop)
    }
  end
end
```

### Conditional Props

```ruby
class ArticlesController < ApplicationController
  def show
    article = Article.find(params[:id])
    props = { article: article.as_inertia_prop }
    
    if current_user&.can?(:edit, article)
      props[:editable] = true
      props[:edit_url] = edit_article_path(article)
    end

    if current_user&.admin?
      props[:admin_panel] = true
      props[:analytics] = article.analytics
    end

    render inertia: 'Articles/Show', props: props
  end
end
```

## Error Handling

### Controller-Level Error Handling

```ruby
class ApplicationController < ActionController::Base
  rescue_from ActiveRecord::RecordNotFound, with: :not_found
  rescue_from ActiveRecord::RecordInvalid, with: :unprocessable_entity
  rescue_from ActiveRecord::RecordNotSaved, with: :unprocessable_entity
  rescue_from Pundit::NotAuthorizedError, with: :not_authorized

  private

  def not_found(exception)
    logger.info "Record not found: #{exception.message}"
    
    render inertia: 'Errors/NotFound', 
           status: :not_found, 
           props: {
             message: 'Resource not found',
             path: request.path
           }
  end

  def unprocessable_entity(exception)
    logger.warn "Validation failed: #{exception.message}"
    
    render inertia: 'Errors/Unprocessable', 
           status: :unprocessable_entity, 
           props: {
             message: exception.message,
             errors: exception.record&.errors || {},
             model: exception.class.to_s
           }
  end

  def not_authorized(exception)
    render inertia: 'Errors/Forbidden',
           status: :forbidden,
           props: {
             message: 'You are not authorized to perform this action',
             reason: exception.message
           }
  end
end
```

### Form Error Handling

```ruby
class ArticlesController < ApplicationController
  def create
    @article = Article.new(article_params)
    
    if @article.save
      redirect_to article_path(@article), notice: 'Article created successfully'
    else
      respond_to do |format|
        format.html { redirect_to new_article_path, inertia: { errors: @article.errors } }
        format.json { render json: { errors: @article.errors }, status: :unprocessable_entity }
      end
    end
  end

  def update
    @article = Article.find(params[:id])
    
    if @article.update(article_params)
      redirect_to article_path(@article), notice: 'Article updated successfully'
    else
      respond_to do |format|
        format.inertia do
          render inertia: 'Articles/Edit', props: {
            article: @article.as_inertia_prop,
            errors: @article.errors
          }
        end
        format.json { render json: { errors: @article.errors }, status: :unprocessable_entity }
      end
    end
  end
end
```

## Redirect Patterns

### Success Redirects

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
end
```

### Error Redirects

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
end
```

### Conditional Redirects

```ruby
class ArticlesController < ApplicationController
  def publish
    @article = Article.find(params[:id])
    
    @article.publish!
    
    if params[:return_to]
      redirect_to params[:return_to], notice: 'Article published'
    else
      redirect_to @article, notice: 'Article published'
    end
  end
end
```

## Partial Updates

### Update Single Field

```ruby
class ArticlesController < ApplicationController
  def publish
    @article = Article.find(params[:id])
    
    @article.publish!
    
    respond_to do |format|
      format.inertia do
        redirect_to @article, notice: 'Article published'
      end
      format.turbo_stream
      format.json { render json: @article.as_inertia_prop }
    end
  end
end
```

### Batch Operations

```ruby
class ArticlesController < ApplicationController
  def batch_publish
    articles = Article.where(id: params[:article_ids])
    
    articles.each(&:publish!)
    
    redirect_to articles_path, notice: "#{articles.count} articles published"
  end

  def batch_archive
    articles = Article.where(id: params[:article_ids])
    
    articles.each(&:archive!)
    
    redirect_to articles_path, notice: "#{articles.count} articles archived"
  end
end
```

## Lazy Loading

### Lazy Props

```ruby
class ArticlesController < ApplicationController
  def show
    article = Article.find(params[:id])
    
    render inertia: 'Articles/Show', props: {
      article: article.as_json(only: [:id, :title, :excerpt]),
      body: InertiaRails.lazy(-> { article.body }),
      comments: InertiaRails.lazy(-> {
        article.comments.includes(:author).as_json(
          only: [:id, :body, :created_at],
          include: {
            author: { only: [:id, :name, :avatar_url] }
          }
        )
      }),
      related_articles: InertiaRails.lazy(-> {
        article.related_articles(limit: 5).as_json(
          only: [:id, :title, :excerpt]
        )
      })
    }
  end
end
```

### Conditional Lazy Loading

```ruby
class ArticlesController < ApplicationController
  def show
    article = Article.find(params[:id])
    props = { article: article.as_json(only: [:id, :title, :excerpt]) }
    
    props[:body] = InertiaRails.lazy(-> { article.body })
    
    if params[:include_comments]
      props[:comments] = InertiaRails.lazy(-> {
        article.comments.includes(:author).as_json(
          only: [:id, :body, :created_at]
        )
      })
    end

    render inertia: 'Articles/Show', props: props
  end
end
```

## Performance

### Eager Loading

```ruby
class ArticlesController < ApplicationController
  def index
    articles = Article.published
      .includes(:author, :category, :tags)
      .order(created_at: :desc)
      .page(params[:page])
      .per(25)

    render inertia: 'Articles/Index', props: {
      articles: articles.map(&:as_inertia_prop),
      pagination: pagination_data(articles)
    }
  end

  def show
    article = Article.includes(:author, :comments, :tags, :category).find(params[:id])
    
    render inertia: 'Articles/Show', props: {
      article: article.as_inertia_prop(include_body: true),
      comments: article.comments.includes(:author).map(&:as_inertia_prop)
    }
  end
end
```

### Counter Caching

```ruby
class ArticlesController < ApplicationController
  def index
    articles = Article.published
      .includes(:author, :category)
      .order(created_at: :desc)
      .page(params[:page])
      .per(25)

    render inertia: 'Articles/Index', props: {
      articles: articles.map do |article|
        article.as_json(
          only: [:id, :title, :excerpt, :created_at],
          methods: [:comments_count, :likes_count],
          include: {
            author: { only: [:id, :name, :avatar_url] },
            category: { only: [:id, :name, :slug] }
          }
        )
      end
    }
  end
end
```

### Fragment Caching

```ruby
class ArticlesController < ApplicationController
  def show
    @article = Article.includes(:author, :comments, :tags).find(params[:id])

    render inertia: 'Articles/Show', props: {
      article: @article.as_inertia_prop,
      content: Rails.cache.fetch("article/#{@article.id}/content", expires_in: 1.hour) do
        @article.render_content
      end
    }
  end
end
```

## Domain Method Invocation

```ruby
class ArticlesController < ApplicationController
  def publish
    @article = Article.find(params[:id])
    @article.publish!
    
    redirect_to @article, notice: 'Article published'
  end

  def archive
    @article = Article.find(params[:id])
    @article.archive!
    
    redirect_to @article, notice: 'Article archived'
  end

  def like
    @article = Article.find(params[:id])
    @article.like!(current_user)
    
    redirect_to @article, notice: 'Liked'
  end

  def unlike
    @article = Article.find(params[:id])
    @article.unlike!(current_user)
    
    redirect_to @article, notice: 'Unliked'
  end
end
```

## Nested Resources

```ruby
class Article::CommentsController < ApplicationController
  before_action :set_article

  def index
    comments = @article.comments.includes(:author).page(params[:page])
    
    render inertia: 'Comments/Index', props: {
      article: @article.as_json(only: [:id, :title]),
      comments: comments.map(&:as_inertia_prop),
      pagination: pagination_data(comments)
    }
  end

  def create
    @comment = @article.comments.build(comment_params)
    @comment.author = current_user
    
    if @comment.save
      redirect_to article_path(@article, anchor: "comment-#{@comment.id}"), 
                  notice: 'Comment added'
    else
      redirect_to article_path(@article), inertia: { errors: @comment.errors }
    end
  end

  private

  def set_article
    @article = Article.find(params[:article_id])
  end

  def comment_params
    params.require(:comment).permit(:body)
  end

  def pagination_data(comments)
    {
      current_page: comments.current_page,
      total_pages: comments.total_pages,
      total_count: comments.total_count
    }
  end
end
```

## Best Practices

### DO

- Keep controllers minimal and focused
- Push business logic to models
- Use rich domain models
- Render Inertia pages with props
- Use proper error handling
- Eager load associations
- Use pagination for large collections
- Implement proper authorization
- Use concerns for shared controller behavior

### DON'T

- Put business logic in controllers
- Create service classes or interactors
- Create application layer between controllers and models
- Skip eager loading
- Return entire models as props
- Mix HTML and Inertia responses in same action
- Skip error handling
- Over-fetch data in props

## Reference Implementation

For complete examples, see:

- `app/controllers/articles_controller.rb` - Full CRUD implementation
- `app/controllers/boosts_controller.rb` - Simple CRUD from Basecamp
- `app/controllers/boxes/designations_controller.rb` - Domain method invocation from HEY
