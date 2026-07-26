## Request

Values `1`, `t`, `true`, `y` and `yes` will be seen as truthy values. All other values will be seen as falsey values.

```
?filters[visible]=1
?filters[is_visible]=1
?filters[visibility]=1
```

## Controller

```
class PostsController < ApplicationController
  include Toller

  # Model scope is not needed when filtering on a field name
  filter_on :visible, type: :boolean

  # Used when aliasing a field name. Useful when you have a particularly ugly field name and you want to clean it up a little
  filter_on :is_visible, type: :boolean, field: :visible

  # Used when you want to do something a bit more complex with the filtering. If `scope_name` is not provided, the scope name would be assumed to be `visibility`
  filter_on :visibility type: :scope, scope_name: :filter_on_visibility

  def index
    render json: retrieve(Post.all)
  end
end
```

## Model

```
class Post < ApplicationRecord
  # Needed only when a filter specifies this is needed
  scope :filter_on_visibility, ->(value) { where(visible: %w[1 t true y yes].include?(value)) }

  # or

  # Let Toller check for a truthy value
  scope :filter_on_visibility, ->(value) { where(visible: Toller.truthy(value) }
end
```