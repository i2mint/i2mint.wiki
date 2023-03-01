

# FCDA: Facade and Centralize Data Access

This is [Dependency Inversion](https://github.com/i2mint/i2mint/wiki/General-Principles#di-dependency-inversion)
applied to data access. 

What to do: Get your data through a as centralized-as-possible, as-simple-as-possible and as-domain-specific-as-possible interface. 

What **not** to do: Have any code that opens files, connects to DBs, downloads URLs etc. anywhere in your business logic code. 

How? The main idea of the pattern comes in many names such as [Data Access Object (DAO)](https://en.wikipedia.org/wiki/Data_access_object), [Repository Pattern](https://www.cosmicpython.com/book/chapter_02_repository.html), [Hexagonal architecture, or ports and adapters architecture](https://en.wikipedia.org/wiki/Hexagonal_architecture_(software)) for data.

Here are tools that can help out:
* [dol](https://github.com/i2mint/dol), [py2store](https://github.com/i2mint/py2store), and the many related packages ([to name a few](https://github.com/i2mint/dol#a-list-of-stores-for-various-uses)), when we a key-value interface can be used
* [creek](https://github.com/i2mint/creek) when dealing with streams, iterables, sequences.