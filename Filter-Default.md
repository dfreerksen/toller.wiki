When no filter is specified, you can set a default filter of records. When a filter is specified, default filters will no longer be applied.

## Controller

```
class PostsController < ApplicationController
  include Toller

  filter_on :filter_on_not_deleted, type: :scope, default: true

  def index
    render json: retrieve(Post.all)
  end
end
```

## Model

```
class Post < ApplicationRecord
  # A value is always passed to the scope. Since there are no filters, the value is always `nil`.
  scope :filter_on_not_deleted, ->(_value) { where.not(deleted_at: nil) }
end
```