# Information for contributors <a name="ifc"/>

Contribute a subpackage (hereafter 'tree') 

- [[forest naming conventions | Forest Naming Conventions]]
- [[try / except catches: best practices | Try Except Catches]]
- [[the logging module|Logging Guidelines]] 

## Meta
* Delete unnecessary code (don't just comment it out)
* [Write short functions that do one thing only](https://github.com/amontalenti/elements-of-python-style#if-the-implementation-is-hard-to-explain-its-a-bad-idea)
* Specify exact version numbers for dependencies (pin your requirements)
* Refactor the code and avoid copy-paste programming ([Don't Repeat Yourself](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself))
* Write tests for all new code

## Python
* Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/), [The Zen of Python](https://www.python.org/dev/peps/pep-0020/) and [The Elements of Python Style](https://github.com/amontalenti/elements-of-python-style) guidelines
* Avoid one character names (except with `lambda`, generator expressions, and with unpacking when using `_` as a throwaway character)
* Use double quotes for strings and use single quotes only to avoid backslashes in the string
* Alphabetize imports
* Use parens (...) for [continuations](https://github.com/amontalenti/elements-of-python-style#use-parens--for-continuations) and [chaining methods](https://github.com/amontalenti/elements-of-python-style#use-parens--for-fluent-apis)
* Put a line break before a binary operator
* Use the [logging module](https://docs.python.org/3/library/logging.html) instead of `print()`
* [Formatting log messages](http://reinout.vanrees.org/weblog/2015/06/05/logging-formatting.html): `logger.info("%s went %s wrong", 42, 'very')`
* Continue writing code and comments all the way until the end of the line then indent appropriately

## Github <a name="git"/>

First, create a feature branch for your work:
*instructions here*
Push to develop
*instructions here*
Push to master
*instructions here*

## When working on your tree <a name="wwo"/>

For maximum happiness of the end users, we would like to point you to [[forest naming conventions | Forest Naming Conventions]]. When analyzing digital phenotyping data, we recommend you to use the [[the logging module|Logging Guidelines]] to record what happens (...and what fails...) during analyses. No worries, we have prepared some code snippets for you to use.

## Code review <a name="rev"/>


## Tree name <a name="trn"/>

When you've finalized your contribution (hereafter 'tree'), you can decide on a name for your tree. Please keep our [[tree naming conventions and reserved trees|Tree Naming conventions]] in mind.
