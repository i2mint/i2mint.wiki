# DI: Dependency Inversion

[Dependency Inversion](https://en.wikipedia.org/wiki/Dependency_inversion_principle) and [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) are two closely related design patterns that are used in software development to achieve decoupling between different components of a system.

**Dependency Inversion** (DI) is a principle that states that high-level modules should not depend on low-level modules, but instead, both should depend on abstractions. In other words, instead of creating dependencies between concrete classes, we create interfaces or abstract classes that define the contract between the two. This way, the high-level modules can remain unaware of the implementation details of the low-level modules, and changes to the low-level modules won't affect the high-level ones.

**Dependency Injection** (DI), on the other hand, is a technique used to implement the Dependency Inversion principle. DI is a pattern that allows the creation of objects that depend on other objects to be managed by an external component, which is responsible for injecting the required dependencies into the dependent objects. This way, the dependent objects do not have to create their dependencies directly, but instead, receive them from the external component, which is typically a dependency injection framework or container.

In essence, Dependency Injection is a technique for implementing Dependency Inversion, which helps achieve loose coupling between different components of a system. By decoupling the components, it becomes easier to maintain, test, and evolve the system over time, as changes to one component do not affect the other components.


# Facade and Centralize Data Access

This is [Dependency Inversion](https://github.com/i2mint/i2mint/wiki/General-Patterns-and-Principles#di-dependency-inversion)
applied to data access. 

What to do: Get your data through a as centralized-as-possible, as-simple-as-possible and as-domain-specific-as-possible interface. 

What **not** to do: Have any code that opens files, connects to DBs, downloads URLs etc. anywhere in your business logic code. 

How? The main idea of the pattern comes in many names such as [Data Access Object (DAO)](https://en.wikipedia.org/wiki/Data_access_object), [Repository Pattern](https://www.cosmicpython.com/book/chapter_02_repository.html), [Hexagonal architecture, or ports and adapters architecture](https://en.wikipedia.org/wiki/Hexagonal_architecture_(software)) for data.

