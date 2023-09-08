# UGM: Use generators more

Using generators instead of making and returning a iterable object (list/tuple/set/dict...) tends to be:
* More versatile (you can use it as a iterator, or choose the iterable type you want to stick it in)
* Better for RAM and computation (in most cases)
* Makes for cleaner, shorter, more to the point code

It's probably why python 3 converted many builtins (`map`, `filter`, etc.) to generators.

(Though note that it's not always the best choice -- but is quite often.)

Consider this typical code pattern:

```python
def get_an_iterable(n=10):
    cumul = list()
    for i in range(n):
        cumul.append(i * 2)
    return cumul
```

Versus:

```
def the_generator_way(n=10):
    for i in range(n):
        yield i * 2
```

which can than be used as `list(the_generator_way(n=10))` or `set(the_generator_way(n=10))`, etc.

You can also pipe the generator into your iterable factory of choice, to get a ready to use function:

```python
from i2 import Pipe

f = Pipe(the_generator_way, list)
f(5)
# [0, 2, 4, 6, 8]
```

Or, if you don't care about reusing the underlying generator (but still care about clean code), you can do something like this:

```python
from i2 import postprocess

@postprocess(list)
def a_generator_inside(n=10):
    for i in range(n):
        yield i * 2
        
a_generator_inside(5)
# [0, 2, 4, 6, 8]
```


# CCM: Conventional Commit Messages

You'll find [here](https://www.conventionalcommits.org/en/v1.0.0/#summary) 
an effort (beyond python) to introduce more consistency in commit messages. 
I don't abide to the convention strictly, but do inspire myself from it (and revisit the specification from time to time) to gravitate towards more structured comments. 

If there's one thing to get from the specification, it's the inclusion of "commit types", which you include as the first word of your commit message, followed by a semi-colon. Here are the standard ones.

* **feat**: A new feature or functionality has been added to the codebase.
* **fix**: A bug or issue has been fixed in the codebase.
* **docs**: Documentation has been updated, such as README or API documentation.
* **style**: Changes have been made to the codebase's formatting, style, or whitespace, but not affecting the code's meaning or behavior.
* **refactor**: Changes have been made to the codebase that neither fixes a bug nor adds a feature, such as restructuring or renaming a function.
* **test**: Changes have been made to the codebase's test suite, such as adding or updating unit or integration tests.
* **chore**: Changes to the codebase that are related to maintenance or housekeeping tasks, such as updating dependencies, adding TODOs or comments, or refactoring code for improved maintainability.
* **perf**: Changes to the codebase that improves performance or optimizes the codebase.
build: Changes to the codebase's build system, such as updating dependencies, adding new build tasks or scripts, or updating configuration files.
* **ci**: Changes to the codebase's continuous integration or deployment system, such as updating build or deployment pipelines or configuration files.


# NLFR: No Local Files References

Don't reference local files directly, or even relatively through a path like `./filename.ext` (which won't always work in packages).

There are other ways to do things. 

