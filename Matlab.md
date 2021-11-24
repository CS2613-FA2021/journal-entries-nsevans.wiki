## Table of Contents
* [Journal Entry - Ninth Week](#journal-entry---ninth-week)
  * [Syntax & Semantics](#syntax--semantics)
  * [Supported Paradigms](#supported-paradigms)
  * [Data Structures & Libraries](#data-structures--libraries)

---

## Journal Entry - Ninth Week
<sup> November 22nd to November 26th </sup>

Given that I managed to finish the Racket assignment a bit early, I was able to start on the Matlab assignment early and had some of last week and this week to work on it. I've never worked with a language like this, so it took some getting used to, in terms of syntax and available methods. The first assignment took me some time, but once I managed to split it into smaller problems it was fairly straight forward.

I began work on the second question of the assignment this week, and again, after I was able to split up the problem, it became much easier. I also needed to boot up the installation program for Matlab, since I didn't have the [curve fitting toolbox](https://www.mathworks.com/help/curvefit/), and install it.

All that's left for the first two questions is to clean up the code and add some comments, then I can tackle the KNN algorithm question.

### Syntax & Semantics

Matlab's environment is essentially a very complex calculator. You can enter in equations in the Matlab command prompt and get answers right away, similar to how Racket had an interactive command prompt.

Matlab has one cool feature that helps with debugging code, or at least displaying the result of a calculation. For example (In the command prompt or in a program): `x = 5 + 5` outputs `x = 10` to the command prompt, where as `x = 5 + 5;` won't output anything.

On top of doing regular calculations using `+ - * /`, Matlab can also apply those operators to a matrix and perform array and matrix multiplication, array and matrix exponentiation, and array division. Given that Matlab is similar to a calculator, it also has keywords like `ans` that will return the most recent answer, `pi` that returns the number π and `Inf` and `NaN` that represent infinity and values that are not a number, respectively.

### Supported Paradigms

Some of the paradigms that Matlab relates to are: functional programming, imperative programming, procedural programming and array programming.

* [Functional Programming](https://en.wikipedia.org/wiki/Functional_programming) is a paradigm where programs are created by creating and applying functions. Instead of updating the state of a running program function definitions in functional programming are like trees of expressions that map values together. Functions are treated like first-class citizens, meaning that they can be passed as arguments, and even returned from other functions.

* [Imperative Programming](https://en.wikipedia.org/wiki/Imperative_programming) is a paradigm in programming, where statements are used to change the state of a program. An imperative program consists of a list of commands for a computer to perform and focuses on describing how a program operates. Imperative programming is essentially the opposite of declarative programming, where the focus is on what the program needs to accomplish without telling the program how it should get to that result.

* [Procedural Programming](https://en.wikipedia.org/wiki/Procedural_programming) is a paradigm that can be derived from the imperative programming paradigm. Procedures contain a series of steps that the program carries out, and the procedure may be called at any given point during the life of the program.

* [Array Programming](https://en.wikipedia.org/wiki/Array_programming) is a paradigm where programs are allowed to operate on an entire set of values at once. Languages that use this paradigm are specially engineered for scientific and engineering settings and are used mainly for matrix, vector and array calculations. The operations that are used on entire arrays are called vectorized operations. Given these operations, it is possible for an array programming language to do something in one line that could take an object-oriented programming language much more to accomplish

### Data Structures & Libraries

Matlab has most of the basic [data types](https://www.mathworks.com/help/matlab/data-types.html), like Numeric Types that represent integers and floating point numbers, Strings and Date and Time values. However, one of the things it doesn't have is a boolean type, instead what is used (which is pretty much the same thing) is 1 for `True` and 0 for `False`.

Matlab also has a fair share of data structures. There are structure arrays that are like an array of classes, and cell arrays and tables that are like arrays and matrices.

* The [structure array](https://www.mathworks.com/help/matlab/ref/struct.html) is a data type that groups data of the same structure together using the structures fields. Accessing the data in the field is done with the dot notation. Creation of the structure is pretty simple: `s = struct('field1','value1','field2','value2');`, every odd parameter is the field name, and every even parameter in the struct is a value, which can be of any type. The above code creates a structure array where each entry in the array must match the struct.

* The [cell array](https://www.mathworks.com/help/matlab/cell-arrays.html) can represent an array or a matrix of data, and not all data needs to be of the same type: `c = {1, 2, {'a', 'b', 4.3}, 'c'}`. Cell arrays can be of any 1 or 2 dimensional size and they are useful for nontabular data that can be accessed by index.

* [Table](https://www.mathworks.com/help/matlab/ref/table.html) arrays are used to store data in a column-oriented fashion, such as data from a spreadsheet and one way to initialize a table is: `t = table(var1, var2, var3)` where each `var` is an array. Each column is it's own variable, and each value in the column can be accessed via the column variable name and an index/row number. Tables are strict in the sense that all values in a column must be of the same data type.

Since Matlab is not an open source programming language and costs quite a bit to use, so it can be hard to find many 3rd party libraries. Thankfully, Matlab comes with its own large list of libraries called [toolboxes](https://www.mathworks.com/help/thingspeak/matlab-toolbox-access.html) that range from graph and plotting tools, to machine learning text analytic and image processing tools, to financial tools.

---

## Referenced Material

#### Go [here](https://github.com/CS2613-FA2021/journal-entries-nsevans/wiki/Referenced-Material) for all referenced material.

### Week 9
  * [Curve Fitting Toolbox](https://www.mathworks.com/help/curvefit/)
  * Programming Paradigms
    * [Functional Programming](https://en.wikipedia.org/wiki/Functional_programming)
    * [Imperative Programming](https://en.wikipedia.org/wiki/Imperative_programming)
    * [Procedural Programming](https://en.wikipedia.org/wiki/Procedural_programming)
    * [Array Programming](https://en.wikipedia.org/wiki/Array_programming)
  * [Data Types](https://www.mathworks.com/help/matlab/data-types.html)
  * Data Structures
    * [Structure Array](https://www.mathworks.com/help/matlab/ref/struct.html)
    * [Cell Array](https://www.mathworks.com/help/matlab/cell-arrays.html)
    * [Table](https://www.mathworks.com/help/matlab/ref/table.html)
  * [Toolboxes](https://www.mathworks.com/help/thingspeak/matlab-toolbox-access.html)