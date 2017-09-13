### Plugin elements

* JavaScript : js/wcl-beforeafter.js
* HTML Markup (with example parameters): 
```
    <div class="wcl-beforeafter-container">
        <div class="wcl-beforeafter-before">
        </div>
        <div class="wcl-beforeafter-after">
        </div>
        <div class="wcl-beforeafter-handle">
            <>
        </div>
    </div>
```

* CSS        : css/wcl-beforeafter.css

### About WCL-BeforeAfter

BeforeAfter is simple "slide-between-before-and-after" type plugin. It allows user to cover / uncover content using mouse. 

### How to add WCL-BeforeAfter to your project?

This plugin needs JavaScript file (js/wcl-beforeafter.js), CSS (css/wcl-beforeafter.css) and you have to create specific markup in your HTML:

    <div class="wcl-beforeafter-container">
        <div class="wcl-beforeafter-before">
        </div>
        <div class="wcl-beforeafter-after">
        </div>
        <div class="wcl-beforeafter-handle">
            <>
        </div>
    </div>

### How WCL-BeforeAfter works?

There are three main elements of this plugin: .wcl-beforeafter-before, .wcl-beforeafter-after and .wcl-beforeafter-handle. Put the content you want to present in -before and -after containers and thats all. When your page is loaded you can easily cover / uncover content of these containers using mouse.