## Request

```
?sort=position # ascending
?sort=-position # descending
?sort=positioning # ascending
?sort=-positioning # descending
?sort=positioned # ascending
?sort=-positioned # descending
```

## Controller

```
class PostsController < ApplicationController
  include Toller

  # Model scope is not needed when filtering on a field name
  sort_on :position, type: :integer

  # Used when aliasing a field name. Useful when you have a particularly ugly field name and you want to clean it up a little
  sort_on :positioning, type: :boolean, field: :position

  # Used when you want to do something a bit more complex with the filtering. If `scope_name` is not provided, the scope name would be assumed to be `positioned`
  filter_on :positioned type: :scope, scope_name: :sort_on_positioned

  def index
    render json: filtrate(Post.all)
  end
end
```

## Model

```
class Post < ApplicationRecord
  # Needed only when a filter specifies this is needed
  scope :sort_on_positioned, ->(direction) { order(position: direction) }
end
```