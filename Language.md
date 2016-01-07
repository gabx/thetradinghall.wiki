# Language


## Ruby

By default, when running gem, gems are installed per-user (into ```~/.gem/ruby/```), instead of system-wide (into ```/usr/lib/ruby/gems/```). This is considered the best way to manage gems, because otherwise they might interfere with gems installed by **dnf**.

To initialize your environment, run the following commands:
```
$ gem install bundler
$ bundle init
Writing new Gemfile to ~/Gemfile
```
By default, Bundler installs gems system-wide, which is contrary to the behaviour of gem itself. To correct this, a line has been added in ```/etc/profile.d/custom-profile.sh```:
```
export GEM_HOME=$(ruby -e 'print Gem.user_dir')
```
List your environment variables (below example is for user _gitlab_):
```
$ gem env
RubyGems Environment:
  - RUBYGEMS VERSION: 2.4.6
  - RUBY VERSION: 2.2.2 (2015-04-13 patchlevel 95) [x86_64-linux]
  - INSTALLATION DIRECTORY: /storage/gitlab/.gem/ruby
  - RUBY EXECUTABLE: /usr/bin/ruby
  - EXECUTABLE DIRECTORY: /storage/gitlab/bin
  - SPEC CACHE DIRECTORY: /storage/gitlab/.gem/specs
  - SYSTEM CONFIGURATION DIRECTORY: /etc
  - RUBYGEMS PLATFORMS:
    - ruby
    - x86_64-linux
  - GEM PATHS:
     - /storage/gitlab/.gem/ruby
     - /usr/share/gems
     - /usr/local/share/gems
  - GEM CONFIGURATION:
     - :update_sources => true
     - :verbose => true
     - :backtrace => false
     - :bulk_threshold => 1000
  - REMOTE SOURCES:
     - https://rubygems.org/
  - SHELL PATH:
     - /usr/local/bin
     - /bin
     - /usr/bin
     - /usr/local/sbin
     - /usr/sbin
```

For more gem commands, please run:
```
$ gem help command
```

## Perl

If no other indication is given, Perl system modules will be installed in ```/usr/local/bin```.

## Python



## R
**R** package has been built with intel MKL and compiler. As there is no such built package for Fedora, one ```R-intel``` is build from a [_.spec_ file]{https://github.com/gabx/r-project/tree/master/R-mkl}


## PHP

(Dependency manager for PHP)[https://getcomposer.org/download/]
```
# curl -sS https://getcomposer.org/installer | php
# mv composer.phar /usr/local/bin/composer
```

* composer update
This command will update dependencies set in the **composer.json** file 

```
$ su
# composer update
```

## Ressources
[R: From Json to table](http://www.r-bloggers.com/from-json-to-tables/?utm_source=feedburner&utm_medium=email&utm_campaign=Feed%3A+RBloggers+%28R+bloggers%29)

[R and MongoDb](http://www.r-bloggers.com/getting-started-with-mongodb-in-r/?utm_source=feedburner&utm_medium=email&utm_campaign=Feed%3A+RBloggers+%28R+bloggers%29)
