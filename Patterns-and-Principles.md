# DI: Dependency Inversion

[Dependency Inversion](https://en.wikipedia.org/wiki/Dependency_inversion_principle) and [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) are two closely related design patterns that are used in software development to achieve decoupling between different components of a system.

**Dependency Inversion** (DI) is a principle that states that high-level modules should not depend on low-level modules, but instead, both should depend on abstractions. In other words, instead of creating dependencies between concrete classes, we create interfaces or abstract classes that define the contract between the two. This way, the high-level modules can remain unaware of the implementation details of the low-level modules, and changes to the low-level modules won't affect the high-level ones.

**Dependency Injection** (DI), on the other hand, is a technique used to implement the Dependency Inversion principle. DI is a pattern that allows the creation of objects that depend on other objects to be managed by an external component, which is responsible for injecting the required dependencies into the dependent objects. This way, the dependent objects do not have to create their dependencies directly, but instead, receive them from the external component, which is typically a dependency injection framework or container.

In essence, Dependency Injection is a technique for implementing Dependency Inversion, which helps achieve loose coupling between different components of a system. By decoupling the components, it becomes easier to maintain, test, and evolve the system over time, as changes to one component do not affect the other components.


# GV: Global Variables should be avoided

Global variables should generally be avoided in Python for several reasons:

Namespace pollution: When global variables are used excessively, it can lead to namespace pollution, which makes it difficult to keep track of variable names and can result in naming conflicts.

- **Dependency issues**: Global variables create dependencies that can make it difficult to change code in the future. When multiple functions rely on a global variable, it can be challenging to make changes to the variable without breaking the code in unexpected ways.
- **Security issues**: Global variables can be accessed from anywhere in the code, which can make it difficult to ensure that the variable is used correctly and securely. This can lead to vulnerabilities in the code, such as data leaks or unauthorized access.
- **Debugging and testing difficulties**: When code relies heavily on global variables, it can make it difficult to debug and test the code. Global variables can make it hard to isolate specific parts of the code, which can lead to longer debugging and testing times.

In general, it is better to use local variables whenever possible, as they are easier to manage, are less prone to bugs, and are more secure. When global variables are required, they should be used judiciously, and the code should be designed in a way that minimizes their use and potential side effects.
