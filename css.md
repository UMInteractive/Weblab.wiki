# CSS

[CSS Slides](https://github.com/zevenrodriguez/CIM111/blob/master/slides/CSS.pdf)

[CSS Reference](https://css-tricks.com/almanac/)

[CSS Snippets](https://css-tricks.com/snippets/css/)

[&#x1f453; How CSS Works](https://developer.mozilla.org/en-US/docs/Learn/CSS/Introduction_to_CSS/How_CSS_works)

CSS works by using selectors. Selectors are the ways you target elements on the page.

CSS can be written using three methods:

### External Stylesheet

An external stylesheet is when you have your CSS written in a separate file with a .css extension, and you reference it from an HTML <link> element. This is the preferred method of loading your styles.

```<link rel="stylesheet" type="text/css" href="mystyle.css">```

### Internal Stylesheet (AVOID)

An internal stylesheet is where you don't have an external CSS file, but instead place your CSS inside a <style> element, contained inside the HTML <head>. Use this only in single page sites or when you want to overwrite a linked stylesheet called before. The HTML would look like this:

```html
<head>
 <style>
  p{
   color: green;
  }

 </style>

<head>
```

### Inline Style (AVOID)

Inline styles are CSS declarations that affect one element only, contained within a style attribute:

```<h1 style="color:blue;margin-left:30px;">This is a heading.</h1>```

## CSS Basics

### The Declaration Block

Basic Structure

![Basic CSS Declaration](https://raw.githubusercontent.com/UMInteractive/Weblab/master/images/basic-structure.png)

Multiple Selectors

![Multiple selectors](https://raw.githubusercontent.com/UMInteractive/Weblab/master/images/multiple-selectors.png)

A Declaration

![CSS Declaration](https://raw.githubusercontent.com/UMInteractive/Weblab/master/images/declaration.png)

Declaration Blocks

![CSS Declaration Blocks](https://raw.githubusercontent.com/UMInteractive/Weblab/master/images/declaration-blocks.png)




## Selectors

### Element Selectors

Element selectors can be applied to HTML elements (tags) in your document.

Here is some HTML:

```html
<p>all the paragraphs are orange</p>
<div>all the divs must be green</div>
```

Here is some CSS:

```css
p {
   color: orange;
}
div {
   color: green;
}
```

<p data-height="265" data-theme-id="0" data-slug-hash="pprLqb" data-default-tab="html,result" data-user="grinfax" data-embed-version="2" data-pen-title="CSS Element" class="codepen">See the Pen <a href="https://codepen.io/grinfax/pen/pprLqb/">CSS Element</a> by Kim Grinfeder (<a href="https://codepen.io/grinfax">@grinfax</a>) on <a href="https://codepen.io">CodePen</a>.</p>
<script async src="https://production-assets.codepen.io/assets/embed/ei.js"></script>


## LOADING AN EXTERNAL FONT

[Google Fonts](https://fonts.google.com/)

You can link your font

<link href="https://fonts.googleapis.com/css?family=Roboto" rel="stylesheet">

Or include this at the top of your with in your style tag or external CSS Document

@import url('https://fonts.googleapis.com/css?family=Roboto');

In your css:

font-family: 'Roboto', sans-serif;
