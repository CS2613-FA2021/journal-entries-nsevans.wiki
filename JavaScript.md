## Table of Contents
* [Journal Entry - Fourth Week](#journal-entry---fourth-week)
  * [Syntax & Semantics](#syntax--semantics)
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

## Referenced Material

#### Go [here](https://github.com/CS2613-FA2021/journal-entries-nsevans/wiki/Referenced-Material) for all referenced material.

### Week 1
  * [Template Strings](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
  * [Import and Export](https://www.sitepoint.com/understanding-module-exports-exports-node-js/)
  * [ASI](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#automatic_semicolon_insertion)
  * [`const`, `let`, and `var`](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/)
  * [Conditional/Ternary Operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator)
