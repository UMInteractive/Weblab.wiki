# Intro to javascript

### WHAT IS JAVASCRIPT?

Javascript is a programming language primarily  used to interact with elements of the DOM (Document Object Model).

Javascript can be placed:

* In your html file inside script tags in the
 * body
 * head
* Can be placed externally

### WHAT IS JQUERY?

jQuery is a library (collection of code) designed to facilitate working with the DOM.

#### 2 WAYS TO USE JQUERY

Download and place in your js folder

[Right click and save link as to download jQuery](https://code.jquery.com/jquery-3.2.1.min.js)

#### Local Version

```HTML
<script src="js/jquery-3.2.1.min.js"></script>
```

#### Remote Version

```HTML
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
```

#### At the end of the body

```javascript
    $(document).ready(function(){
          //all js goes in here

        });
```
### .css();

```javascript
$(".box").css("background-color", "blue");
```

Allows you to change the css of a given tag

### .html();

```javascript
$("#replace").html("<p>More information #1</p>");

```

Replaces a given tags html content

### .show() .hide();

```javascript

$("#clickBox").show();

$("#clickBox").hide();

```

### .toggle();

```javascript


$("#toggleBox").toggle(1000);

```
