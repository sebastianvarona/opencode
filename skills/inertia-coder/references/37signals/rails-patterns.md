# Rails Patterns for Inertia.js

This guide covers Rails-specific patterns when using Inertia.js following 37signals conventions.

## Table of Contents
- [Controller Patterns](#controller-patterns)
- [Model Patterns](#model-patterns)
- [Concern Organization](#concern-organization)
- [Validation Patterns](#validation-patterns)
- [Error Handling](#error-handling)
- [Shared Props](#shared-props)
- [Performance](#performance)

## Controller Patterns

### Minimal Controller Principle

Controllers should be thin - just prepare props and render Inertia pages. Business logic belongs in models.

```ruby
class ArticlesController < ApplicationController
  def index
    articles = Article.published.order(created_at: :desc).includes(:author, :tags)
    
    render inertia: 'Articles/Index', props: {
      articles: articles.as_json(
        only: [:id, :title, :excerpt, :created_at],
        include: {
          author: { only: [:id, :name, :avatar_url] },
          tags: { only: [:id, :name, :slug] }
        }
      ),
      pagination: {
        current_page: articles.current_page,
        total_pages: articles.total_pages,
        total_count: articles.total_count
      },
      filters: params.slice(:search, :category, :author)
    }
  end

  def show
    article = Article.includes(:author, :comments, :tags).find(params[:id])
    
    render inertia: 'Articles/Show', props: {
      article: article.as_inertia_prop,
      comments: article.comments.includes(:author).as_json(
        only: [:id, :body, :created_at],
        include: {
          author: { only: [:id, :name, :avatar_url] }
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

  def destroy
    @article = Article.find(params[:id])
    
    if @article.can_destroy?
      @article.destroy!
      redirect_to articles_path, notice: 'Article deleted'
    else
      redirect_to article_path(@article), alert: 'Cannot delete published article'
    end
  end

  private

  def article_params
    params.require(:article).permit(:title, :body, :excerpt, :published, :category_id)
  end
end
```

### Nested Resource Controllers

```ruby
class Article::CommentsController < ApplicationController
  before_action :set_article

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
end
```

### Domain Method Invocation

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
end
```

## Model Patterns

### Rich Domain Models

```ruby
class Article < ApplicationRecord
  include Publishable, Archivable, Taggable, Searchable
  
  belongs_to :author, class_name: 'User'
  belongs_to :category, optional: true
  has_many :comments, -> { includes(:author).order(created_at: :desc) }, dependent: :destroy
  has_many :tags, through: :article_tags
  has_many :article_tags, dependent: :destroy

  validates :title, presence: true, length: { maximum: 200 }
  validates :body, presence: true, length: { maximum: 10_000 }
  validates :excerpt, length: { maximum: 500 }

  scope :published, -> { where(published: true) }
  scope :draft, -> { where(published: false) }
  scope :recent, -> { order(created_at: :desc) }
  scope :by_author, ->(author) { where(author: author) }
  scope :by_category, ->(category) { where(category: category) }

  def as_inertia_prop(options = {})
    as_json({
      only: [:id, :title, :excerpt, :body, :created_at, :updated_at],
      methods: [:publishable_status, :read_time, :url],
      include: {
        author: { only: [:id, :name, :avatar_url, :url] },
        category: { only: [:id, :name, :slug] },
        tags: { only: [:id, :name, :slug] },
        comments_count: { only: [:count] }
      }
    }.deep_merge(options))
  end

  def publish!
    ActiveRecord::Base.transaction do
      update!(published: true, published_at: Time.current)
      create_activity!('published')
      notify_subscribers!
    end
  end

  def archive!
    ActiveRecord::Base.transaction do
      update!(archived: true, archived_at: Time.current)
      comments.update_all(archived: true)
    end
  end

  def add_tag(tag_name)
    tag = Tag.find_or_create_by!(name: tag_name.downcase.strip)
    tags << tag unless tags.include?(tag)
  end

  def remove_tag(tag_name)
    tags.where(name: tag_name.downcase.strip).destroy_all
  end

  def read_time
    (body.split.size / 200.0).ceil
  end

  def url
    Rails.application.routes.url_helpers.article_path(self)
  end

  private

  def create_activity!(action)
    activities.create!(action: action, user: author)
  end

  def notify_subscribers!
    NotificationJob.perform_later(self, :published)
  end
end
```

## Concern Organization

### Article::Publishable

```ruby
module Article::Publishable
  extend ActiveSupport::Concern

  included do
    scope :published, -> { where(published: true) }
    scope :draft, -> { where(published: false) }
    
    scope :scheduled, -> { where.not(published_at: nil).where(published: false) }
    scope :with_upcoming_publication, -> { 
      scheduled.where('published_at > ?', Time.current) 
    }
  end

  def publish!
    ActiveRecord::Base.transaction do
      update!(published: true, published_at: Time.current)
      after_publish
    end
  end

  def schedule_publication!(date)
    update!(published: false, published_at: date)
  end

  def cancel_publication!
    update!(published: false, published_at: nil)
  end

  def published?
    published && published_at <= Time.current
  end

  def draft?
    !published
  end

  def publishable_status
    return 'published' if published?
    return 'scheduled' if published_at.present?
    'draft'
  end

  private

  def after_publish
    create_activity!('published')
    notify_subscribers!
    update_search_index!
  end
end
```

### Article::Archivable

```ruby
module Article::Archivable
  extend ActiveSupport::Concern

  included do
    scope :archived, -> { where(archived: true) }
    scope :active, -> { where(archived: false) }
  end

  def archive!
    ActiveRecord::Base.transaction do
      update!(archived: true, archived_at: Time.current)
      after_archive
    end
  end

  def unarchive!
    ActiveRecord::Base.transaction do
      update!(archived: false, archived_at: nil)
      after_unarchive
    end
  end

  def archived_status
    archived? ? 'archived' : 'active'
  end

  def can_destroy?
    draft? || archived?
  end

  private

  def after_archive
    comments.update_all(archived: true)
    remove_from_search_index!
  end

  def after_unarchive
    comments.update_all(archived: false) if was_active?
    update_search_index!
  end

  def was_active?
    archived_at_was.nil?
  end
end
```

### Article::Taggable

```ruby
module Article::Taggable
  extend ActiveSupport::Concern

  included do
    has_many :tags, through: :article_tags
    has_many :article_tags, dependent: :destroy
    
    scope :tagged_with, ->(tag_names) {
      joins(:tags).where(tags: { name: tag_names })
    }
  end

  def add_tag(tag_name)
    ActiveRecord::Base.transaction do
      tag = Tag.find_or_create_by!(name: tag_name.downcase.strip)
      tags << tag unless tags.include?(tag)
      tag.touch(:last_used_at)
    end
  end

  def add_tags(tag_names)
    tag_names.each { |name| add_tag(name) }
  end

  def remove_tag(tag_name)
    ActiveRecord::Base.transaction do
      tags.where(name: tag_name.downcase.strip).destroy_all
    end
  end

  def replace_tags(tag_names)
    ActiveRecord::Base.transaction do
      article_tags.destroy_all
      add_tags(tag_names)
    end
  end

  def tag_names
    tags.pluck(:name)
  end

  def tag_string
    tags.pluck(:name).join(', ')
  end

  def related_articles(limit: 5)
    Article.published
      .joins(:tags)
      .where(tags: { id: tag_ids })
      .where.not(id: id)
      .group(:id)
      .order('COUNT(tags.id) DESC')
      .limit(limit)
  end
end
```

### Article::Searchable

```ruby
module Article::Searchable
  extend ActiveSupport::Concern

  included do
    scope :search, ->(query) {
      return all if query.blank?
      
      query = "%#{query}%"
      where('title ILIKE ? OR body ILIKE ?', query, query)
    }
  end

  def self.full_text_search(query)
    return none if query.blank?

    search(query).published
  end

  def extract_keywords
    body.scan(/\b\w{4,}\b/).group_by(&:itself).transform_values(&:size).sort_by { |_, count| -count }
  end
end
```

## Validation Patterns

### Server-Side Validation (Required)

```ruby
class Article < ApplicationRecord
  include ActiveModel::Validations

  validates :title, presence: { message: "can't be blank" }, length: { 
    maximum: 200,
    too_long: "is too long (maximum is %{count} characters)"
  }
  
  validates :body, presence: true, length: { 
    maximum: 10_000,
    too_long: "is too long (maximum is %{count} characters)"
  }
  
  validates :excerpt, length: { maximum: 500 }
  
  validates :category_id, presence: { on: :update, if: :published? }

  validate :validate_published_content
  validate :validate_author_eligibility

  private

  def validate_published_content
    if published? && body.blank?
      errors.add(:body, "cannot be blank when published")
    end

    if published? && excerpt.blank?
      errors.add(:excerpt, "is required for published articles")
    end
  end

  def validate_author_eligibility
    if author&.suspended?
      errors.add(:author, "is suspended and cannot create articles")
    end
  end
end
```

### Custom Validation Methods

```ruby
class Article < ApplicationRecord
  validate :validate_title_uniqueness_within_period
  validate :validate_content_quality
  validate :validate_publishing_schedule

  private

  def validate_title_uniqueness_within_period
    return if title.blank?

    recent_duplicate = Article.where(
      author: author,
      title: title
    ).where('created_at > ?', 1.month.ago).where.not(id: id).exists?

    if recent_duplicate
      errors.add(:title, "was used recently. Please choose a different title.")
    end
  end

  def validate_content_quality
    return if body.blank?

    if body.split.size < 100
      errors.add(:body, "is too short (minimum 100 words)")
    end

    if body.count('a-zA-Z') < body.size * 0.6
      errors.add(:body, "contains too many special characters")
    end
  end

  def validate_publishing_schedule
    if published_at.present? && published_at < 1.day.from_now
      errors.add(:published_at, "must be at least 1 day in the future")
    end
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
end
```

### Model-Level Error Handling

```ruby
class Article < ApplicationRecord
  def publish!
    raise ActiveRecord::RecordInvalid, self unless can_publish?

    ActiveRecord::Base.transaction do
      update!(published: true, published_at: Time.current)
      after_publish
    end
  rescue => e
    errors.add(:base, "Failed to publish: #{e.message}")
    raise e
  end

  def can_publish?
    return false if author&.suspended?
    return false if body.blank?
    return false if title.blank?
    return false if published?
    true
  end
end
```

## Shared Props

### Configuration with Conditional Sharing

```ruby
InertiaRails.configure do |config|
  config.version = ViteRuby.digest

  config.share do |controller|
    shared = {
      flash: controller.flash.to_hash,
      version: Rails.env
    }

    if controller.current_user.present?
      shared[:auth] = {
        user: controller.current_user.as_json(
          only: [:id, :name, :email, :avatar_url],
          methods: [:admin?]
        ),
        permissions: controller.current_user.permissions
      }
    end

    shared
  end
end
```

### Controller-Level Shared Props

```ruby
class ArticlesController < ApplicationController
  inertia_share only: [:index, :show] do
    {
      categories: Category.all.as_json(only: [:id, :name, :slug]),
      top_authors: Article.group(:author)
                          .order('COUNT(*) DESC')
                          .limit(5)
                          .includes(:author)
                          .as_json(
                            include: {
                              author: { only: [:id, :name, :avatar_url] }
                            }
                          )
    }
  end

  inertia_share if: -> { current_user&.admin? } do
    {
      admin_panel: true,
      all_categories: Category.all.as_json
    }
  end
end
```

## Performance

### Eager Loading

```ruby
def index
  articles = Article.published
    .order(created_at: :desc)
    .includes(:author, :category, :tags)
    .page(params[:page])
    .per(25)

  render inertia: 'Articles/Index', props: {
    articles: articles.as_json(
      only: [:id, :title, :excerpt, :created_at],
      include: {
        author: { only: [:id, :name, :avatar_url] },
        category: { only: [:id, :name, :slug] },
        tags: { only: [:id, :name, :slug] }
      }
    )
  }
end
```

### Counter Caching

```ruby
class AddCommentsCountToArticles < ActiveRecord::Migration[7.1]
  def change
    add_column :articles, :comments_count, :integer, null: false, default: 0
  end
end

class Article < ApplicationRecord
  has_many :comments, dependent: :destroy do
    def size
      count
    end
  end
end

class Comment < ApplicationRecord
  belongs_to :article, counter_cache: true
end
```

### Fragment Caching

```ruby
class ArticlesController < ApplicationController
  def show
    @article = Article.includes(:author, :comments, :tags).find(params[:id])

    render inertia: 'Articles/Show', props: {
      article: @article.as_inertia_prop,
      cached_content: Rails.cache.fetch("article/#{@article.id}/content", expires_in: 1.hour) do
        @article.render_content
      end
    }
  end
end
```

### Lazy Props

```ruby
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
```

## Reference Implementation

For complete examples of these patterns in production, see:

- `app/controllers/articles_controller.rb` - Full CRUD implementation
- `app/models/article.rb` - Rich domain model with concerns
- `app/models/article/publishable.rb` - Concern pattern
- `app/models/article/archivable.rb` - Concern pattern
- `app/models/article/taggable.rb` - Concern pattern
