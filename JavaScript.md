## Table of Contents
* [Journal Entry - Fourth Week](#journal-entry---fourth-week)
  * [Syntax & Semantics](#syntax--semantics)
* [Journal Entry - Fifth Week](#journal-entry---fifth-week)
  * [Supported Paradigms](#supported-paradigms)
* [Journal Entry - Sixth Week](#journal-entry---sixth-week)
  * [Data Structures & Libraries](#data-structures--libraries)
  * [Under the Hood](#under-the-hood)
  * [What is JavaScript Good for?](#what-is-javascript-good-for)
* [Referenced Material](#referenced-material)
---

## Journal Entry - Fourth Week
<sup>October 4th to October 8th, 2021</sup>

This week I started it off slowly and only did the first question. Since it was the exact same as the first question of the python block, it was fairly straight forward when converting it to python, apart from the differences in syntax. The only things I had to look up were javascript [template strings](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) and how to [import and export](https://www.sitepoint.com/understanding-module-exports-exports-node-js/) classes from other files.

### Syntax & Semantics
One of JavaScripts more interesting syntaxes is that it allows semicolons, but it doesn't require them. The Automatic Semicolon Insertion ([ASI](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#automatic_semicolon_insertion)) dictates that some JavaScript statements must be terminated with semicolons and are automatically affected by the system. Some of those statements include:
  * `let`, `const`, and `var`
  * `import` and `export`
  * `continue`, `break`, `throw`, and `return`

One of JavaScripts interesting semantics is it's use of [`const`, `let`, and `var`](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/) when creating a new variable. 

With `const`, it is pretty straight forward: the value is a constant and can't be changed, similar to `final` in java. 

`let` and `var` are a bit more similar. For the most part when using either one, you won't notice a difference and might assume they're interchangeable, but there are actually some important differences, and the most important difference is the scope. Variables created with the `var` keyword are scoped to the function it is declared in (aka function scope),  while variables declared with the `let` keyword are scoped to the enclosing `{ }` block that it is in (aka block scope).

```javascript

function test()
{
  if(true)
  {
    var varVariable = "var";
    let letVariable = "let";
    console.log(varVariable);
    console.log(letVariable);
  }
  console.log(varVariable);
  console.log(letVariable);
}
test();
```

The above code will output:

```console
var
let
var
ReferenceError: letVariable is not defined
    ...
```

Another one of JavaScripts semantics that I personally like and use whenever I can is the [conditional/ternary operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator). It's a quick way of writing an `if` statement (as long as it's not an overly complicated `if` statement) best used to return or store a result. 

For example code like this:

```javascript
function isEven(num)
{
  if(num % 2 == 0)
    return true;
  else
    return false;
}
```

can be turned into this:

```javascript
function isEven(num)
{
  return (num % 2 == 0)? true : false;
}
```

The syntax of the ternary operator is: `(condition)? expressionIfTrue : expressionIfFalse;`. But this should only be used when dealing with less complicated and non-nested `if` statements as ternary operators can get very messy very quickly.

---

## Journal Entry - Fifth Week
<sup>October 11th to October 15th, 2021</sup>

This week I worked on and finished the matrix calculator. It was pretty straight forward, but I did run into some issues when it came to timing both the [synchronous and asynchronous](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Introducing) functions. 

Since addition is a very simple and quick operation for computers, timing synchronous and asynchronous calls didn't give much of a difference if any between the two functions, especially when the array size was so small. So, I created a function to generate a 2D array, given a row and column size, with random values allowing for even larger matrices to show off the difference in speed between the two functions. But even that wasn't enough, since, again, addition is a very quick operation.

I tried a few other techniques for fun to see if I could speed up the methods. I tried to use the array method `reduce` to speed up the addition of a row of the matrix:
```JavaScript
array.reduce((a,b) => a + b);    vs       for(let i=0; i<array.length; i++)
                                            variable += array[i];
```
In theory this should have sped up the calculation, but addition is a quick operation so the `for` loop was much quicker.

The next trick I tried was using the array method `map` to create a list of promises, one for each row of the matrix:
```JavaScript
array = array2D.map(async (value) => return method(value));   vs    for(let i=0; i<array2D.length; i++)
                                                                        array[i] = method(array2D[i]);
```
This again, wasn't always quicker, but it's good to have this method in my back pocket for future use.

The last trick I wanted to try was using different types of `for` loops. JavaScript has three different [types of `for` loops](https://medium.com/swlh/javascripts-for-vs-for-in-vs-for-of-in-depth-a589feb88bdd):

* `for`

    This is the most known for loop with this format: `for([startingExpression]; [endingCondition]; [incrementingExpression])` where the `[startingExpression]` is used to access indexes in the array.

* `for/in`

    This `for` loop is used to enumerate through enumerable objects with this format `for([variable] in [object]). An example of this is Arrays, who's indexes can be enumerated, and Strings, who's characters can be enumerated.

* `for/of`

    This `for` loop is a new feature introduced in ES6 with this format: `for([variable] of [object])`. `for/of` loops iterate over iterable objects like Arrays and Strings, similar to `for/in` loops. One of it's cooler uses is [iterating over the parameters passed into a function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of#iterating_over_the_arguments_object):
    ```JavaScript
    (function() {
        for(const arg in arguments) {
            console.log(arg);
        }
    })('a', 'b', 'c');
    ```

When comparing the `for` and `for/in` loops, `for/in` loops seemed to have a slight increase in speed in this scenario, but nothing concrete that would speed up the synchronous or asynchronous function noticeably.

### Supported Paradigms
Just like almost any language, JavaScript supports multiple different paradigms, a couple of the more unique [paradigms it supports](https://ageek.dev/js-paradigms#javascript-supports-functional-programming) are:

* **Prototype-Based Programming**

    Prototype-Based programming is similar to Object-Oriented programming. It's emphasis leans more towards data, code reusability, and abstraction than it does on procedure. In Prototype-Based programming, objects aren't explicitly defined, but instead they are created by adding methods and parameters/properties to instances of other classes, since classes are mutable. Every prototype object in JavaScript has a prototype of it's own, so on and so forth, until an object has a `null` prototype.

* **Event-Driven Programming**

    Event-Driven programming is a paradigm which is controlled and determined by events like mouse clicks, timers, sensors, etc. This paradigm is mostly used within browsers as JavaScript is the main programming language used for the front end of websites. JavaScript uses [event handlers](https://developer.mozilla.org/en-US/docs/Web/Events/Event_handlers) to listen for events and perform actins based on those events.

JavaScript also supports other paradigms like Functional programming and Object-Oriented programming.

---

## Journal Entry - Sixth Week
<sup>October 18th to October 22nd, 2021</sup>

This week I worked on and completed the final question of the assignment. I struggled at first while getting familiar with the XMLHTTPRequest, but once I was able to understand how it works, and create a function to handle all API calls, it was much easier. I didn't struggle with much else, and I was able to complete the final assignment fairly quickly, with some minor bug squashing along the way.

### Data Structures & Libraries

#### Data Structures

JavaScript has built in data structures such it's [Primitive types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#primitive_values): 
* Boolean: True or False
* Null: The absence of any object value
* Undefined: A variable with no assigned value
* Number: Numbers between -(2^53-1) and 2^53-1
* BigInt: Similar to the `long` data type, can have numbers larger than Number
* String: Textual data encompassed in ""
* Symbol: Unique primitive that can be used as the key of an Object

Like many languages, JavaScript also has [objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#objects). In JavaScript, objects are like a collection of properties. Objects can be initialized with any number of properties, and new properties can be added later, and old ones can be removed. Object properties have two different types: data properties and accessor properties:
* Data properties associate a key with a value.
* Accessor properties associate keys with the `get` and `set` functions.

Every JavaScript object is a mapping between these keys and values and data and accessor properties.

#### Libraries

JavaScript has been around for a while, and thus, it has a long list of libraries. Some of the most used libraries are for front-end web development and a couple that I've used in the past for that are:
* [jQuery](https://jquery.com/)
* [React](https://reactjs.org/)
* [Vue.js](https://vuejs.org/)
* [AngularJS](https://angularjs.org/)

### Under the Hood](#under-the-hood)

JavaScript is a scripting language, as it says in the name. JavaScript used to be something that could only be executed on a website in a browser until tools like [node.js](https://nodejs.org/en/) came along, which made JavaScript more versatile and gave it the ability to be used as an environment for server-side and network applications.

JavaScript takes a hands off approach when it comes to allowing users to [manage memory](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management). It is done all automatically when objects are created and when they aren't needed anymore, similar to Java's garbage collection. Node.js also has extra options and flags, compared to JavaScript executed in a browser, for configuring and debugging problems with memory.

Since JavaScript is a crucial part of web development, it fits together very nicely with HTML and CSS. JavaScript has it's document object that can access the DOM elements of an HTML file and manipulate them with ease.

### What is JavaScript Good for?

JavaScript is good for a lot of different applications, but it is mainly built for web applications, and it does that very well. With platforms like node.js, it gives JavaScript the ability to be used as server-side applications as well. It also has an extensive list of libraries that extend it's uses even further.

---

## Referenced Material

#### Go [here](https://github.com/CS2613-FA2021/journal-entries-nsevans/wiki/Referenced-Material) for all referenced material.

### Week 4
  * [Template Strings](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
  * [Import and Export](https://www.sitepoint.com/understanding-module-exports-exports-node-js/)
  * [ASI](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#automatic_semicolon_insertion)
  * [`const`, `let`, and `var`](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/)
  * [Conditional/Ternary Operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator)

### Week 5
  * [Synchronous and Asynchronous](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Introducing)
  * [Types of `for` Loops](https://medium.com/swlh/javascripts-for-vs-for-in-vs-for-of-in-depth-a589feb88bdd)
  * [`for/of` Loops](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of#iterating_over_the_arguments_object)
  * [JavaScript's Supported Paradigms](https://ageek.dev/js-paradigms#javascript-supports-functional-programming)
  * [Event Handlers](https://developer.mozilla.org/en-US/docs/Web/Events/Event_handlers)

### Week 6
  * [Primitive Types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#primitive_values)
  * [Objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#objects)
  * Libraries: [jQuery](https://jquery.com/), [React](https://reactjs.org/), [Vue.js](https://vuejs.org/), [AngularJS](https://angularjs.org/)
  * [Node.js](https://nodejs.org/en/)
  * [Manage Memory](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management)