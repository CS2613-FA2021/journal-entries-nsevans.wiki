## Table of Contents
* [Journal Entry - First Week](#journal-entry---first-weekseptember-13th-to-september-17th-2021)
* [Referenced Material](#referenced-material)
---

## Journal Entry - First Week<br><br><sup><sup>September 13th to September 17th, 2021</sup></sup>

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
