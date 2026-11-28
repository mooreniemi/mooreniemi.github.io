# [mooreniemi.github.io](http://mooreniemi.github.io/)

## Setup

Install Ruby 3.4.13 (the version in `.ruby-version`) and Bundler, then install
the locked dependencies:

```sh
rbenv install -s 3.4.13
rbenv exec bundle install
```

Keep `Gemfile.lock` so local builds use the checked-in dependency versions.

## Writing and building

```sh
rbenv exec bundle exec jekyll post NAME
rbenv exec bundle exec jekyll publish
rbenv exec bundle exec jekyll build
rbenv exec bundle exec jekyll serve
```

Then `git` workflow and push onto `master` will publish live.
