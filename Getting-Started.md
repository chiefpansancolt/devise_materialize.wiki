Devise Materialize gem is here to generate you devise view in a materialize styled format with or w/o simple_form.
This gem is not intended to live forever in your gemfile. It must be in your gemfile to load the resources needed from the generator.
Below in the installation section will detail out which gems to install for all to work.

## Installation

Add these lines to your application's Gemfile:

```ruby
# Required gems so you don't have to add files manually
gem "devise"
gem "materialize-sass"
gem "material_icons"

# Required if using HAML
gem "haml"

# Required if using Slim
gem "slim"

# Required if using Simple Form
gem "simple_form"

gem "devise_materialize", "~>1.0.0"
```

## Usage

[devise](https://github.com/plataformatec/devise), [materialize-sass](https://github.com/mkhairi/materialize-sass) and [material_icons](https://github.com/Angelmmiguel/material_icons) are required in your gemfile to enable the views to generate without error and in the proper style.

| Command Line Flags      | Description                            | Defaults | Options                  |
| ----------------------- | -------------------------------------- | -------- | ------------------------ |
| NAMESPACE               | What is the model name used for devise | Devise   | Devise, Users, Admins, etc |
| -f / --form-engine      | Define a form Engine to use            | default  | default, simple_form     |
| -v / --view-engine      | Define a View Engine to use            | erb      | erb, haml, slim          |

### Basic Usage

```bash
$ rails g devise_materialize:install
```
This will generate the basic views of devise based on defaults

### Parameters Defined

If you plan to use simple form using this gem [simple_form_materialize](https://github.com/techgurupezza/simple_form_materialize) to install a config file with all wrappers defined as used in this gem.

```bash
$ rails g devise_materialize:install Users --form-engine simple_form --view-engine haml
```
This will generate the views in simple form usage and HAML syntax
