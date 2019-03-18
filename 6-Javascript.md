# Intro to javascript

### WHAT IS JAVASCRIPT?

Javascript is a programming language primarily  used to interact with elements of the DOM (Document Object Model).

![Document Object Model](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5a/DOM-model.svg/500px-DOM-model.svg.png)

[Author: Birger Eriksson](https://en.wikipedia.org/wiki/Document_Object_Model)

Javascript can be placed:

* In your html file inside script tags in the
 * body
 * head
* Can be placed externally

### WHAT IS JQUERY?

jQuery is a library (collection of code) designed to facilitate working with the DOM.

#### 2 WAYS TO USE JQUERY

Download and place in your js folder

[Right click and save link as to download jQuery](https://code.jquery.com/jquery-3.3.1.min.js)

#### Local Version

```HTML
<script src="js/jquery-3.3.1.min.js"></script>
```

#### Remote Version

```HTML
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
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
Allows you to change the style of a given element

### .addClass();

```javascript
$("#myId").addClass( "yourClass" );

//multiple classes
$("#myId").addClass( "yourClass anotherClass" );

```
Allows you to append a class to a given element

### .removeClass();

```javascript
$("#myId").removeClass( "yourClass" );

//add and remove at the same time
$("#myId").addClass( "yourClass" ).removeClass( "anotherClass" );

```
Allows you to remove a class from a given element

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
Display or hide the matched elements

### .click();

```javascript
$( "#target" ).click(function() {
  console.log(“hello”);
});
```

### .fadeOut() & .fadeIn()

```javascript
 $("#myDiv").fadeOut(1000);
```
Fades out in 1000 milliseconds.
