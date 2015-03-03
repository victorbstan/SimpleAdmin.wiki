Welcome to the SimpleAdmin wiki!

# Installation

`gem install simple_admin_rails`

RubyGems page: https://rubygems.org/gems/simple_admin_rails

# Setup

To start using SimpleAdmin, first mount a route, then add some simple configuration directives in an initializer.

In your `routes.rb` file add:

`mount SimpleAdmin::Engine => "/admin"`

SimpleAdmin is now accessible to you at `/admin/`.

Default values:

* username = "admin"
* password = "password"
* site name = "Administration"

## Initializer

Add the initializer file: `/config/initializers/simple_admin.rb`

Configure the following setup options:

```ruby
SimpleAdmin.setup do |setup|

  # Authentication
  setup.config_username = ""
  setup.config_password = ""

  # Setup

  # Name to appear in the admin interface
  setup.config_site_name = ""
  # Models you don't want to appear in the admin interface
  setup.config_model_blacklist = []
  # Columns you don't want to see in the admin interface
  setup.config_visible_columns_blacklist = []
  # Columns you don't want to be able to edit
  setup.config_editable_columns_blacklist = []
  # Models you do want to be able to create new entries for
  setup.config_creatable_models_whitelist = []
  # Use primarily for join tables or belongs to many associations
  setup.config_editable_associations_whitelist = {
    # "Model" => [:association]
    # Example: "Question" => [:groups]
  }
  # Extensions accessible from the admin interface
  # Place your extension in your `lib` folder (recommended, not required)
  # Don't forget to require your extension at the top of this file
  # Example: require "demo_extension.rb"
  setup.config_extensions = [
    # Example: DemoExtension
  ]
end
```

The following setup example has some real world values:

```ruby
require "demo_extension.rb" # if you have en extension you want to add

# Sample setup for SimpleAdmin
SimpleAdmin.setup do |setup|

  # Authentication
  setup.config_username = "admin"
  setup.config_password = "bob"

  # Setup

  # Name to appear in the admin interface
  setup.config_site_name = "My Site Name"
  # Models you don't want to appear in the admin interface
  setup.config_model_blacklist = []
  # Columns you don't want to see in the admin interface
  setup.config_visible_columns_blacklist = ["created_at", "updated_at"]
  # Columns you don't want to be able to edit
  setup.config_editable_columns_blacklist = ["id", "created_at", "updated_at", "post_id"]
  # Models you do want to be able to create new entries for
  setup.config_creatable_models_whitelist = ["Post"]
  # Use primarily for join tables or belongs to many associations
  setup.config_editable_associations_whitelist = {
    # "Model" => [:association]
    # Example: "Question" => [:groups]
    "Comment" => ["post"]
  }
  # Extensions accessible from the admin interface
  # Place your extension in your `lib` folder (recommended, not required)
  # Don't forget to require your extension at the top of this file
  # Example: require "demo_extension.rb"
  setup.config_extensions = [
    # Example: DemoExtension
    DemoExtension
  ]
end
```

# Extensions

To add your own extensions you will need two files minimum: a ruby file in your lib folder (or somewhere else in your project that is accessible to the initializer when required) and a view file for the extension in your `views` folder. 

For example, let's create a very simple extension that accepts simple form input.

#### Create the extension file `/lib/demo_extension.rb` with the following content:

```ruby
class DemoExtension
  # expected and available entry points from/into the controller
  attr_accessor :form_params, :flash_alert, :flash_notice

  def process!
    # do something with form_params
    # return true or false (will display appropriate flash notice of alert)
    # set flash alert `self.flash_alert` for process failure
    # and flash notice `self.flash_notice` for process sucess
  end

  # other optional custom methods
  def greeting
    "Hello World, from DemoExtension"
  end

  # set and forget default flash messages

  def flash_notice=(message="Successfully processed.")
    @flash_notice = message
  end

  def flash_alert=(message="An error occured while processing.")
    @flash_alert = message
  end
end
```

#### Create the view file corresponding to this extension `/app/views/simple_admin/extensions/demo_extension.html.erb` with the following content:

```ruby
<h1>Demo Extension</h1>

<p>
  <%= @extension_instance.greeting %>
</p>

<%= form_tag admin_extension_post_path(@extension.view_name),  method: :post, multipart: true do %>
  <div class="form-group">
    <label>
      File name
      <input type="text" name="extension[file_name]" class="form-control">
    </label>
  </div>

  <div class="form-group">
    <label>
      Upload a file
      <input type="file" name="extension[file]">
    </label>
  </div>

  <div class="form-actions">
    <button type="submit" class="btn btn-primary">Upload</button>
  </div>
<% end %>
```

#### After you have created your extension, don't forget to add it to the initializer.

Add `require "demo_extension.rb"` at the top of `/config/initializers/simple_admin.rb`.

And to the setup block: 

```ruby
SimpleAdmin.setup do |setup|
  setup.config_extensions = [
    DemoExtension
  ]
end
```

#### Sample

To see an example application that makes use of SimpleAdmin check out: https://github.com/victorbstan/sample_project_with_simple_admin 