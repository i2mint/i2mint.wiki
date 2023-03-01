# DI: Dependency Inversion

[Dependency Inversion](https://en.wikipedia.org/wiki/Dependency_inversion_principle) and [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) are two closely related design patterns that are used in software development to achieve decoupling between different components of a system.

**Dependency Inversion** (DI) is a principle that states that high-level modules should not depend on low-level modules, but instead, both should depend on abstractions. In other words, instead of creating dependencies between concrete classes, we create interfaces or abstract classes that define the contract between the two. This way, the high-level modules can remain unaware of the implementation details of the low-level modules, and changes to the low-level modules won't affect the high-level ones.

**Dependency Injection** (DI), on the other hand, is a technique used to implement the Dependency Inversion principle. DI is a pattern that allows the creation of objects that depend on other objects to be managed by an external component, which is responsible for injecting the required dependencies into the dependent objects. This way, the dependent objects do not have to create their dependencies directly, but instead, receive them from the external component, which is typically a dependency injection framework or container.

In essence, Dependency Injection is a technique for implementing Dependency Inversion, which helps achieve loose coupling between different components of a system. By decoupling the components, it becomes easier to maintain, test, and evolve the system over time, as changes to one component do not affect the other components.

# DDD: Domain Driven Design

[Domain Driven Design (DDD)](https://en.wikipedia.org/wiki/Domain-driven_design) 
is a software development approach that emphasizes understanding and modeling the business domain to build software that is aligned with business needs. It advocates the use of a common language between developers and domain experts to model the business domain, splitting the domain into bounded contexts, using aggregates, entities and value objects to model domain concepts, and domain services and events to encapsulate domain logic. The philosophy of DDD is to focus on the core business domain and to build software that accurately reflects its behaviors and rules, resulting in more maintainable, reliable, and scalable software systems.

