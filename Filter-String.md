## Request

```
?filters[title]=hello world
?filters[titled]=hello world
?filters[title_contains]=hello
```

## Controller

```
class PostsController < ApplicationController
  include Toller

  # Model scope is not needed when filtering on a field name
  filter_on :title, type: :string

  # Used when aliasing a field name. Useful when you have a particularly ugly field name and you want to clean it up a little
  filter_on :titled, type: :string, field: :title

  # Used when you want to do something a bit more complex with the filtering. If `scope_name` is not provided, the scope name would be assumed to be `title_contains`
  filter_on :title_contains type: :scope, scope_name: :filter_on_title_contains

  def index
    render json: retrieve(Post.all)
  end
end
```

## Model

```
class Post < ApplicationRecord
  # Needed only when a filter specifies a scope is needed
  scope :filter_on_title_contains, ->(value) { where('title LIKE ?', "%#{value}%") }
end
```