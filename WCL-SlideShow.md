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

SlideShow is quick way to create slide shows from your images. As you can see in markup example above - just put your images into html code and wrap it in container with .wcl-slideshow-container class.

That's all.

You don't have to put any additional parameters to make your slideshow work, but with parameters you can customize your slideshow's behavior.

### How to add WCL-SlideShow to your project?

This plugin needs JavaScript file (js/wcl-slideshow.js), CSS for some styling (css/wcl-slideshow.css) and you have to put your images into container with .wcl-slideshow-container class in your HTML code.

### How WCL-PreSpaceCutter works?

Basically WCL-PreSpaceCutter removes spaces from left side of your preformatted text but keeps line structure of this text. If the first or the last line of text is empty or spaces-only - it is also removed. That's all. What does it mean for you? You can write your pre-formatted text code according to your code indentations and plugin will remove unecessary spaces on-fly assuming that your leftmost line starts at the left border of the container. 

### Which elements are processed?

By default WCL-PreSpaceCutter processes CODE elements which are direct children of PRE elements ( pre > code) and all PRE elements. In most cases this is enough, but it's very easy to change this selection of elements beacause plugin starts with parameter which is simple jQuery selector. Take a look into source code of the plugin - it starts in first lines. If you want to change processed elements just change parameter in wclPreSpaceCutterRun() - according to jQuery selector rules. You can select elements with particular ID or class, but remember: this plugin checks type of element first - if element is CODE then plugin processes html code of this element, if element is not CODE then plugin processes all text nodes of the element. 

