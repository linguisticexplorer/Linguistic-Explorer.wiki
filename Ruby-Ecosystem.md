The recommended ruby ecosystem for Terraling is as follow

# Manage Ruby version
[Install rbenv](https://github.com/rbenv/rbenv#installation) to manage your rubies. [Install rbenv-build](https://github.com/rbenv/ruby-build#installation) to install rubies. Using rbenv has the advantage of switching to new ruby versions easily, and doing it well.

# Manage Gems
Use [bundler](http://bundler.io/) to download and manage gemsets. Bundler automatically namespaces different versions of gems, so you don't have to worry about collision. Install bundler with:

```sh
gem install bundler
```