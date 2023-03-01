# DI: Dependency Inversion

[Dependency Inversion](https://en.wikipedia.org/wiki/Dependency_inversion_principle) and [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) are two closely related design patterns that are used in software development to achieve decoupling between different components of a system.

**Dependency Inversion** (DI) is a principle that states that high-level modules should not depend on low-level modules, but instead, both should depend on abstractions. In other words, instead of creating dependencies between concrete classes, we create interfaces or abstract classes that define the contract between the two. This way, the high-level modules can remain unaware of the implementation details of the low-level modules, and changes to the low-level modules won't affect the high-level ones.

**Dependency Injection** (DI), on the other hand, is a technique used to implement the Dependency Inversion principle. DI is a pattern that allows the creation of objects that depend on other objects to be managed by an external component, which is responsible for injecting the required dependencies into the dependent objects. This way, the dependent objects do not have to create their dependencies directly, but instead, receive them from the external component, which is typically a dependency injection framework or container.

In essence, Dependency Injection is a technique for implementing Dependency Inversion, which helps achieve loose coupling between different components of a system. By decoupling the components, it becomes easier to maintain, test, and evolve the system over time, as changes to one component do not affect the other components.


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
