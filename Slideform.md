Welcome to Slideform documentation. Here you will find everything neccesary to run Slideform in your own project. 

## Why Slideforms? 

There are plenty of good services to generate full page forms, but these are paid and sometimes we need to integrate these kind of forms to existing projects. 

In my particular case, I needed users to fill the form using their mobile phones just before we started a treeking journey. I needed the form to be fast and easy to fill. This is why I created slideforms. 

The plugin runs on top of jQuery and there's a small footprint. It leverages features from other plugins to make it's job (we don't reinvent the wheel). 

# How to Start using Slideforms? 

The first step is to create a form element. Then, every slide within the form uses the `.slideform-slide` class to be recognized as a slide. 

Within each slide, you must add a `.slideform-group` div to enclose all content. This will serve as the contener to serve and hold the inputs and any other content you might want to add. 

```html
<div class="slideform-slide">
    <div class="slideform-group">
        <!-- your content goes here -->
    </div>
</div>
```
