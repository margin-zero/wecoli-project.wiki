### Plugin elements

* JavaScript : js/wcl-flipcard.js
* HTML Markup (with example parameters): 
```
    <div class="wcl-flipcard-container wcl-flipcard-normal">
        <div class="wcl-flipcard-front">
        </div>
        <div class="wcl-flipcard-back">
        </div>
    </div>
```

* CSS        : css/wcl-flipcard.css

### About WCL-FlipCard

FlipCard is element working like playing card. It has two sides - "front" and "back" and you can see only one side at the time. Initially you can see "front" side of the FlipCard and when you hover mouse over this component - it flips over showing you it's back. When you move your mouse out it flips again to initial position. 

### How to add WCL-FlipCard to your project?

This plugin needs JavaScript file (js/wcl-flipcard.js), CSS (css/wcl-flipcard.css) and you have to create specific markup in your HTML:

    <div class="wcl-flipcard-container wcl-flipcard-normal">
        <div class="wcl-flipcard-front">
        </div>
        <div class="wcl-flipcard-back">
        </div>
    </div>

### How WCL-FlipCard works?

As you can see above - WCL-FlipCard is made of two content containers: .wcl-flipcard-front oraz .wcl-flipcard-back. Put your HTML content into these two containers. When page is loaded you will se only front side container. When you move your mouse over FliCard it flips - turning around Y axis. That's all.