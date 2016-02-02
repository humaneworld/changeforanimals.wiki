# Requirements and Installation

Ruby is needed to run the site locally Mac OSX has Ruby installed by default, but we recommend having a Ruby version manager so that you don't have to tinker with system permissions. We recommend using RVM. 

The project is building with ruby 2.2.4.

To install RVM and this version of Ruby use:
```shell
$ \curl -sSL https://get.rvm.io | bash -s stable
$ rvm install 2.2.4 && rvm use 2.2.4 --default
```

The `--default` flag sets this version of Ruby as the default so you don't have to keep switching.

To install the project:
```shell
$ git clone git@github.com:hsus/changing-lives.git
$ gem install bundler
$ bundle install
```

You may need to run the above with `sudo` or update your machine permissions if it fails.

Once you have Ruby installed, you can run the site locally by running:
```shell
$ rake develop
```

The site will be running at http://www.localhost:4000 once it's running.