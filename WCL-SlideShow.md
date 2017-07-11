### Plugin elements

* JavaScript : js/wcl-slideshow.js
* HTML Markup (with example parameters): 
```
<div class="wcl-slideshow-container" data-slide-mode="auto" data-slide-interval="3000" data-slide-fit="contain" data-slide-clip="true">
    <img src="..." alt="...">
    <img src="..." alt="...">
    ...
    <img src="..." alt="...">
</div>
```

* CSS        : css/wcl-slideshow.css

### About WCL-SlideShow

SlideShow is quick way to create slide shows from your images. As you can see in markup example above - just put your images into html code and wrap it in container with ".wcl-slideshow-container" class.

That's all.

You don't have to put any additional parameters to make your slideshow work, but with parameters you can customize your slideshow's behavior.

### How to add WCL-SlideShow to your project?

This plugin needs JavaScript file (js/wcl-slideshow.js), CSS for some styling (css/wcl-slideshow.css) and you have to put your images into container with .wcl-slideshow-container class in your HTML code.

### How WCL-SlideShow works?

This plugin displays all images from your SlideShow container in order, according to given parameters. You can change slide changing method (auto, manual), time interval between two slides, method of fitting image into container.

### Parameters

You can set plugins' parameters by data-... attributes of slideshow container. Take a look at the markup example at the top of this page to see how to write params in your HTML code.

Parameters are:

* data-slide-mode
* data-slide-interval
* data-slide-fit
* data-slide-clip

#### data-slide-mode

Valid values: 
* "auto" - your slides will change automatically after given period of time
* "manual" - your slides will change only when you click your slide
* "default" - your slides will change automatically after given period of time but you can also change slides with your mouseclick.

When you ommit this parameter deafult value "default" will be set.

#### data-slide-interval

Valid values: 
* "number" - integer value (0 or greater) - time between two slides in miliseconds (1000=1sec)

When you ommit this parameter or given value is not valid, slideshow will use default value "5000"

#### data-slide-fit

This parameter says how to fit every image into slideshow container.

Valid values:
* "cover" - image will be proportionally resized to cover whole area of container and centered horizontally and vertically
* "contain" - image will be proportionally resized to display whole image inside of the container and then centered horizontally and vertically
* "width" - image will fit it's width to containers width, height will be calculated proportionally
* "height" - image will fit it's height to container height, width will be calculated proportionally
* "none" - image will not be resized by plugin but will be displayed according to CSS settings. In initial CSS for this plugin default values for IMG are: { width: 100%; height: auto } so images will be displayed as with "width" parameter.

When you ommit this parameter slideshow will use default value "none".

#### data-slide-clip

This parameter says what to do if the image is larger than container - to clip it or not.

Valid values:
* "true" - clip image
* "false" - do not clip image - resize container to images' size.

