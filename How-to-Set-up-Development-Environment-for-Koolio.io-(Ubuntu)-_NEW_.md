Got some time in the summer so I'd like to have this web-app running again. I will keep using Rails 4.2.X.

### Install Ruby, Rails, PostgreSQL
1. Update the package manager
```
sudo apt-get update
```

2. Install Ruby
```
sudo apt-get install ruby-full build-essential
```

3. Install [RubyGems](https://rubygems.org/pages/download). RubyGems is a package management framework for Ruby.
```
sudo apt-get install rubygems
```

4. Install rails, sqlite, and its ruby gem.
```
sudo gem install rails
sudo apt-get install libsqlite3-dev
sudo gem install sqlite3
```

5. Install nodejs (runtime JavaScript):
```
sudo apt-get install nodejs
```


### Run the App
1. Clone the repo
```
git clone git@github.com:zkytony/koolio.git
```

2. Setup and Configurations
```
sudo bundle install
```
Note that in `Gemfile`, the version of `pg` gem should be `~> 0.15` (for the time being).

3. Add `database.yml`
```yaml
development:
  adapter: postgresql
  encoding: unicode
  database: database_name
  pool: 5
  username: user_name
  password: password
  
test:
  adapter: postgresql
  encoding: unicode
  database: database_name
  pool: 5
  username: user_name
  password: password
```

3. Add `local_envs.yml`. This file should not be added into the repository.
```
RAILS_ENV: development

ENABLE_MAILER: 'off'
NOTIFICATION_EMAIL: none
MAILER_ADDR: none
MAILER_PORT: none
MAILER_DOMAIN: none
MAILER_PASSWORD: none
RAILS_SERVE_STATIC_FILES: none

STORAGE_TYPE: file
AWS_ACCESS_KEY_ID: none
AWS_SECRET_ACCESS_KEY: none
AWS_S3_BUCKET: none
```

4. Install imagemagick
```
sudo apt-get install imagemagick
```

5. Setup datbasa
```
rake db:migrate
rake db:setup
```

6. Setup RSpec for testing. In `Gemfile`, use the following specifications for RSpec and Shoulda-Matchers:
```ruby
gem 'rspec-rails', '~> 3.4', '>= 3.4.2'
gem 'shoulda-matchers', '~> 3.1', '>= 3.1.1'
``` 
In `spec/rails_helper.rb`, add the following
```ruby
require 'rspec/rails'
require 'shoulda/matchers'
...
Shoulda::Matchers.configure do |config|
  config.integrate do |with|
    with.test_framework :rspec
    with.library :rails
  end
end
```
7. Run RSpec tests
```
rspec spec/models
```
8. Configure e-mail service (for Gandi):

Refer to [https://wiki.gandi.net/en/simple/smtp](https://wiki.gandi.net/en/simple/smtp)

```yaml
NOTIFICATION_EMAIL: 'donotreply@koolio.io'
MAILER_ADDR: 'mail.gandi.net'
MAILER_PORT: '465'
MAILER_DOMAIN: 'koolio.io'
MAILER_USERNAME: 'donotreply@koolio.io'
MAILER_PASSWORD: PASSWORD
```