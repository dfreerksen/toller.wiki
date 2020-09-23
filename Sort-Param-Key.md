The default parameter key for sorting is `sort`. If this needs to be modified for some reason, this can be done per controller.

## Request

```
?sorting=title
```

## Controller

```
class PostsController < ApplicationController
  include Toller

  sort_on :title, type: :string

  def index
    render json: retrieve(Post.all)
  end

  # Define a custom parameter key for sorting
  def sort_param_key
    :sorting
  end
end
```