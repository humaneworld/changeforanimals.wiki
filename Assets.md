# Assets

## Requirements and Installation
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

## CSS
The main CSS file is located at `assets/css/hsus.css`. This project uses (Sass)[http://sass-lang.com/] as a preprocessor for CSS. This dependency is installed when you install the assets.

The project includes a `Rakefile` at the root in order to compile changes to the styles. Sass files are located in `assets/sass`. 

## JS
The main JS file is `assets/js/hsus.js`. There is local `assets/js/jquery.min.js` file, in case loading from the Google CDN fails.

## Images
Images are located in the `assets/images` directory. They are organized by the type of content the image is related. For example, a photo of a celebrity is located at `assets/images/celebs/<file name>.<extension>`.

