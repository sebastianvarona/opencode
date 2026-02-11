# POROs in Inertia.js Context

This guide covers how to use Plain Old Ruby Objects (POROs) as domain models in Inertia.js applications following 37signals conventions.

## Table of Contents
- [POROs as Domain Models](#poros-as-domain-models)
- [ActiveModel::Model Pattern](#activemodel-model-pattern)
- [Form Objects](#form-objects)
- [Query Objects](#query-objects)
- [Service Objects (37signals Style)](#service-objects-37signals-style)
- [Value Objects](#value-objects)
- [Testing](#testing)

## POROs as Domain Models

### The 37signals Philosophy

At 37signals, we use POROs as domain models, not as "services" or "interactors". They represent domain concepts and expose natural APIs.

```ruby
class Project::InvitationToken::Signup
  include ActiveModel::Model

  attr_accessor :name, :email_address, :password, :time_zone_name, :account
  attr_reader :user

  validate :validate_email_address, :validate_password

  def create_identity!
    @user = create_user!
    create_membership!
    mark_invitation_as_used!
    send_welcome_email!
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
end
```

### Controller Integration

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

## ActiveModel::Model Pattern

### Complete Example

```ruby
class User::Registration
  include ActiveModel::Model
  include ActiveModel::Validations::Callbacks

  attr_accessor :name, :email_address, :password, :password_confirmation, :time_zone
  attr_reader :user

  validate :validate_email_format
  validate :validate_password_confirmation
  validate :validate_email_uniqueness

  def create!
    ActiveRecord::Base.transaction do
      @user = create_user!
      create_default_preferences!
      send_welcome_email!
    end
  end

  def as_inertia_prop
    as_json(
      only: [:name, :email_address, :time_zone],
      methods: [:valid?]
    )
  end

  private

  def create_user!
    User.create!(
      name: name,
      email_address: email_address,
      password: password,
      time_zone: time_zone
    )
  end

  def create_default_preferences!
    @user.preferences.create!(
      email_notifications: true,
      theme: 'system'
    )
  end

  def send_welcome_email!
    WelcomeMailer.with(user: @user).welcome_email.deliver_later
  end

  def validate_email_format
    return if email_address.blank?
    
    unless email_address =~ /\A[^@]+@[^@]+\z/
      errors.add(:email_address, 'is invalid')
    end
  end

  def validate_password_confirmation
    return if password.blank? || password_confirmation.blank?
    
    if password != password_confirmation
      errors.add(:password_confirmation, "doesn't match Password")
    end
  end

  def validate_email_uniqueness
    return if email_address.blank?

    if User.exists?(email_address: email_address)
      errors.add(:email_address, 'already registered')
    end
  end
end
```

## Form Objects

### Article Form Object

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

### Controller with Form Object

```ruby
class ArticlesController < ApplicationController
  def new
    form = Article::Form.new
    
    render inertia: 'Articles/New', props: {
      form: form.as_inertia_prop,
      categories: Category.all.as_json(only: [:id, :name, :slug])
    }
  end

  def edit
    article = Article.find(params[:id])
    form = Article::Form.new(article)
    
    render inertia: 'Articles/Edit', props: {
      article: article.as_inertia_prop,
      form: form.as_inertia_prop,
      categories: Category.all.as_json(only: [:id, :name, :slug])
    }
  end

  def create
    form = Article::Form.new(form_params)
    
    if form.save
      redirect_to article_path(form.article), notice: 'Article created successfully'
    else
      render inertia: 'Articles/New', props: {
        form: form.as_inertia_prop,
        categories: Category.all.as_json(only: [:id, :name, :slug])
      }
    end
  end

  def update
    article = Article.find(params[:id])
    form = Article::Form.new(article.merge(form_params))
    
    if form.save
      redirect_to article_path(form.article), notice: 'Article updated successfully'
    else
      render inertia: 'Articles/Edit', props: {
        article: article.as_inertia_prop,
        form: form.as_inertia_prop,
        categories: Category.all.as_json(only: [:id, :name, :slug])
      }
    end
  end

  private

  def form_params
    params.require(:article_form).permit(:title, :body, :excerpt, :published, :category_id, :tag_names)
  end
end
```

## Query Objects

### Complex Query Logic

```ruby
class Article::AdvancedSearch
  include ActiveModel::Model

  attr_accessor :query, :category_id, :author_id, :published, :date_from, :date_to, :tag_ids
  attr_reader :results

  def initialize(params = {})
    super(params)
  end

  def perform
    @results = base_scope
    apply_search_filter
    apply_category_filter
    apply_author_filter
    apply_published_filter
    apply_date_filter
    apply_tag_filter
    apply_ordering
    @results
  end

  def as_inertia_prop
    as_json(
      only: [:query, :category_id, :author_id, :published, :date_from, :date_to, :tag_ids],
      methods: [:result_count]
    )
  end

  def result_count
    results.count
  end

  private

  def base_scope
    Article.includes(:author, :category, :tags)
  end

  def apply_search_filter
    return if query.blank?
    
    @results = @results.where('title ILIKE ? OR body ILIKE ?', "%#{query}%", "%#{query}%")
  end

  def apply_category_filter
    return if category_id.blank?
    
    @results = @results.where(category_id: category_id)
  end

  def apply_author_filter
    return if author_id.blank?
    
    @results = @results.where(author_id: author_id)
  end

  def apply_published_filter
    return if published.nil?
    
    @results = published ? @results.published : @results.draft
  end

  def apply_date_filter
    return if date_from.blank? && date_to.blank?

    if date_from.present?
      @results = @results.where('created_at >= ?', date_from)
    end

    if date_to.present?
      @results = @results.where('created_at <= ?', date_to)
    end
  end

  def apply_tag_filter
    return if tag_ids.blank?

    @results = @results.joins(:tags).where(tags: { id: tag_ids })
  end

  def apply_ordering
    @results = @results.order(created_at: :desc)
  end
end
```

### Controller with Query Object

```ruby
class ArticlesController < ApplicationController
  def index
    search = Article::AdvancedSearch.new(search_params)
    
    render inertia: 'Articles/Index', props: {
      search: search.as_inertia_prop,
      articles: search.perform.page(params[:page]).per(25).map(&:as_inertia_prop),
      categories: Category.all.as_json(only: [:id, :name, :slug]),
      tags: Tag.all.as_json(only: [:id, :name])
    }
  end

  private

  def search_params
    params.fetch(:search, {}).permit(
      :query, :category_id, :author_id, :published, :date_from, :date_to, tag_ids: []
    )
  end
end
```

## Service Objects (37signals Style)

### Complex Domain Operation

```ruby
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

  def as_inertia_prop
    {
      recording_id: @recording.id,
      status: @recording.incinerated? ? 'incinerated' : 'pending',
      completed_at: @recording.incinerated_at
    }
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

### Model Integration

```ruby
class Recording < ApplicationRecord
  include Incineratable

  def incinerate
    Incineration.new(self).run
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
end
```

### Controller Integration

```ruby
class RecordingsController < ApplicationController
  def incinerate
    recording = Recording.find(params[:id])
    
    recording.incinerate
    
    redirect_to recording, notice: 'Recording incinerated'
  end
end
```

## Value Objects

### Money Value Object

```ruby
class Money
  include Comparable

  attr_reader :amount, :currency

  def initialize(amount, currency = 'USD')
    @amount = BigDecimal(amount.to_s)
    @currency = currency
  end

  def +(other)
    raise ArgumentError, 'Currency mismatch' unless currency == other.currency
    
    Money.new(amount + other.amount, currency)
  end

  def -(other)
    raise ArgumentError, 'Currency mismatch' unless currency == other.currency
    
    Money.new(amount - other.amount, currency)
  end

  def *(multiplier)
    Money.new(amount * BigDecimal(multiplier.to_s), currency)
  end

  def /(divisor)
    Money.new(amount / BigDecimal(divisor.to_s), currency)
  end

  def <=>(other)
    return unless currency == other.currency
    amount <=> other.amount
  end

  def to_s
    format('$%.2f', amount)
  end

  def as_json(*)
    { amount: amount.to_f, currency: currency }
  end
end
```

### Usage in Model

```ruby
class Invoice < ApplicationRecord
  def total
    Money.new(0, currency).tap do |total|
      line_items.each do |item|
        total += item.subtotal
      end
    end
  end

  def as_inertia_prop(options = {})
    as_json({
      only: [:id, :number, :created_at],
      methods: [:total]
    }.deep_merge(options))
  end
end
```

### LineItem Model

```ruby
class LineItem < ApplicationRecord
  belongs_to :invoice
  belongs_to :product

  def subtotal
    Money.new(quantity * product.price, invoice.currency)
  end

  def as_inertia_prop
    as_json(
      only: [:id, :quantity],
      include: {
        product: { only: [:id, :name, :price] },
        subtotal: { only: [:amount, :currency] }
      }
    )
  end
end
```

## Testing

### Form Object Tests

```ruby
RSpec.describe Article::Form, type: :model do
  describe '#save' do
    it 'creates a new article' do
      category = create(:category)
      form = described_class.new(
        title: 'Test Article',
        body: 'Test content',
        category_id: category.id
      )
      
      expect { form.save }.to change { Article.count }.by(1)
      expect(form.article).to be_persisted
    end

    it 'updates an existing article' do
      article = create(:article, title: 'Old Title')
      form = described_class.new(article)
      form.title = 'New Title'
      
      expect { form.save }.to change { article.reload.title }.to('New Title')
    end

    it 'adds tags' do
      category = create(:category)
      form = described_class.new(
        title: 'Test Article',
        body: 'Test content',
        category_id: category.id,
        tag_names: 'Ruby, Rails, Testing'
      )
      
      form.save
      
      expect(form.article.tags.pluck(:name)).to contain_exactly('ruby', 'rails', 'testing')
    end
  end

  describe '#as_inertia_prop' do
    it 'includes form data' do
      form = described_class.new(title: 'Test', body: 'Content')
      
      props = form.as_inertia_prop
      
      expect(props['title']).to eq('Test')
      expect(props['body']).to eq('Content')
      expect(props['valid?']).to be false
    end
  end
end
```

### Query Object Tests

```ruby
RSpec.describe Article::AdvancedSearch, type: :model do
  describe '#perform' do
    let!(:article1) { create(:article, title: 'Ruby on Rails') }
    let!(:article2) { create(:article, title: 'Python Flask') }
    let!(:article3) { create(:article, title: 'Ruby Sinatra') }

    it 'filters by search query' do
      search = described_class.new(query: 'Ruby')
      
      results = search.perform
      
      expect(results).to contain_exactly(article1, article3)
    end

    it 'filters by category' do
      category = create(:category)
      article1.update!(category: category)
      
      search = described_class.new(category_id: category.id)
      
      results = search.perform
      
      expect(results).to contain_exactly(article1)
    end

    it 'filters by tags' do
      tag = create(:tag)
      article1.tags << tag
      
      search = described_class.new(tag_ids: [tag.id])
      
      results = search.perform
      
      expect(results).to contain_exactly(article1)
    end
  end
end
```

### PORO Domain Model Tests

```ruby
RSpec.describe Project::InvitationToken::Signup, type: :model do
  describe '#create_identity!' do
    let(:account) { create(:account) }

    it 'creates a user' do
      signup = described_class.new(
        name: 'John Doe',
        email_address: 'john@example.com',
        password: 'password123',
        account: account
      )
      
      user = signup.create_identity!
      
      expect(user).to be_persisted
      expect(user.name).to eq('John Doe')
    end

    it 'creates membership' do
      signup = described_class.new(
        name: 'John Doe',
        email_address: 'john@example.com',
        password: 'password123',
        account: account
      )
      
      user = signup.create_identity!
      
      expect(account.memberships).to include(have_attributes(user: user))
    end

    it 'validates email format' do
      signup = described_class.new(
        email_address: 'invalid-email',
        account: account
      )
      
      expect(signup).not_to be_valid
      expect(signup.errors[:email_address]).to include('is invalid')
    end
  end
end
```

## Best Practices

### DO

- Use POROs as domain models, not services
- Include ActiveModel::Model for validation
- Implement `as_inertia_prop` for serialization
- Keep POROs focused on single domain concept
- Use transactions for complex operations
- Validate data before persistence
- Return POROs from model methods
- Use POROs for complex form handling

### DON'T

- Create service classes or interactors
- Use POROs as procedural functions
- Mix concerns in POROs
- Skip validation
- Create huge POROs that do too much
- Use POROs for simple CRUD (use Active Record)
- Create POROs that are just data carriers

## Reference Implementation

For complete examples, see:

- `app/models/project/invitation_token/signup.rb` - PORO domain model
- `app/models/recording/incineration.rb` - Complex operation
- `app/models/article/form.rb` - Form object
- `app/models/money.rb` - Value object

## Further Reading

- [Vanilla Rails is plenty](https://dev.37signals.com/vanilla-rails-is-plenty/)
- [ActiveModel API](https://api.rubyonrails.org/classes/ActiveModel/Model.html)
