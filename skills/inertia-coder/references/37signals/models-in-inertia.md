# Models in Inertia.js Context

This guide covers how to design rich domain models that work seamlessly with Inertia.js controllers and components, following 37signals conventions.

## Table of Contents
- [Rich Domain Models](#rich-domain-models)
- [Model as Prop Source](#model-as-prop-source)
- [Concern-Based Organization](#concern-based-organization)
- [POROs as Domain Models](#poros-as-domain-models)
- [ActiveModel Integration](#activemodel-integration)
- [Serialization Patterns](#serialization-patterns)
- [Testing](#testing)

## Rich Domain Models

### Natural API Design

Models should expose natural, readable methods that make business logic clear. Inertia.js controllers call these methods and pass results as props.

```ruby
class Article < ApplicationRecord
  include Publishable, Archivable, Taggable, Searchable
  
  belongs_to :author, class_name: 'User'
  has_many :comments, -> { includes(:author).order(created_at: :desc) }, dependent: :destroy
  has_many :tags, through: :article_tags
  has_many :article_tags, dependent: :destroy

  validates :title, presence: true, length: { maximum: 200 }
  validates :body, presence: true, length: { maximum: 10_000 }
  validates :excerpt, length: { maximum: 500 }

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
      remove_from_search_index!
    end
  end

  def add_tag(tag_name)
    tag = Tag.find_or_create_by!(name: tag_name.downcase.strip)
    tags << tag unless tags.include?(tag)
  end

  def like!(user)
    likes.find_or_create_by!(user: user)
    increment!(:likes_count)
  end

  def unlike!(user)
    like = likes.find_by(user: user)
    like&.destroy
    decrement!(:likes_count)
  end
end
```

### Controller Integration

Controllers stay minimal by calling model methods:

```ruby
class ArticlesController < ApplicationController
  def publish
    @article = Article.find(params[:id])
    @article.publish!
    
    redirect_to @article, notice: 'Article published successfully'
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
end
```

## Model as Prop Source

### Custom Serialization Method

```ruby
class Article < ApplicationRecord
  def as_inertia_prop(options = {})
    as_json({
      only: [:id, :title, :excerpt, :published_at, :created_at],
      methods: [:publishable_status, :read_time, :url, :likes_count, :comments_count],
      include: {
        author: { only: [:id, :name, :email, :avatar_url] },
        category: { only: [:id, :name, :slug] },
        tags: { only: [:id, :name, :slug] },
        comments: {
          only: [:id, :body, :created_at],
          include: {
            author: { only: [:id, :name, :avatar_url] }
          }
        }
      }
    }.deep_merge(options))
  end

  def publishable_status
    return 'published' if published?
    return 'scheduled' if published_at.present?
    'draft'
  end

  def read_time
    (body.split.size / 200.0).ceil
  end

  def url
    Rails.application.routes.url_helpers.article_path(self)
  end

  def comments_count
    super || comments.size
  end

  def likes_count
    super || likes.size
  end
end
```

### Usage in Controller

```ruby
class ArticlesController < ApplicationController
  def index
    articles = Article.published.includes(:author, :category, :tags)
    
    render inertia: 'Articles/Index', props: {
      articles: articles.map(&:as_inertia_prop),
      pagination: pagination_data(articles)
    }
  end

  def show
    article = Article.includes(:author, :comments, :tags).find(params[:id])
    
    render inertia: 'Articles/Show', props: {
      article: article.as_inertia_prop(
        include: {
          comments: {
            only: [:id, :body, :created_at],
            include: { author: { only: [:id, :name, :avatar_url] } }
          },
          related_articles: related_articles(limit: 5).map(&:as_inertia_prop)
        }
      )
    }
  end

  private

  def pagination_data(articles)
    {
      current_page: articles.current_page,
      total_pages: articles.total_pages,
      total_count: articles.total_count,
      next_page: articles.next_page,
      prev_page: articles.prev_page
    }
  end
end
```

## Concern-Based Organization

### Recording Pattern (from Basecamp)

```ruby
class Recording < ApplicationRecord
  include Incineratable, Copyable, Transferable
  
  belongs_to :bucket
  belongs_to :creator, class_name: 'User'
  has_many :comments, dependent: :destroy
  has_many :files, dependent: :destroy

  def as_inertia_prop(options = {})
    as_json({
      only: [:id, :title, :created_at],
      methods: [:incinerated?, :status, :url],
      include: {
        creator: { only: [:id, :name, :avatar_url] },
        bucket: { only: [:id, :name] }
      }
    }.deep_merge(options))
  end
end

module Recording::Incineratable
  extend ActiveSupport::Concern

  included do
    scope :incinerated, -> { where(incinerated: true) }
    scope :active, -> { where(incinerated: false) }
  end

  def incinerate
    Incineration.new(self).run
  end

  def incinerated?
    incinerated
  end

  def status
    incinerated? ? 'incinerated' : 'active'
  end
end

module Recording::Copyable
  extend ActiveSupport::Concern

  included do
    has_many :copies, class_name: 'Recording::Copy', dependent: :destroy
  end

  def copy_to(destination_bucket, parent: nil)
    copies.create!(
      destination_bucket: destination_bucket,
      destination_parent: parent
    )
  end
end

module Recording::Transferable
  extend ActiveSupport::Concern

  included do
    has_many :transfers, class_name: 'Recording::Transfer', dependent: :destroy
  end

  def transfer_to(destination_bucket, parent: nil)
    transfers.create!(
      destination_bucket: destination_bucket,
      destination_parent: parent
    )
  end
end
```

### Complex Operation Delegation

```ruby
class Recording < ApplicationRecord
  include Incineratable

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
      mark_as_incinerated!
      delete_comments!
      purge_files!
      remove_from_search!
      record_activity!
    end
  end

  private

  def mark_as_incinerated!
    @recording.update!(incinerated: true, incinerated_at: Time.current)
  end

  def delete_comments!
    @recording.comments.delete_all
  end

  def purge_files!
    @recording.files.find_each { |file| file.purge_later }
  end

  def remove_from_search!
    SearchIndexRemoveJob.perform_later(@recording)
  end

  def record_activity!
    @recording.activities.create!(
      action: 'incinerated',
      user: Current.user
    )
  end
end
```

## POROs as Domain Models

### ActiveModel::Model Integration

```ruby
class Project::InvitationToken::Signup
  include ActiveModel::Model
  include ActiveModel::Validations

  attr_accessor :name, :email_address, :password, :time_zone_name, :account
  attr_reader :user

  validate :validate_email_address, :validate_password, :validate_account

  def create_identity!
    ActiveRecord::Base.transaction do
      @user = create_user!
      create_membership!
      mark_invitation_as_used!
      send_welcome_email!
    end
  end

  def as_inertia_prop
    as_json(
      only: [:name, :email_address, :time_zone_name],
      methods: [:valid?]
    )
  end

  private

  def create_user!
    User.create!(
      name: name,
      email_address: email_address,
      password: password,
      time_zone_name: time_zone_name
    )
  end

  def create_membership!
    account.memberships.create!(user: @user, role: :member)
  end

  def mark_invitation_as_used!
    account.invitation_tokens.update_all(used: true, used_at: Time.current)
  end

  def send_welcome_email!
    WelcomeMailer.with(user: @user).welcome_email.deliver_later
  end

  def validate_email_address
    return if email_address.blank?
    
    unless email_address =~ /\A[^@]+@[^@]+\z/
      errors.add(:email_address, 'is invalid')
    end

    if User.exists?(email_address: email_address)
      errors.add(:email_address, 'already registered')
    end
  end

  def validate_password
    return if password.blank?

    if password.length < 8
      errors.add(:password, 'is too short (minimum 8 characters)')
    end
  end

  def validate_account
    errors.add(:account, 'is required') if account.blank?
  end
end
```

### Controller with PORO

```ruby
class Projects::InvitationTokens::SignupsController < ApplicationController
  def new
    @invitation_token = Project::InvitationToken.find_by!(token: params[:token])
    
    render inertia: 'Invitations/Signup', props: {
      invitation_token: @invitation_token.as_json(only: [:token, :project_name]),
      signup: Project::InvitationToken::Signup.new(account: @invitation_token.project).as_inertia_prop
    }
  end

  def create
    @invitation_token = Project::InvitationToken.find_by!(token: params[:token])
    @signup = Project::InvitationToken::Signup.new(signup_params.merge(account: @invitation_token.project))

    if @signup.valid?
      @signup.create_identity!
      redirect_to root_path, notice: 'Account created successfully'
    else
      render inertia: 'Invitations/Signup', props: {
        invitation_token: @invitation_token.as_json(only: [:token, :project_name]),
        signup: @signup.as_inertia_prop,
        errors: @signup.errors
      }
    end
  end

  private

  def signup_params
    params.require(:signup).permit(:name, :email_address, :password, :time_zone_name)
  end
end
```

### Form Objects with ActiveModel

```ruby
class Article::Form
  include ActiveModel::Model

  attr_accessor :title, :body, :excerpt, :published, :category_id, :tag_names
  attr_reader :article

  validate :validate_title, :validate_body, :validate_category

  def initialize(article = nil)
    @article = article
    if article
      self.title = article.title
      self.body = article.body
      self.excerpt = article.excerpt
      self.published = article.published
      self.category_id = article.category_id
      self.tag_names = article.tag_names.join(', ')
    end
  end

  def save
    return false unless valid?

    @article ||= Article.new
    @article.title = title
    @article.body = body
    @article.excerpt = excerpt
    @article.published = published
    @article.category_id = category_id

    ActiveRecord::Base.transaction do
      @article.save!
      handle_tags!
    end

    true
  rescue ActiveRecord::RecordInvalid => e
    @article.errors.full_messages.each { |msg| errors.add(:base, msg) }
    false
  end

  def as_inertia_prop
    as_json(
      only: [:title, :body, :excerpt, :published, :category_id, :tag_names],
      methods: [:valid?]
    )
  end

  private

  def handle_tags!
    @article.replace_tags(tag_names.split(',').map(&:strip).reject(&:blank?))
  end

  def validate_title
    errors.add(:title, "can't be blank") if title.blank?
    errors.add(:title, 'is too long (maximum 200 characters)') if title&.length&.> 200
  end

  def validate_body
    errors.add(:body, "can't be blank") if body.blank?
  end

  def validate_category
    errors.add(:category_id, 'is required') if category_id.blank?
  end
end
```

## ActiveModel Integration

### Custom Validations

```ruby
class Article < ApplicationRecord
  include ActiveModel::Validations

  validates :title, presence: true, length: { maximum: 200 }
  validates :body, presence: true

  validate :validate_published_requirements
  validate :validate_author_eligibility

  private

  def validate_published_requirements
    return unless published?

    errors.add(:body, 'is required for published articles') if body.blank?
    errors.add(:excerpt, 'is required for published articles') if excerpt.blank?
    errors.add(:category, 'is required for published articles') if category.blank?
  end

  def validate_author_eligibility
    return unless author

    if author.suspended?
      errors.add(:author, 'is suspended')
    end

    if author.articles.today.count >= author.daily_limit
      errors.add(:base, 'Daily article limit reached')
    end
  end
end
```

### Custom Validation Methods

```ruby
class Article < ApplicationRecord
  validate :validate_title_quality
  validate :validate_content_quality

  private

  def validate_title_quality
    return if title.blank?

    if title.length < 5
      errors.add(:title, 'is too short (minimum 5 characters)')
    end

    if title == title.upcase
      errors.add(:title, 'should not be all uppercase')
    end
  end

  def validate_content_quality
    return if body.blank?

    word_count = body.split.size
    if word_count < 100
      errors.add(:body, 'is too short (minimum 100 words)')
    end

    if word_count > 50_000
      errors.add(:body, 'is too long (maximum 50,000 words)')
    end
  end
end
```

## Serialization Patterns

### Conditional Serialization

```ruby
class Article < ApplicationRecord
  def as_inertia_prop(options = {})
    as_json({
      only: [:id, :title, :excerpt, :created_at],
      methods: [:url],
      include: {
        author: { only: [:id, :name, :avatar_url] }
      }
    }.deep_merge(options)).tap do |json|
      json[:body] = body if options[:include_body]
      json[:comments] = comments.as_json(
        only: [:id, :body, :created_at]
      ) if options[:include_comments]
    end
  end
end
```

### Controller Usage

```ruby
class ArticlesController < ApplicationController
  def index
    articles = Article.published.includes(:author).page(params[:page])
    
    render inertia: 'Articles/Index', props: {
      articles: articles.map { |a| a.as_inertia_prop(include_comments: false) }
    }
  end

  def show
    article = Article.includes(:comments, :author).find(params[:id])
    
    render inertia: 'Articles/Show', props: {
      article: article.as_inertia_prop(
        include_body: true,
        include_comments: true
      )
    }
  end
end
```

### Lazy Loading Complex Associations

```ruby
class Article < ApplicationRecord
  def as_inertia_prop(options = {})
    base_json = as_json({
      only: [:id, :title, :excerpt, :created_at],
      methods: [:url]
    })

    base_json.merge(
      author: author.as_json(only: [:id, :name, :avatar_url]),
      comments: comments.as_json(
        only: [:id, :body, :created_at]
      ) if options[:include_comments]
    )
  end
end
```

## Testing

### Model Tests

```ruby
RSpec.describe Article, type: :model do
  describe '#publish!' do
    it 'publishes the article' do
      article = create(:article, published: false)
      
      article.publish!
      
      expect(article).to be_published
      expect(article.published_at).to be_present
    end

    it 'creates an activity' do
      article = create(:article)
      
      expect { article.publish! }.to change { article.activities.count }.by(1)
    end

    it 'notifies subscribers' do
      article = create(:article)
      
      article.publish!
      
      expect(NotificationJob).to have_been_enqueued.with(article, :published)
    end
  end

  describe '#add_tag' do
    it 'adds a new tag' do
      article = create(:article)
      
      article.add_tag('Ruby')
      
      expect(article.tags).to include(have_attributes(name: 'ruby'))
    end

    it 'does not add duplicate tags' do
      article = create(:article)
      
      article.add_tag('Ruby')
      article.add_tag('Ruby')
      
      expect(article.tags.where(name: 'ruby').count).to eq(1)
    end
  end

  describe '#as_inertia_prop' do
    it 'includes article data' do
      article = create(:article, title: 'Test Article')
      
      props = article.as_inertia_prop
      
      expect(props['id']).to eq(article.id)
      expect(props['title']).to eq('Test Article')
      expect(props['url']).to eq(article.url)
    end

    it 'includes associations when requested' do
      article = create(:article)
      create(:comment, article: article)
      
      props = article.as_inertia_prop(include_comments: true)
      
      expect(props['comments']).to be_present
    end
  end
end
```

### PORO Tests

```ruby
RSpec.describe Project::InvitationToken::Signup, type: :model do
  describe '#create_identity!' do
    it 'creates a user' do
      account = create(:account)
      signup = described_class.new(
        name: 'John Doe',
        email_address: 'john@example.com',
        password: 'password123',
        account: account
      )
      
      user = signup.create_identity!
      
      expect(user).to be_persisted
      expect(user.name).to eq('John Doe')
      expect(account.memberships).to include(have_attributes(user: user))
    end

    it 'validates email format' do
      signup = described_class.new(email_address: 'invalid-email')
      
      expect(signup).not_to be_valid
      expect(signup.errors[:email_address]).to include('is invalid')
    end
  end
end
```

## Best Practices

### DO

- Use rich domain models with natural APIs
- Organize code with concerns
- Delegate complex operations to POROs
- Implement `as_inertia_prop` for consistent serialization
- Use ActiveModel::Model for form objects
- Validate on server, provide errors to Inertia
- Include only necessary data in props
- Use methods to add computed properties to JSON

### DON'T

- Create service classes or interactors
- Put business logic in controllers
- Use anemic domain models
- Duplicate validation logic client-side
- Include sensitive data in props
- Serialize unnecessary associations
- Create thin wrapper services around models

## Reference Implementation

For complete examples, see:

- `app/models/recording.rb` - Basecamp recording pattern
- `app/models/project/invitation_token/signup.rb` - PORO as domain model
- `app/models/article.rb` - Rich domain model with concerns
