The default parameter key for filters is `filters`. Is this needs to be modified for some reason, this can be done per controller.

## Request

```
?filtrations[visible]=1
```

## Controller

```
class PostsController < ApplicationController
  include Toller

  filter_on :visible, type: :boolean

  def index
    render json: retrieve(Post.all)
  end

  # Define a custom parameter key for filters
  def filter_param_key
    :filtrations
  end
end
```