# Concept
First of all, let's explain how DisplayJS works. DisplayJS is similar to jQuery on the syntax and some of the functions in it, so it means that DisplayJS will be easy to learn if you take the time to learn it (2h ~ 3h to learn it if you're a **complete** beginner). But, for the rest, DisplayJS was largely inspired and influenced by other frameworks such as Vue.js or Angular. These frameworks proved in the past that they were pretty good for building UIs and what DisplayJS does is bringing this efficiency to everyone, not only advanced developers.
And finally, other languages and other libraries also influenced DisplayJS, such as NumPy for Python 🐍 (only for the array manipulation).

I truly believe that if you guys want to create something but you don't want your code to be super messy and you need something powerful to build your thing, just go with DisplayJS.

# Basics

The main function of DisplayJS is the `$.var()` function. This function helps you rendering variables on the DOM at 10^99999999 km/h (pretty fast though 😂).
>How to use it?

Well, it's super simple. Just look at the example below:

HTMl:
```html
<p var="myVar"></p>
```
JS:
```javascript
// Create the rendered text
var myVar = "Hello World!";
// Create a var for Display.JS. You don't have to add the $ var, you can change the name.
var $ = new DisplayJS(window);
// Will render the var once
$.var();
```
And this piece of code should give:
>Hello World

So, this was the primary usage of this function, but it also takes arguments.
Here is how the function works:

```javascript
$.var(push) // push if the render interval in milliseconds, but if push = true, the live method is called. ⚠️ We don't recommend using the live method because it's currently unstable
// -> Will render the variables
// -> Will also call the if else rendering method (see on the if...else page)
```
As I said, do not use the live rendering method, because it requires to be in an array, not in the window and also requires to have an object that changes at least every 100ms.
----

### ⚠️ Questions?
Don't hesitate to ask your questions ⁉️ in the issue part 😁 