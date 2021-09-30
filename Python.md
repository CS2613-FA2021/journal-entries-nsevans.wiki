## Table of Contents
* [Journal Entry - First Week](#journal-entry---first-week)
* [Journal Entry - Second Week](#journal-entry---second-week)
  * [Syntax & Semantics](#syntax--semantics)
  * [Data Structures & Libraries](#data-structures--libraries)
* [Journal Entry - Third Week](#journal-entry---third-week)
  * [Supported Paradigms](#supported-paradigms)
  * [Under The Hood](#under-the-hood)
  * [What is Python Good for?](#what-is-python-good-for)
* [Referenced Material](#referenced-material)
---

## Journal Entry - First Week<sup><sup>
<sup>September 13th to September 17th, 2021</sup>

I've already had a few years of experience with python so most things were easy to get started, but there's always new things to learn when it comes to programming and I've learned a couple of new python tools while working on this first assignment. I'll go over what new tools I've learned further down into this week's journal entry. 

So far this week I've just about completed the first and second questions, only needing to do a bit more testing, cleaning up, and commenting before they're both finished. I had never used [inheritance](https://docs.python.org/3/tutorial/classes.html#inheritance) in python so, when I started the first question, inheritance was the first thing I had to do a bit of reading up on. After that though, I was able to write up the dog and kennel classes without a problem. 

The second question took a bit more work to get finished: I had to refresh on [regular expressions](https://docs.python.org/3/library/re.html) to properly split up the paragraph, then it was just a matter of incrementally implementing the different functions, making sure they worked properly as I progressed.

Now onto the python tools that I've learned this week:

* The first little tool is the [enumerate function](https://docs.python.org/3/library/functions.html#enumerate). It can be used in for loops like this:
  ```python
  for i, value in enumerate(array):
      ...
  ```
  And it allows you to keep track of the array index and the value at said index without having to create a variable before the for loop, making the code look cleaner. I used it quite a bit in the second assignment while looping over the dictionary of words.

* The next tool is a keyword called [`del`](https://docs.python.org/3/tutorial/datastructures.html#the-del-statement). I've heard about this keyword before, but I've never put it to use before. The `del` keyword is used to delete objects in python and comes in handy when needing to delete an item from a list or dictionary, which was especially useful in the assignment's second question.

* The last tool I learned this week while working on the assignment is [PyTest](https://docs.pytest.org/en/6.2.x/getting-started.html#create-your-first-test) as I've never used it before. I have plenty of experience doing unit testing, among other types of testing, and I'm very familiar with C#'s [XUnit](https://xunit.net/#documentation) framework, so PyTest was quick to understand as it was fairly similar. One of the first things I looked for was the [setup and teardown functions](https://docs.pytest.org/en/6.2.x/xunit_setup.html) that can be used on different levels of the test i.e.: Module, Class and Method/Function tests. It makes writing tests quite a bit easier as the code that needs to repeat for every test can just be written once.

---

## Journal Entry - Second Week
<sup>September 20th to September 24th, 2021</sup>

This week I focused on finishing up the first two questions on the assignment and starting the third question. I had to brush up on my [lambda functions](https://www.w3schools.com/python/python_lambda.asp) and [list comprehension](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions) which made working on the data a lot easier. I also created a Garden class to handle all the data of a single garden which made calculations and writing to files a bit easier. 

### Syntax & Semantics
Python is designed to be a very readable language. One of the key ways python does this is using [keywords](https://www.w3schools.com/python/python_ref_keywords.asp) instead of punctuation, for example:

| Punctuation (C#) 			| Keywords (Python)		|
|---	        			|---	        		|
| `!list.Contains(value)`  		| `value not in list`  		|
| `bool1 && !bool2`  	        	| `bool1 and not bool2`  	|
| `number.GetType() == Integer`  	| `type(number) is Integer`	|
| `obj1 == obj2`			| `obj1 is obj2`		|

These keywords make the language easier to understand with fewer comments, as well as friendlier to anyone just learning the language. In the [Zen of Python](https://en.wikipedia.org/wiki/Zen_of_Python) there are 19 principles for writing Python programs which has probably been a large influence on how Python has continued to be developed as a highly readable language.

One of Python's best semantic features, in my opinion, is its list comprehension. With list comprehension you can do, for example, an entire for loop and create an array in a single line. Assume you have a list of integers `numList = [1,2,3,4,5,6,7,8]` and want to get a list of all even numbers in said list, it's as easy as: `evenNumbers = [n for n in numList if n % 2 == 0]`. And you can expand this further using Python's higher order functions list like: `map`, `filter` and `reduce`. Instead of the above list comprehension, you can use `map` to do the same thing: `evenNumbers = list(map(lambda n: n%2==0, numList))`. However, as useful as these features are to use and as fun as they are to build with, they can also be very heavily abused and can lead to completely unreadable and unmaintainable code, for example this one liner:
```python
q = lambda l: q([x for x in l[1:] if x <= l[0]]) + [l[0]] + q([x for x in l if x > l[0]]) if l else []
```
This lambda function was found [here](https://blog.finxter.com/python-one-liners/#Python_One_Line_Quicksort), and without knowing before hand, you'd never be able to guess that it was a quicksort method without sitting down and really look it over.


### Data Structures & Libraries
Python has built-in basic data structures such as lists, dictionaries, tuples, sets, etc. Most data structure in python are heterogeneous, where they do not need to all be of the same type.

* *Lists* in Python are like any other language. It's a comma delimited collection of elements and surrounded by `[ ]`: `[1, 4.5, True, "string"]`.
* *Dictionaries* in Python are collections of elements with key value pairs. It's a comma delimited collection of elements with each entry having a unique key and a value surrounded by `{ }`: `{"key1":"value", "key2":"value"}`.
* *Tuples* in Python are pretty similar to lists, except that tuples are immutable, meaning the values in the tuple cannot be changed. Tuples are comma delimited and surrounded by `( )`: `(1, 2.3, True, "string")`.
* *Sets* in Python are similar to lists, except that, being a set, they cannot have duplicates. Sets are comma delimited and surrounded by `{ }`: `{1, 2, 3, 4, False, "string"}`.

There are many more built-in data structures in Python (such as stacks, queues, linked lists, and hash maps), but these are the most commonly used.

For libraries, Python is a wonderful language in the sense that you can `import` just about anything:

![XKCD 353 - Python](https://imgs.xkcd.com/comics/python.png)

Using Python package installers like [pip](https://www.w3schools.com/python/python_pip.asp), you can install packages from the Python Package Installer ([PyPi](https://pypi.org/)).

---

## Journal Entry - Third Week
<sup>September 27th to October 1st, 2021</sup>

This week I finished up the final part of the assignment, only running into a few issues along the way. Since Python is an Object Oriented Programming based language, I decided to take an OOP approach and create a Garden class to store all the information about a single garden. This made it easier in the future to access specific garden traits, rather than memorizing indexes of an array. 

The only problem I had in this regard was trying to use the [`map` function](https://www.w3schools.com/python/ref_func_map.asp) to easily turn the array of garden data into a Garden, it wasn't a must, but if I could have gotten it to work properly it would have made the code look much neater. All I would have had to do to add add a new Garden to the list of gardens was:
```python
for(r in reader):
    gardenData.append(map(Garden, r))
```
I couldn't get the data in `r` to map to the Garden object, so I went instead with:
```python
for(r in reader):
    newGarden = Garden(r[0], r[1], r[2], r[3], r[4], r[5], r[6], r[7], r[8], r[9])
    gardenData.append(newGarden)
```
which, as you can see, doesn't look nearly as good.

I also ran into a problem with incrementing a variable inside of a for loop that is used in a for loop. I was trying to figure out a good way of reading in a acting on the input data and I originally had a for loop, looping through the data and every time I needed the next line while inside of the for loop I would increment `i` by 1.
With this code:
```python
for i in range(1,6):
    print(i)
    i += 1
```
| What I expected to happen  	| What actually happened  	|
|---				|---				|
| > 1 <br> > 3 <br> > 5  	| > 1 <br> > 2 <br> > 3 <br> > 4 <br> > 5
---
I learned that for loops iterate over [iterables](https://www.pythonlikeyoumeanit.com/Module2_EssentialsOfPython/Iterables.html), instead of incrementing a counter, so increasing modifying `i' would have no affect.

### Supported Paradigms
Python is a very versatile language in the sense that it can be used for just about anything. Python tries to make [four different paradigms](https://opensource.com/article/19/10/python-programming-paradigms) available: object-oriented, imperative, functional, and procedural. 

Python supports passing by value and passing by reference. For example if it is an integer or string it will be passed by value, where as a passing a mutable object would be to pass by reference.

### Under The Hood
In Python code is compiled into bytecode, like Java, where it is then executed via a VM instead of the CPU. However you never need to actually compile the code yourself, since Python compiles the files as they're needed. For this reason, Python is often referred to as an interpreted language, where as Java, a language that gets manually compiled and then run, is considered a compiled language, even though both compile to bytecode and are run through a VM. So Python is, in a sense, a [compiled and interpreted language](https://nedbatchelder.com/blog/201803/is_python_interpreted_or_compiled_yes.html).

In Python, [memory is managed](https://docs.python.org/3/c-api/memory.html) in a private heap, which contains all of Python's objects and data structures, and it's all maintained by the Python memory manager. Python is created with C, so it has all of C's functions, at least behind the scenes.

### What is Python Good for?
To sum it up: Python is a general-purpose programming language, meaning it can be used for just about anything, from training a Machine Learning Model, to Web Development, to Data Analysis, plus it is a very easy programming language to begin with, given its keywords and attempt at being as readable as possible. Another reason why Python is such a great all around language is that it has a large community supporting it with an even larger amount of open source libraries and frameworks which makes application development of any kind, easier. Python is a tool that is simple enough for beginners to grasp and write their first bit of code, but also strong enough that it can be used to train Machine Learning Models and create advanced backends for websites.

---

## Referenced Material

#### Go [here](https://github.com/CS2613-FA2021/journal-entries-nsevans/wiki/Referenced-Material) for all referenced material.

### Week 1
  * [Inheritance](https://docs.python.org/3/tutorial/classes.html#inheritance)
  * [Regular Expressions](https://docs.python.org/3/library/re.html)
  * [Enumerate Function](https://docs.python.org/3/library/functions.html#enumerate)
  * [`del` Keyword](https://docs.python.org/3/tutorial/datastructures.html#the-del-statement)
  * [PyTest](https://docs.pytest.org/en/6.2.x/getting-started.html#create-your-first-test)
  * [XUnit](https://xunit.net/#documentation)
  * [PyTest Setup and Teardown Functions](https://docs.pytest.org/en/6.2.x/xunit_setup.html)

### Week 2
  * [Lambda Functions](https://www.w3schools.com/python/python_lambda.asp)
  * [List Comprehension](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions)
  * [Keywords](https://www.w3schools.com/python/python_ref_keywords.asp)
  * [One Liner Quick Sort](https://blog.finxter.com/python-one-liners/#Python_One_Line_Quicksort)
  * [XKCD Python Import](https://imgs.xkcd.com/comics/python.png)
  * [pip](https://www.w3schools.com/python/python_pip.asp)
  * [PyPi](https://pypi.org/)

### Week 3
  * [`map` Function](https://www.w3schools.com/python/ref_func_map.asp)
  * [Iterables](https://www.pythonlikeyoumeanit.com/Module2_EssentialsOfPython/Iterables.html)
  * [Python's Four Paradigms](https://opensource.com/article/19/10/python-programming-paradigms)
  * [Compiled and Interpreted Language](https://nedbatchelder.com/blog/201803/is_python_interpreted_or_compiled_yes.html)
  * [Memory Management](https://docs.python.org/3/c-api/memory.html)