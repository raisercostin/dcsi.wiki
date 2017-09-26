Sometimes you will need to use ruby or some ruby tools. You will need to configure it.

# Ruby vs JRuby
There are two main implementations of ruby: the standard one in c/c++ and JRuby on top of java virtual machine.

# Environments
An ruby environment will contain various 3rd party packages installed with `gem install <package>`.
There are 3 forms:

## Root environment
Install as root via `sudo gem install <package>`. If this is not used you will get a `Permission denied - /var/lib/gems` error. 

This is not recommended as you will give root access to ruby packages.

## User environment
Use a ruby version management tool: [RVM](https://rvm.io/) or [rbenv](https://github.com/sstephenson/rbenv). Rbenv is more lightweight. Rvm is more mature.

### rbenv
- `sudo apt-get install rbenv ruby-build` - Install rbenv.
- `rbenv versions` - list ruby versions
- `rbenv install -l` - list all available ruby versions
- `rbenv install jruby-1.7.0-preview1` - install specific ruby version in the current environment
- `rbenv local jruby-1.7.0-preview1` - selects as local environment that ruby version

## Project environment
Use bundler for this.

# References
- https://stackoverflow.com/questions/11496591/ruby-gem-permission-denied-var-lib-gems-using-ubuntu
  - https://rvm.io/
  - https://github.com/sstephenson/rbenv
- https://blog.metova.com/choosing-a-ruby-version-management-tool