For accessing files that are included in a package, you can use [importlib.resources](https://docs.python.org/3/library/importlib.html#module-importlib.resources) (since 3.9, but there is the [importlib_resources](https://importlib-resources.readthedocs.io/en/latest/) backport if not). See more on this in [this discussion](https://github.com/thorwhalen/umpyre/blob/master/pybits/From%20a%20module%2C%20access%20data%20whose%20location%20is%20relative%20to%20that%20module%E2%80%99s%20location.md).

If, on the other hand, you need to pull data from resources external to the package, using URLs, you should check out [graze](https://pypi.org/project/graze/).

If you're in a notebook, using a file, but you think you **ever** might be sharing it, and the two solutions above are not appropriate, you might consider just doing this:

```python
if __import__('platform').node() == 'YOUR_COMPUTER_ID':  # which you get by doing `__import__('platform').node()`
    filepath = 'YOUR_LOCAL_FILE'
else:
    raise ValueError('You need to specify your own local filepath!')

```

Whoever gets this notebook or code sees the error, and then adapts by adding there own:

```python
elif __import__('platform').node() == 'SOMEONE_ELSES_COMPUTER_ID':
    filepath = 'PUT_YOUR_OWN_FILEPATH_HERE'
```

Note: `platform` is a builtin.

# SE: Specify exceptions

So not:


```
try:
    ...
except:
    ...
```

But rather:

```
try:
    ...
except SpecificException:  # or SpecificException as err
    ...
```

or 

```
try:
    ...
except SpecificException as err
    # to be able to use the runtime exception instance for targeted handling, or debugging!
    ...
```

Further, whenever possible, avoid specifying the too-broad `Exception` (which specifying nothing will actually default to), or even worse; `BaseException`, which is even broader.
Specifying a (as narrow as possible) exception class when doing a try-except block is important for several reasons:

- **Targeted handling of exceptions**: By specifying a particular exception class in a try-except block, you can target specific types of exceptions and handle them accordingly. This can help you write more robust and reliable code that handles different error scenarios more effectively.
- **Improved debugging**: Specifying an exception class in a try-except block can make it easier to identify the cause of an error when it occurs. By providing a more specific exception class, you can get more detailed error messages that can help you pinpoint the root cause of the problem.
- **Prevent unintended error handling**: If you don't specify an exception class in a try-except block, you risk catching unintended exceptions. This can result in unexpected behavior in your code and make it harder to identify and fix issues.
- **Better code readability**: By specifying an exception class in a try-except block, you make your code more readable and understandable. Other developers who read your code will have a better understanding of what type of exceptions you are expecting and how you plan to handle them.

In summary, specifying an exception class when doing a try-except block is important for targeted handling of exceptions, improved debugging, preventing unintended error handling, and better code readability. It's good practice to always specify the specific exception classes that you expect to be raised in your code.

Further, one should avoid using `BaseException` or `Exception` when a higher level exception fits the bill. 


See 
[Official python tutorial on errors](https://docs.python.org/3/tutorial/errors.html)
and
[List and description of builtin exception classes](https://docs.python.org/3/library/exceptions.html). 


## CEC: What are the pros and cons of using custom exception classes?

Using custom exception classes in Python has several pros and cons.

Pros:
- **Better readability and maintainability**: By defining custom exception classes, you can make your code more readable and maintainable by providing more descriptive and specific error messages. This makes it easier for other developers to understand what went wrong when an error occurs.
- **Improved error handling**: Custom exception classes allow you to handle errors in a more granular way. This means that you can provide specific actions to be taken based on the type of error that occurred, making it easier to diagnose and fix problems.
- **Easier debugging**: Custom exception classes can make debugging easier because they provide more information about the cause of an error. By using custom exception classes, you can provide more detailed error messages that include information about the context in which the error occurred.
- **More precise control over exceptions**: With custom exception classes, you can define exactly what kind of exceptions your code can raise, providing more precise control over the exceptions that can be handled by your code.

Cons:
- **Increased complexity**: Defining custom exception classes can add complexity to your code, particularly if you need to define multiple custom exceptions. This can make your code harder to understand and maintain.
- **Overuse can lead to unnecessary abstraction**: If you define too many custom exception classes, it can lead to unnecessary abstraction, making your code harder to understand and modify.
- **Additional development time**: Creating custom exception classes takes additional time and effort, particularly if you need to define multiple custom exceptions. This can slow down your development process and increase your development costs.
- **Possible duplication of built-in exception classes**: In some cases, you may define custom exception classes that duplicate built-in exception classes, which can lead to confusion and unnecessary complexity.

In summary, custom exception classes can provide significant benefits, such as improved error handling and more precise control over exceptions, but they can also add complexity to your code and increase development time. It's important to weigh the pros and cons of using custom exception classes in each specific case to determine whether they are appropriate.

When making your own custom exception class, you need to inherit from a builtin base class. 
The [list and description of builtin exception classes](https://docs.python.org/3/library/exceptions.html) can help you to chose.


# GV: Global Variables should be avoided

Global variables should generally be avoided in Python for several reasons:

Namespace pollution: When global variables are used excessively, it can lead to namespace pollution, which makes it difficult to keep track of variable names and can result in naming conflicts.

- **Dependency issues**: Global variables create dependencies that can make it difficult to change code in the future. When multiple functions rely on a global variable, it can be challenging to make changes to the variable without breaking the code in unexpected ways.
- **Security issues**: Global variables can be accessed from anywhere in the code, which can make it difficult to ensure that the variable is used correctly and securely. This can lead to vulnerabilities in the code, such as data leaks or unauthorized access.
- **Debugging and testing difficulties**: When code relies heavily on global variables, it can make it difficult to debug and test the code. Global variables can make it hard to isolate specific parts of the code, which can lead to longer debugging and testing times.

In general, it is better to use local variables whenever possible, as they are easier to manage, are less prone to bugs, and are more secure. When global variables are required, they should be used judiciously, and the code should be designed in a way that minimizes their use and potential side effects.