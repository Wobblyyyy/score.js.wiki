# Simple usage
If you use [WebStorm](https://www.jetbrains.com/webstorm/) as I do, you're already at a huge advantage in terms of learning how to use score.js. I can't speak from experience, but there's probably some other IDEs which provide similar functionality in terms of auto-complete and showing you what functions you have available, but regardless, the best way to get to know score.js is to check out the source code and learn from there. Given how small of a project score.js still is, it shouldn't take more than 10-15 minutes to read through most of score.js's codebase. Additionally, all of the code is well documented, and internal functions which a user doesn't need to touch to make magic happen are clearly marked as such. Regardless, if you'd still like to continue on and read this documentation instead of the documentation provided in the source code, 1. you can't say I didn't tell you so and 2. I don't think I'm going to be able to fit everything in a couple wiki pages.
## Basic document-object-model manipulation
Most of score.js is still centered around DOM manipluation, and making it very easy to do so.
## Base function
The base function in score.js is simply an underscore, as such -
```
_("").<>
```
... where "" represents a search-tag, and where <> represents a prototype function.
## Prototypes
score.js is based entirely around prototypes of the function _().
### HTML
**Usage** Used to get or set the raw HTML value of an object on the document.
**Example**
```
_("$ex").html("<p> More HTML!</p>");
```
### VALUE
**Usage** Used to get or set the value of an object, specifically inputs and so on and so forth.
**Example**
```
const t = _("$ex").value();
```
### APPEND and PREPEND
**Usage** Used to prepend (insert before) or append (insert after) raw HTML.
**Example**
```
for (var f of template)
{
  _("$ex").append("<h1>" + f.name + "</h1>" + "<p>" + f.text + "</p>");
}
```
### SHOW and HIDE
**Usage** Used to show or hide elements.
**Example**
```
_("$ex").hide();
setTimeout(function ()
{
  _("$ex").show();
}, 1000);
```
### ATTRIBUTE
**Usage** Used to get or set an element's attribute. Takes two parameters - one being the string name of the attribute, and the other being the new value (optional).
**Example (getting)**
```
var elementStyle = _("$ex").attribute("style");
```
**Example (setting)**
```
_("$ex").attribute("style", elementStyle);
```