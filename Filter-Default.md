When no filter is specified, you can set a default filter of records. When a filter is specified, default filters will no longer be applied.

## Controller

```
class PostsController < ApplicationController
  include Toller

  filter_on :filter_on_not_deleted, type: :scope, default: true

  def index
    render json: filtrate(Post.all)
  end
end
```

## Model

```
class Post < ApplicationRecord
  scope :filter_on_not_deleted, -> { where(deleted_at: nil) }
end
```