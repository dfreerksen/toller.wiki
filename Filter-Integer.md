## Request

```
?filters[position]=1
?filters[with_position]=1
?filters[positioned]=1
?filters[position]=[1,2,4] # Array
?filters[position]=1&filters[position]=2&filters[position]=4 # Array
?filters[position]=1..3 # Inclusive range
?filters[position]=1...3 # Exclusive range
```

## Controller

```
class PostsController < ApplicationController
  include Toller

  # Model scope is not needed when filtering on a field name
  filter_on :position, type: :integer

  # Used when aliasing a field name. Useful when you have a particularly ugly field name and you want to clean it up a little
  filter_on :with_position, type: :integer, field: :position

  # Used when you want to do something a bit more complex with the filtering. If `scope_name` is not provided, the scope name would be assumed to be `positioned`
  filter_on :positioned type: :scope, scope_name: :filter_on_positioned

  def index
    render json: retrieve(Post.all)
  end
end
```

## Model

```
class Post < ApplicationRecord
  # Needed only when a filter specifies this is needed
  scope :filter_on_positioned, ->(value) { where(position: value) }
end
```