Got some time in the summer so I'd like to have this web-app running again.

### Clone the repo
```
git clone git@github.com:zkytony/koolio.git
```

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
5. Check rails version
```
$ rails --version
Rails 5.2.0
```

