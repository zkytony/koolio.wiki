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


### Run the App
1. Clone the repo
```
git clone git@github.com:zkytony/koolio.git
```

2. Run bundle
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

