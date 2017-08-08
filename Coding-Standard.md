We use shellcheck and rubocop to promise the basic consistency and quality of shell and ruby codes respectively. It is valuable to go through the docs to check out some good practices, and try.

# Shellcheck
Getting started
```
$ sudo apt-get install shellcheck
$ shellcheck path/to/file
```
Reference
* [shellcheck](https://github.com/koalaman/shellcheck)
* [Google shell style guide](https://google.github.io/styleguide/shell.xml)

# Rubocop
Getting started
```
$ cd path/to/lkp-tests
$ sudo -E gem install bundler
$ bundle install
$ rake rubocop
$ rake rubocop file="lib/**/*.rb" # check all rb files under lib
$ rake rubocop file=pattern/of/files # match arbitrary pattern
```
Reference
* [Ruby style guide](https://github.com/bbatsov/ruby-style-guide)
* [Rubocop default config](https://github.com/bbatsov/rubocop/blob/master/config/default.yml)