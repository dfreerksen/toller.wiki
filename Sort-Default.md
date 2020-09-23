When no sort is specified, you can set a default sort order of records. When a sort order is specified, default sort orders will no longer be applied.

## Controller

```
class PostsController < ApplicationController
  include Toller

  sort_on :sort_on_published_at_desc, type: :scope, default: true
  sort_on :id, type: :integer, default: true

  def index
    render json: filtrate(Post.all)
  end
end
```

## Model

```
class Post < ApplicationRecord
  # A direction is always passed to the scope (`:asc` by default). In this case, we avoid that direction because we want to sort descending by default.
  scope :sort_on_published_at_desc, ->(_direction) { order(published_at: :desc) }
end
```