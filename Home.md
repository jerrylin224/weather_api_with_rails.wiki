Welcome to the weather_api_with_rails wiki!

# Why add api_controller.rb
We do this because we can add some specific action, so we can make sure it return json format everytime.

```ruby
class ApiController < ApplicationController
  before_action :set_default_format

  private

    def set_default_format
      request.format = :json
    end
end
```