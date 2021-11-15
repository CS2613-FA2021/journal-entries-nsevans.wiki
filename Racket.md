## Table of Contents
* [Journal Entry - Seventh Week](#journal-entry---seventh-week)
  * [Syntax & Semantics](#syntax--semantics)
  * [Supported Paradigms](#supported-paradigms)
  * [Data Structures & Libraries](#data-structures--libraries)
* [Journal Entry - Eight Week](#journal-entry---eight-week)
  * [Under the Hood](#under-the-hood)
  * [What is Racket Good For?](#what-is-racket-good-for)
* [Referenced Material](#referenced-material)
---

## Journal Entry - Seventh Week
<sup> November 1st to November 5th</sup>

I've heard of Racket before, but I can't say I've ever used it before. And after using it this week, I can't say I want to use much more than I already have. 

I managed to finish the first two questions of the assignment after brushing up on recursion and slowly figuring my way around Racket's syntax. I had to do a lot of Googling to learn about some of the different tools of the language, but once I did that I managed to finish the first question quickly. 

The second question was a bit harder, but as I was working on it I learned a lot about prime numbers, and learned that to figure out if a number, x, is a prime you only need to check the numbers lower than the [square root of x](https://stackoverflow.com/questions/5811151/why-do-we-check-up-to-the-square-root-of-a-prime-number-to-determine-if-it-is-pr), which saves a lot on computation time. I also found the procedure [`foldl`](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Fprivate%2Flist..rkt%29._foldl%29%29) which greatly helped when working on the `sieve-with` procedure.

### Syntax & Semantics

Racket is quite different from other languages with it's syntax. In most languages, when storing and computing a math operation (+ - * /) you would do something similar to `x = 1 + 1`, but in racket first you perform the operation like this: `(define x (+ 1 1))`. `define` here is treated like a procedure in Racket where `define` is the procedure name, `x` is the first parameter of the procedure and `(+ 1 1)` is the second parameter. Math operations are treated the same, where `+` is the procedure name and `1` and `1` are the parameters of the procedure.

Racket also has different ways of writing if statements, both with `if` and `cond`. They are almost similar, however one is a bit easier to read and add to compared to the other.

This is what a simple `if` statement looks like:
```Racket
(if (test-expr then-expr else-expr))
```
Adding a second `if` statement to this expression results in:
```Racket
(if (test-expr1 then-expr1
    (if (test-expr2 then-expr2 else-expr2))
```
You can see that the `if` statements are nested, so it would be reasonable to assume the second `if` statement is nested in the first, however in this case it is an `else/if`.

When using `cond`, this becomes a bit easier to read and understand:
```Racket
(cond [test-expr then-expr])
```
To expand on `cond` and add `else/if` and `else` statements, it's as simple as adding another couple of lines, and is easy to read:
```Racket
(cond [test-expr1 then-expr1]
      [test-expr2 then-expr2]
      [else then-expr3])
```

### Supported Paradigms

Racket is a [general-purpose programming language](https://en.wikipedia.org/wiki/Racket_programming_language) that includes: modular, logic, meta and reflective to name a few.

* [**Modular Programming**](https://en.wikipedia.org/wiki/Modular_programming) is the programming paradigm that splits up the functionality of a program into separate modules that can be interchangeable. It is similar to structed and object-oriented programming, which all have the goal of creating large software solutions that are split up into smaller subsections.

* [**Logic Programming**](https://en.wikipedia.org/wiki/Logic_programming) is a programming paradigm that is based largely on formal logic. An important concept of programs written in a logic language is that the programs should be separated into control and logic components.

* [**Meta Programming**](https://en.wikipedia.org/wiki/Metaprogramming) is a programming paradigm where programs in the language have the ability to use other programs as data. Programs in Meta programming languages can be designed to read, generate and modify other programs.

* [**Reflective Programming**](https://en.wikipedia.org/wiki/Reflective_programming) is a programming paradigm that has the ability to read, analyze and modify it's own code structure and logical behaviour, similar to the Meta Programming paradigm.

### Data Structures & Libraries

Racket has a few different [data structures](https://beautifulracket.com/explainer/data-structures.html#structure-types), and the ability to create others. 

Like most languages, Racket has the list structure, which can be declared as `list(1 2 3 4 5)`, or a slightly smaller way with `'(1 2 3 4 5)`. Racket also has built in procedures for structures like lists to easily be able to get the `first` (first element of the list), `rest` (all but first element of the list), and `last` (last element of the list).

There are also ways to create custom structures. With the [`struct` type](https://beautifulracket.com/explainer/data-structures.html#structure-types), structures are created like so:
```Racket
(struct struct-name
    (attrb1 attrb2 attrb3)
(define sn (struct-name 10 "string" '("l", "i", "s", "t")))
```
And these are the ways to get and set the attributes of the `struct`.
```Racket
(struct-name-attrb2 sn) ; Returns attrb2 of sn: "string"
(set-struct-name-attrb1! sn 13) ; Sets attrb1 of sn to 13 
```

A few of the other data structures of racket are:

* Vectors which is an array of values that is optimized to better handle random access. The length of a Vector is set when it is defined and is immutable.

* Hash tables, which are like in other language, where it is a key value pair mapping.

* Association Lists are similar to lists and similar to hash tables, where each element in the association list is a key value pair and each list procedure can be used with association lists.

---

## Journal Entry - Eight Week
<sup> November 15th to November 19th</sup>

Over the reading week and this week I've worked on and finished up the last question of the Racket Assignment. I struggled initially with understanding how the [`X-expression`](https://docs.racket-lang.org/xml/index.html#%28tech._x._expression%29) structure type worked, but after some fiddling and playing around with the code I began to understand how structures in Racket worked. After that it was just a matter of properly parsing the xml files and doing the proper calculations.

## Under the Hood

Racket is a scripting language, descended from [Lisp](https://en.wikipedia.org/wiki/Lisp_programming_language). 

Racket is [compiled](https://docs.racket-lang.org/guide/performance.html) into bytecode, although when run interactively, it's compiled automatically and on the fly. To compile racket, use [`raco`](https://docs.racket-lang.org/raco/) with the [`make`](https://docs.racket-lang.org/guide/cmdline-tools.html#%28part._compile%29) command, which compiles the bytecode into a file into a file with a .zo extension. When dealing with larger programs, compilation done before hand can greatly increase performance.

Racket uses a [garbage collector](https://docs.racket-lang.org/guide/performance.html#%28part._gc-perf%29) for it's memory allocation and deallocation, which it does very quickly. Racket gives some control to the user for memory management, however must is done behind the scenes. Racket has two procedures called `make-weak-box`, and `weak-box-value`, which are the creator and accessor for a structure that is treated to differently by the garbage collector. The [`weak-box`](https://docs.racket-lang.org/reference/weakbox.html#%28def._%28%28quote._~23~25kernel%29._make-weak-box%29%29) struct is special to the garbage collector, since, if the garbage collector deems that the contents of the `weak-box` is only accessible via weak references, the `weak-box` is replaced with `#f`
Example taken from [here](https://docs.racket-lang.org/guide/performance.html#%28part._.Reachability._and._.Garbage._.Collection%29):

```Racket
#lang racket
(struct fish (weight color) #:transparent)
(define f (fish 7 'blue))
(define b (make-weak-box f))
(printf "b has ~s\n" (weak-box-value b))
(collect-garbage)
(printf "b has ~s\n" (weak-box-value b))
```
The above code would print out:
```Console
b has #(struct:fish 7 blue)
b has #(struct:fish 7 blue)
```
But, if we add `(set! f #f)`, before the `(collect-garbage) call, the above code would instead print out:
```Console
b has #(struct:fish 7 blue)
b has #f
```
The second line is `b has #f` because the reference to the `f` variable no longer exists.

## What is Racket Good For?

In practical projects, Racket is probably not used very often. After having spent a few weeks writing in the language, I can see the allure of it, and it has it's uses as well. Since Racket was designed as a general-purpose programming language, it comes with many libraries for networking, web development, GUIs, logic programming and more, so it can be used just about any wear, the only problem with that though, is that it's not a very popular language with programmers or employers.

---

## Referenced Material

#### Go [here](https://github.com/CS2613-FA2021/journal-entries-nsevans/wiki/Referenced-Material) for all referenced material.

### Week 7
  * [Primes and Squares](https://stackoverflow.com/questions/5811151/why-do-we-check-up-to-the-square-root-of-a-prime-number-to-determine-if-it-is-pr)
  * [`foldl`](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Fprivate%2Flist..rkt%29._foldl%29%29)
  * [Racket](https://en.wikipedia.org/wiki/Racket_programming_language)
  * [Modular Programming](https://en.wikipedia.org/wiki/Modular_programming)
  * [Logic Programming](https://en.wikipedia.org/wiki/Logic_programming)
  * [Meta Programming](https://en.wikipedia.org/wiki/Metaprogramming)
  * [Reflective Programming](https://en.wikipedia.org/wiki/Reflective_programming)
  * [Data Structures](https://beautifulracket.com/explainer/data-structures.html#structure-types)
  * [`struct` Type](https://beautifulracket.com/explainer/data-structures.html#structure-types)
### Week 8
  * [`X-expression`](https://docs.racket-lang.org/xml/index.html#%28tech._x._expression%29)
  * [Lisp](https://en.wikipedia.org/wiki/Lisp_programming_language)
  * [Compiled](https://docs.racket-lang.org/guide/performance.html)
  * [`raco`](https://docs.racket-lang.org/raco/)
  * [`raco make`](https://docs.racket-lang.org/guide/cmdline-tools.html#%28part._compile%29)
  * [Garbage Collector](https://docs.racket-lang.org/guide/performance.html#%28part._gc-perf%29)
  * [`weak-box`](https://docs.racket-lang.org/reference/weakbox.html#%28def._%28%28quote._~23~25kernel%29._make-weak-box%29%29)
  * [`weak-box` example](https://docs.racket-lang.org/guide/performance.html#%28part._.Reachability._and._.Garbage._.Collection%29)