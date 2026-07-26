Specify sort order of records.

Multiple sort orders can be specified as `?sort=-published_at,id` which would first sort descending by the publication date and then ascending by the id.

## Sort Types

* integer - Sort on an integer column
* string - Sort on a string column
* text - Sort on a text column
* date - Sort on a date column
* time - Sort on a time column
* datetime - Sort on a datetime column
* scope - Sort on an ActiveRecord scope

## Request

```
?sort=position # ascending
?sort=-position # descending
?sort=positioning # ascending
?sort=-positioning # descending
?sort=positioned # ascending
?sort=-positioned # descending
```

Sorting can also be chained

```
?sort=updated_at,-positioned # `updated_at` ascending then, position descending
```

## Controller

```
class PostsController < ApplicationController
  include Toller

  # Model scope is not needed when filtering on a field name
  sort_on :position, type: :integer

  # Used when aliasing a field name. Useful when you have a particularly ugly field name and you want to clean it up a little
  sort_on :positioning, type: :integer, field: :position

  # Used when you want to do something a bit more complex with the filtering. If `scope_name` is not provided, the scope name would be assumed to be `positioned`
  filter_on :positioned type: :scope, scope_name: :sort_on_positioned

  def index
    render json: retrieve(Post.all)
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