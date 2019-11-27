Today I wanted to add the [recaptcha](https://github.com/ambethia/recaptcha) gem to koolio app. However, after typing
```
gem 'recaptcha'
```
and run `bundle`, I first get errors related to `carrierwave`, about "permission denied" in ".git/FETCH_HEAD". It was also related to the line I had in the `Gemfile`:
```
gem 'carrierwave', git: "carrierwave/carrierwave.git"
```
I changed it to the `https` path to their repository. Then, I ran `bundle` again, but got some other errors, along the lines of
```
Bundler could not find compatible versions for gem “railties” for ...
``` 
Long story short, I found an effective way to debug these things. I commented out all lines in `Gemfile`. Removed `Gemfile.lock`. Then, I run `bundle` on every line of `gem` until the error occurs.

The funny thing is, last time I worked on this was about December/January of 2018/2019. Around that time the `bundler` version 1.17.3 was released. This was the last version of 1.x.x. After that, the releases were all about bundler 2.0+. AND, the `rails` version 4.2.x gem requires bundler to be < 2.0. Therefore, if you want to use the new bundler, you cannot use rails 4.x any more. you have to move on to rails 5.x which is very forceful.

Anyway. For bundle commands, refer to [here](https://bundler.io/v2.0/man/bundle.1.html). Avoid running `bundle` command by itself (seems to be complicated, refer to this [issue](https://github.com/bundler/bundler/issues/1452))