# DI: Dependency Inversion

[Dependency Inversion](https://en.wikipedia.org/wiki/Dependency_inversion_principle) and [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) are two closely related design patterns that are used in software development to achieve decoupling between different components of a system.

**Dependency Inversion** (DI) is a principle that states that high-level modules should not depend on low-level modules, but instead, both should depend on abstractions. In other words, instead of creating dependencies between concrete classes, we create interfaces or abstract classes that define the contract between the two. This way, the high-level modules can remain unaware of the implementation details of the low-level modules, and changes to the low-level modules won't affect the high-level ones.

**Dependency Injection** (DI), on the other hand, is a technique used to implement the Dependency Inversion principle. DI is a pattern that allows the creation of objects that depend on other objects to be managed by an external component, which is responsible for injecting the required dependencies into the dependent objects. This way, the dependent objects do not have to create their dependencies directly, but instead, receive them from the external component, which is typically a dependency injection framework or container.

In essence, Dependency Injection is a technique for implementing Dependency Inversion, which helps achieve loose coupling between different components of a system. By decoupling the components, it becomes easier to maintain, test, and evolve the system over time, as changes to one component do not affect the other components.


