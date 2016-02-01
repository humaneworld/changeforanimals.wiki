# Assests

## Requirements
Ruby is needed to run the site locally
Dependencies for the project can be installed by running:
```shell
$ bundle install
```


## CSS
The main CSS file is located at `assets/css/hsus.css`. This project uses (Sass)[http://sass-lang.com/] as a preprocessor for CSS. This dependency is installed when you install the assets.

The project includes a `Rakefile` at the root in order to compile changes to the styles. Sass files are located in `assets/sass`. 

## JS
The main JS file is `assets/js/hsus.js`. There is local `assets/js/jquery.min.js` file, in case loading from the Google CDN fails.

## Images
Images are located in the `assets/images` directory. They are organized by the type of content the image is related. For example, a photo of a celebrity is located at `assets/images/celebs/<file name>.<extension>`.


