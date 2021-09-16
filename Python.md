## Table of Contents
* [Journal Entry - First Week](#journal-entry---first-weekseptember-13th-to-september-17th-2021)
* [Referenced Material](#referenced-material)
---

## Journal Entry - First Week<br><br><sup><sup>September 13th to September 17th, 2021</sup></sup>

I've already had a few years of experience with python so most things were easy to get started, but there's always new things to learn and I've learned a couple of new python tools while working on the first assignment, and I will go over them further into this journal entry. 

So far this week I've just about completed the first and second questions, only needing a bit more testing, cleaning up and commenting before they're good to go. I had never used inheritance in python so that was one of the first things I had to do a bit of reading on, but after that I was able to write up the dog and kennel classes without a problem.

Now onto the python tools that I've learned this week:

* First is the [enumerate function](https://docs.python.org/3/library/functions.html#enumerate). It can be used in for loops like this:
  ```python
  for i, value in enumerate(array):
  ```
  And it allows you to keep track of the array index and the value at the index without having to create a variable before the for loop, making the code look cleaner. I used it quite a bit in the second assignment while looping over the dictionary of words.

* Next is the [`del`](https://docs.python.org/3/tutorial/datastructures.html#the-del-statement) keyword. I've heard about it before, but never put it to use before. The `del` keyword is used to delete objects in python and comes in handy when needing to delete an item from a list or dictionary, which was especially useful in the assignment's second question.

* The last tool I learned while working on the assignment was [PyTest](https://docs.pytest.org/en/6.2.x/getting-started.html#create-your-first-test) as I've never used it before. I have plenty of experience doing unit testing, among other types of testing, and I'm very familiar with C#'s [XUnit](https://xunit.net/#documentation) framework, so working learning PyTest was nice as it was fairly similar. One of the things I looked for first was the [setup and teardown functions](https://docs.pytest.org/en/6.2.x/xunit_setup.html) that can be fit to different levels of the test i.e.: Module, Class and Method/Function. It makes writing tests quite a bit easier as the code that needs to repeat for every test can just be written once.

---

## Referenced Material

#### Go [here](https://github.com/CS2613-FA2021/journal-entries-nsevans/wiki/Referenced-Material) for all referenced material.

### Week 1
  * [Enumerate Function](https://docs.python.org/3/library/functions.html#enumerate)
  * [`del` Keyword](https://docs.python.org/3/tutorial/datastructures.html#the-del-statement)
  * [PyTest](https://docs.pytest.org/en/6.2.x/getting-started.html#create-your-first-test)
  * [XUnit](https://xunit.net/#documentation)
  * [PyTest Setup and Teardown Functions](https://docs.pytest.org/en/6.2.x/xunit_setup.html)
