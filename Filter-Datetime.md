## Request

```
?filters[published_at]=1776-07-04 03:41:18
?filters[published_on]=1776-07-04 03:41:18
?filters[published_after]=1776-07-04
?filters[published_at][]=1775-11-10 15:41:18&filters[published_at][]=1776-07-04 03:41:18 # Multiple filters
?filters[published_at]=1775-11-10..1776-07-04 # Inclusive range
?filters[published_at]=1775-11-10...1776-07-04 # Exclusive range
```

## Controller

```
class PostsController < ApplicationController
  include Toller

  # Model scope is not needed when filtering on a field name
  filter_on :published_at, type: :datetime

  # Used when aliasing a field name. Useful when you have a particularly ugly field name and you want to clean it up a little
  filter_on :published_on, type: :datetime, field: :published_at

  # Used when you want to do something a bit more complex with the filtering. If `scope_name` is not provided, the scope name would be assumed to be `published_after`
  filter_on :published_after type: :scope, scope_name: :filter_on_published_after

  def index
    render json: retrieve(Post.all)
  end
end
```

## Model

```
class Post < ApplicationRecord
  # Needed only when a filter specifies this is needed
  scope :filter_on_published_after, ->(value) { where('published_at > ?', value) }
end
```