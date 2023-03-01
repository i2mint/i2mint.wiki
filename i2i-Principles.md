
# UBPI: Use builtin python interfaces

Following the [Dependency Inversion](https://github.com/i2mint/i2mint/wiki/General-Principles#di-dependency-inversion) principle, 
we should depend on abstractions. We should make those abstractions as simple and consistent as possible as well as 
appropriate for the concern/domain that the particular layer is dealing with. 

When the layer's domain (see [https://github.com/i2mint/i2mint/wiki/General-Principles#ddd-domain-driven-design](https://en.wikipedia.org/wiki/Domain-driven_design) is expressed in python, an appropriate choice of a "simple and consistent" interface would be to use the interface of the python language itself (namely it's builtins and standard libs). 

As far as data access is concerned, for example, this means we should first look at 
[the abstract base classes](https://docs.python.org/3/library/collections.abc.html#collections-abstract-base-classes)
(not necessarily using them as base classes, but preferably as interfaces only). 
(Related to the ["Facade and Centralize Data Access"](https://github.com/i2mint/i2mint/wiki/General-Patterns#fcda-facade-and-centralize-data-access) guideline.)

Similarly, we should favor writing our business logic using python idioms instead of using specific words (unless we have a strong domain-oriented reason to do so). 
