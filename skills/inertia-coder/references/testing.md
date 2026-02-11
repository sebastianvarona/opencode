# Testing Inertia.js Applications

This guide covers testing strategies for Inertia.js applications using official Inertia Rails test helpers.

## Table of Contents
- [Testing Philosophy](#testing-philosophy)
- [Setup](#setup)
- [Backend Testing (RSpec)](#backend-testing-rspec)
- [Frontend Testing (Vitest)](#frontend-testing-vitest)
- [System Testing](#system-testing)
- [Integration Testing](#integration-testing)
- [Best Practices](#best-practices)

## Testing Philosophy

### 37signals Testing Approach

1. **Test business logic in models** - not controllers or components
2. **Test happy paths and edge cases** - don't test internal implementation
3. **Use factories for test data** - maintain consistency
4. **Keep tests fast** - avoid slow operations
5. **Test POROs like models** - they're domain models too

### Testing Layers

| Layer | Framework | Focus |
|-------|-----------|-------|
| Models | RSpec | Business logic, validations, methods |
| Controllers | RSpec + Inertia Rails | Component rendering, props, error handling |
| Components | Vitest/RTL | Rendering props, user interactions |
| System | Capybara | End-to-end user flows |

## Setup

### Configure Inertia Rails Test Helpers

Add the following to your `spec/rails_helper.rb`:

```ruby
# spec/rails_helper.rb
require 'inertia_rails/rspec'
```

### Enable Inertia Helpers in Tests

Add the `:inertia` flag to any test block that uses Inertia helpers:

```ruby
# spec/requests/articles_spec.rb
RSpec.describe "/articles", inertia: true do
  describe '#index' do
    # ... tests with Inertia matchers
  end
end
```

## Backend Testing (RSpec)

### Inertia Rails Matchers

Inertia Rails provides several RSpec matchers for testing Inertia responses:

| Matcher | Description |
|----------|-------------|
| `render_component` | Asserts the component name |
| `have_exact_props` | Asserts exact props (including shared) |
| `include_props` | Asserts partial props |
| `have_exact_view_data` | Asserts exact view data |
| `include_view_data` | Asserts partial view data |

### Accessing Inertia Response Data

You can access Inertia response data directly:

```ruby
# Component name
expect(inertia.component).to eq 'Articles/Index'

# Props
expect(inertia.props[:title]).to eq 'Foo'

# View data
expect(inertia.view_data[:meta]).to eq 'Foo bar'
```

### Model Tests

```ruby
# spec/models/article_spec.rb
RSpec.describe Article, type: :model do
  describe 'validations' do
    it { should validate_presence_of(:title) }
    it { should validate_length_of(:title).is_at_most(200) }
    it { should validate_presence_of(:body) }

    describe '#validate_published_requirements' do
      it 'adds error when published without body' do
        article = build(:article, published: true, body: nil)
        
        expect(article).not_to be_valid
        expect(article.errors[:body]).to include('cannot be blank when published')
      end

      it 'adds error when published without excerpt' do
        article = build(:article, published: true, excerpt: nil)
        
        expect(article).not_to be_valid
        expect(article.errors[:excerpt]).to include('is required for published articles')
      end
    end
  end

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

    it 'fails if already published' do
      article = create(:article, published: true)
      
      expect { article.publish! }.not_to change(article, :published_at)
    end
  end

  describe '#archive!' do
    it 'archives the article' do
      article = create(:article, archived: false)
      
      article.archive!
      
      expect(article).to be_archived
      expect(article.archived_at).to be_present
    end

    it 'archives comments' do
      article = create(:article)
      create(:comment, article: article)
      
      article.archive!
      
      expect(article.comments.reload).to all(be_archived)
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

    it 'normalizes tag names' do
      article = create(:article)
      
      article.add_tag('Ruby On Rails')
      
      expect(article.tags.first.name).to eq('ruby on rails')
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

    it 'includes computed properties' do
      article = create(:article, body: 'Test ' * 50)
      
      props = article.as_inertia_prop
      
      expect(props['read_time']).to be_present
      expect(props['publishable_status']).to eq('draft')
    end

    it 'includes associations when requested' do
      article = create(:article)
      create(:comment, article: article)
      
      props = article.as_inertia_prop(include_comments: true)
      
      expect(props['comments']).to be_present
    end
  end

  describe '.search' do
    let!(:article1) { create(:article, title: 'Ruby on Rails') }
    let!(:article2) { create(:article, title: 'Python Django') }

    it 'returns matching articles' do
      results = Article.search('Ruby')
      
      expect(results).to include(article1)
      expect(results).not_to include(article2)
    end

    it 'returns all articles when query is blank' do
      results = Article.search('')
      
      expect(results).to include(article1, article2)
    end
  end
end
```

### Controller Tests (Inertia Rails Official)

```ruby
# spec/requests/articles_spec.rb
RSpec.describe "/articles", inertia: true do
  let!(:article) { create(:article, title: 'Test Article', body: 'Test content') }

  describe '#index' do
    it "renders inertia component" do
      get articles_path

      # Check the component
      expect(inertia).to render_component 'Articles/Index'
      # or
      expect_inertia.to render_component 'Articles/Index'
      # same as above
      expect(inertia.component).to eq 'Articles/Index'
    end

    it "includes exact props" do
      get articles_path

      # Props (including shared props)
      expect(inertia).to have_exact_props({
        articles: [
          {
            id: article.id,
            title: 'Test Article',
            body: 'Test content'
          }
        ]
      })
    end

    it "includes partial props" do
      get articles_path

      expect(inertia).to include_props({
        articles: [
          {
            title: 'Test Article'
          }
        ]
      })
    end

    it "allows accessing props" do
      get articles_path

      expect(inertia.props[:articles]).to be_an(Array)
      expect(inertia.props[:articles].first[:title]).to eq 'Test Article'
    end

    it "filters by search" do
      article1 = create(:article, title: 'Ruby on Rails')
      article2 = create(:article, title: 'Python Django')

      get articles_path, params: { search: 'Ruby' }

      expect(inertia).to render_component 'Articles/Index'
      expect(inertia.props[:articles].size).to eq(1)
      expect(inertia.props[:articles].first[:title]).to eq('Ruby on Rails')
    end
  end

  describe '#show' do
    it "renders component with article props" do
      get article_path(article)

      expect(inertia).to render_component 'Articles/Show'
      expect(inertia).to include_props({
        article: {
          id: article.id,
          title: 'Test Article'
        }
      })
    end

    it "includes nested associations in props" do
      comment = create(:comment, article: article, body: 'Great article!')

      get article_path(article)

      expect(inertia).to include_props({
        article: {
          id: article.id,
          comments: [
            {
              id: comment.id,
              body: 'Great article!'
            }
          ]
        }
      })
    end
  end

  describe '#create' do
    context "with valid params" do
      it "creates article and redirects" do
        expect {
          post articles_path, params: {
            article: { title: 'New Article', body: 'Content' }
          }
        }.to change { Article.count }.by(1)

        expect(response).to redirect_to(article_path(assigns(:article)))
      end
    end

    context "with invalid params" do
      it "renders inertia with errors" do
        post articles_path, params: {
          article: { title: '', body: '' }
        }

        expect(inertia).to render_component 'Articles/New'
        expect(inertia).to include_props({
          errors: {
            title: ["can't be blank"],
            body: ["can't be blank"]
          }
        })
      end
    end
  end

  describe '#update' do
    context "with valid params" do
      it "updates article and redirects" do
        patch article_path(article), params: {
          article: { title: 'Updated Title' }
        }

        expect(response).to redirect_to(article_path(article))
        expect(article.reload.title).to eq('Updated Title')
      end
    end

    context "with invalid params" do
      it "renders inertia with errors" do
        patch article_path(article), params: {
          article: { title: '' }
        }

        expect(inertia).to render_component 'Articles/Edit'
        expect(inertia).to include_props({
          errors: {
            title: ["can't be blank"]
          }
        })
      end
    end
  end

  describe '#destroy' do
    it "destroys article and redirects" do
      expect {
        delete article_path(article)
      }.to change { Article.count }.by(-1)

      expect(response).to redirect_to(articles_path)
    end
  end

  describe '#publish' do
    let!(:draft) { create(:article, published: false) }

    it "publishes article" do
      post article_publish_path(draft)

      expect(draft.reload).to be_published
      expect(response).to redirect_to(article_path(draft))
    end
  end
end
```

### Testing View Data

```ruby
# spec/requests/articles_spec.rb
RSpec.describe "/articles", inertia: true do
  describe '#index' do
    it "includes view data" do
      get articles_path

      expect(inertia).to have_exact_view_data({ meta: 'Articles index' })
      # or
      expect(inertia).to include_view_data({ meta: 'Articles index' })

      # Access view data
      expect(inertia.view_data[:meta]).to eq('Articles index')
    end
  end

  describe '#show' do
    it "includes view data for article" do
      article = create(:article)
      get article_path(article)

      expect(inertia).to include_view_data({ page_title: 'Test Article' })
    end
  end
end
```

### PORO Tests

```ruby
# spec/models/project/invitation_token/signup_spec.rb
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
      expect(user.email_address).to eq('john@example.com')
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

    it 'sends welcome email' do
      signup = described_class.new(
        name: 'John Doe',
        email_address: 'john@example.com',
        password: 'password123',
        account: account
      )
      
      signup.create_identity!
      
      expect(WelcomeMailer).to have_been_enqueued.with(user: signup.user)
    end
  end

  describe 'validations' do
    let(:account) { create(:account) }

    it 'validates email format' do
      signup = described_class.new(
        email_address: 'invalid-email',
        account: account
      )
      
      expect(signup).not_to be_valid
      expect(signup.errors[:email_address]).to include('is invalid')
    end

    it 'validates email uniqueness' do
      create(:user, email_address: 'john@example.com')
      signup = described_class.new(
        email_address: 'john@example.com',
        account: account
      )
      
      expect(signup).not_to be_valid
      expect(signup.errors[:email_address]).to include('already registered')
    end

    it 'validates password length' do
      signup = described_class.new(
        password: 'short',
        account: account
      )
      
      expect(signup).not_to be_valid
      expect(signup.errors[:password]).to include('is too short (minimum 8 characters)')
    end
  end

  describe '#as_inertia_prop' do
    let(:account) { create(:account) }

    it 'includes form data' do
      signup = described_class.new(
        name: 'John Doe',
        email_address: 'john@example.com',
        account: account
      )
      
      props = signup.as_inertia_prop
      
      expect(props['name']).to eq('John Doe')
      expect(props['email_address']).to eq('john@example.com')
      expect(props['valid?']).to be false
    end
  end
end
```

## Frontend Testing (Vitest)

### Component Tests

```javascript
// frontend/pages/Articles/__tests__/Index.test.jsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react'
import Index from '../Index'
import { BrowserRouter } from 'react-router-dom'

describe('Articles Index', () => {
  const articles = [
    { id: 1, title: 'First', excerpt: 'Excerpt 1', author: { name: 'John' }, publishable_status: 'published' },
    { id: 2, title: 'Second', excerpt: 'Excerpt 2', author: { name: 'Jane' }, publishable_status: 'draft' }
  ]

  const pagination = {
    current_page: 1,
    total_pages: 3,
    total_count: 50
  }

  const filters = { search: '' }

  beforeEach(() => {
    vi.mock('@inertiajs/react', () => ({
      usePage: () => ({ props: { auth: { can: vi.fn() } } }),
      Link: ({ children, href }) => <a href={href}>{children}</a>,
      router: { get: vi.fn(), post: vi.fn() }
    }))
  })

  function renderWithRouter(component) {
    return render(<BrowserRouter>{component}</BrowserRouter>)
  }

  it('renders articles', () => {
    renderWithRouter(<Index articles={articles} pagination={pagination} filters={filters} />)

    expect(screen.getByText('First')).toBeInTheDocument()
    expect(screen.getByText('Second')).toBeInTheDocument()
    expect(screen.getByText('Excerpt 1')).toBeInTheDocument()
    expect(screen.getByText('Excerpt 2')).toBeInTheDocument()
  })

  it('renders article authors', () => {
    renderWithRouter(<Index articles={articles} pagination={pagination} filters={filters} />)

    expect(screen.getByText('By John')).toBeInTheDocument()
    expect(screen.getByText('By Jane')).toBeInTheDocument()
  })

  it('renders publishable status', () => {
    renderWithRouter(<Index articles={articles} pagination={pagination} filters={filters} />)

    expect(screen.getByText('published')).toBeInTheDocument()
    expect(screen.getByText('draft')).toBeInTheDocument()
  })

  it('handles search input', async () => {
    const { router } = await import('@inertiajs/react')
    router.get.mockImplementation(vi.fn())

    renderWithRouter(<Index articles={articles} pagination={pagination} filters={filters} />)

    const input = screen.getByPlaceholderText('Search articles...')
    fireEvent.change(input, { target: { value: 'test' } })

    await waitFor(() => {
      expect(input.value).toBe('test')
    })
  })

  it('renders pagination', () => {
    renderWithRouter(<Index articles={articles} pagination={pagination} filters={filters} />)

    expect(screen.getByText('Page 1 of 3')).toBeInTheDocument()
    expect(screen.getByText('50 total')).toBeInTheDocument()
  })

  it('shows empty state when no articles', () => {
    renderWithRouter(<Index articles={[]} pagination={{}} filters={{}} />)

    expect(screen.getByText('No articles found')).toBeInTheDocument()
  })
})
```

### Form Tests

```javascript
// frontend/pages/Articles/__tests__/Form.test.jsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react'
import Form from '../Form'

describe('Article Form', () => {
  beforeEach(() => {
    vi.mock('@inertiajs/react', () => ({
      useForm: () => ({
        data: { title: '', body: '', published: false },
        setData: vi.fn(),
        post: vi.fn(),
        put: vi.fn(),
        processing: false,
        errors: {}
      }),
      Link: ({ children, href }) => <a href={href}>{children}</a>
    }))
  })

  it('renders form fields', () => {
    render(<Form />)

    expect(screen.getByLabelText(/title/i)).toBeInTheDocument()
    expect(screen.getByLabelText(/body/i)).toBeInTheDocument()
  })

  it('submits form', async () => {
    const { useForm } = await import('@inertiajs/react')
    const post = vi.fn()
    useForm.mockReturnValue({
      data: { title: '', body: '' },
      setData: vi.fn(),
      post,
      processing: false,
      errors: {}
    })

    render(<Form />)

    const submitButton = screen.getByRole('button', { name: /create/i })
    fireEvent.click(submitButton)

    expect(post).toHaveBeenCalled()
  })

  it('displays validation errors', async () => {
    const { useForm } = await import('@inertiajs/react')
    const setData = vi.fn()
    useForm.mockReturnValue({
      data: { title: '', body: '' },
      setData,
      post: vi.fn(),
      processing: false,
      errors: { title: ["can't be blank"] }
    })

    render(<Form />)

    expect(screen.getByText("can't be blank")).toBeInTheDocument()
  })

  it('disables submit button when processing', async () => {
    const { useForm } = await import('@inertiajs/react')
    useForm.mockReturnValue({
      data: { title: '', body: '' },
      setData: vi.fn(),
      post: vi.fn(),
      processing: true,
      errors: {}
    })

    render(<Form />)

    const submitButton = screen.getByRole('button', { name: /creating/i })
    expect(submitButton).toBeDisabled()
  })
})
```

## System Testing

### End-to-End Tests with Capybara

End-to-end testing is one popular approach to testing your JavaScript page components. These tests use browser automation tools like Capybara to run real simulations of your app. They're slower but provide high confidence that your app works correctly, including JavaScript execution.

```ruby
# spec/system/articles_spec.rb
RSpec.describe 'Articles', type: :system, js: true do
  let(:user) { create(:user) }

  before { sign_in user }

  describe 'creating an article' do
    it 'creates article via Inertia form' do
      visit new_article_path

      fill_in 'Title', with: 'Test Article'
      fill_in 'Body', with: 'Test content'
      click_button 'Create'

      expect(page).to have_text('Article created successfully')
      expect(page).to have_current_path(article_path(Article.last))
    end

    it 'shows validation errors' do
      visit new_article_path

      click_button 'Create'

      expect(page).to have_text("Title can't be blank")
      expect(page).to have_text("Body can't be blank")
    end
  end

  describe 'viewing articles' do
    let!(:article) { create(:article, title: 'Test Article') }

    it 'shows article details' do
      visit articles_path

      expect(page).to have_text('Test Article')
      click_link 'Test Article'

      expect(page).to have_current_path(article_path(article))
      expect(page).to have_text('Test Article')
    end
  end

  describe 'publishing an article' do
    let!(:article) { create(:article, published: false) }

    it 'publishes article' do
      visit article_path(article)

      click_button 'Publish'

      expect(page).to have_text('Article published')
      expect(page).to have_text('published')
    end
  end

  describe 'searching articles' do
    let!(:article1) { create(:article, title: 'Ruby on Rails') }
    let!(:article2) { create(:article, title: 'Python Django') }

    it 'filters articles by search' do
      visit articles_path

      fill_in 'Search articles...', with: 'Ruby'

      expect(page).to have_text('Ruby on Rails')
      expect(page).not_to have_text('Python Django')
    end
  end
end
```

## Integration Testing

### Full Flow Tests

```ruby
# spec/integration/article_publishing_spec.rb
RSpec.describe 'Article Publishing', type: :request do
  let(:user) { create(:user) }
  let(:article) { create(:article, published: false, author: user) }

  before { sign_in user }

  describe 'full publishing flow' do
    it 'publishes article and creates activity' do
      expect {
        post article_publish_path(article)
      }.to change { article.reload.published }.to(true)
       .and change { article.activities.count }.by(1)

      expect(response).to redirect_to(article_path(article))
      expect(flash[:notice]).to eq('Article published')
    end

    it 'notifies subscribers' do
      subscriber = create(:user)
      article.subscribe(subscriber)

      post article_publish_path(article)

      expect(NotificationJob).to have_been_enqueued.with(article, :published)
    end
  end
end
```

## Best Practices

### DO

- Use Inertia Rails official matchers (`inertia: true` flag)
- Test component names with `render_component`
- Test props with `include_props` for partial matching
- Test exact props with `have_exact_props` when needed
- Test business logic in models
- Test happy paths and edge cases
- Use factories for test data
- Keep tests fast
- Test POROs like models
- Test components with Vitest and Testing Library
- Test full flows with system tests (Capybara/Cypress)

### DON'T

- Create custom Inertia helpers when official ones exist
- Test internal implementation details
- Skip edge cases
- Create test data manually
- Use slow operations unnecessarily
- Test frontend logic in backend tests
- Duplicate validation tests
- Test third-party libraries

## Testing Helpers

### Inertia Rails Built-in Helpers

Inertia Rails provides built-in helpers when you `require 'inertia_rails/rspec'`:

```ruby
# Access component name
expect(inertia.component).to eq 'Articles/Index'

# Access props
expect(inertia.props[:articles]).to be_an(Array)

# Access view data
expect(inertia.view_data[:meta]).to eq 'Foo bar'
```

### Additional Helpers (Optional)

```ruby
# spec/support/inertia_helpers.rb
module InertiaHelpers
  def render_inertia(component_name)
    expect(inertia).to render_component component_name
  end

  def have_props(expected_props)
    expect(inertia).to include_props(expected_props)
  end

  def have_view_data(expected_data)
    expect(inertia).to include_view_data(expected_data)
  end

  def inertia_errors
    inertia.props[:errors] || {}
  end

  def inertia_flash
    inertia.props[:flash] || {}
  end
end

RSpec.configure do |config|
  config.include InertiaHelpers, type: :request
  config.include InertiaHelpers, inertia: true
end
```

### Testing with Shared Props

```ruby
# spec/requests/articles_spec.rb
RSpec.describe "/articles", inertia: true do
  before do
    # Configure shared props in test
    InertiaRails.configure do |config|
      config.share do |controller|
        {
          auth: {
            user: controller.current_user
          },
          flash: controller.flash.to_hash
        }
      end
    end
  end

  describe '#index' do
    let(:user) { create(:user) }

    before { sign_in user }

    it "includes shared props" do
      get articles_path

      # Shared props are included in props
      expect(inertia).to include_props({
        auth: {
          user: {
            id: user.id,
            name: user.name
          }
        }
      })
    end
  end
end
```

### Testing Lazy Props

```ruby
# spec/requests/articles_spec.rb
RSpec.describe "/articles", inertia: true do
  describe '#show' do
    let(:article) { create(:article, body: 'Long content...' * 100) }

    it "includes lazy props" do
      get article_path(article)

      # Lazy props are loaded
      expect(inertia).to include_props({
        article: {
          id: article.id,
          title: article.title
        },
        body: article.body,
        comments: []
      })
    end

    it "does not load lazy props when not requested" do
      get article_path(article, format: :json)

      # Check specific lazy prop isn't loaded if using partial reloads
      expect(inertia.props[:body]).to be_nil
    end
  end
end
```

### Factory Bot Setup

```ruby
# spec/factories/articles.rb
FactoryBot.define do
  factory :article do
    title { 'Test Article' }
    body { 'Test ' * 50 }
    excerpt { 'Test excerpt' }
    published { false }
    archived { false }

    association :author, factory: :user

    trait :published do
      published { true }
      published_at { Time.current }
    end

    trait :archived do
      archived { true }
      archived_at { Time.current }
    end
  end
end
```

## Reference Implementation

For complete examples, see:

- `spec/models/article_spec.rb` - Model tests
- `spec/requests/articles_spec.rb` - Controller tests with Inertia Rails matchers
- `spec/system/articles_spec.rb` - System tests with Capybara
- `frontend/pages/Articles/__tests__/Index.test.jsx` - Component tests

## Further Reading

- [Inertia Rails Testing Documentation](https://inertia-rails.dev/guide/testing)
- [RSpec Documentation](https://rspec.info/)
- [Testing Library Documentation](https://testing-library.com/)
- [Vitest Documentation](https://vitest.dev/)
- [Capybara Documentation](https://teamcapybara.github.io/capybara/)
- [Cypress Documentation](https://docs.cypress.io/)
