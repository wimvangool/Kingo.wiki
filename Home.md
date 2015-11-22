---
### Overview
The `Kingo.BuildingBlocks` framework is a **general purpose utility framework** meant to speed up the development of **message-driven applications** based on the .NET Framework. It's divided up into four main components

* a **core assembly**, containing all fundamental types and classes,
* an assembly specific for **back-end** implementation,
* an assembly specific for **back-end testing** using the _message-in/message-out_ paradigm,
* and an assembly specific for **front-end** implementation.

---
### Kingo.BuildingBlocks (Core)
The core assembly defines all fundamental types and classes that can be used in both front-end as well as back-end development. The main features include but are not limited to:

* Easy implementation of [Messages](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Messages) that can copy and validate themselves.
* Extensive support for message validation, including built-in validators such as the [`Validator`](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Messages#the-validatortmessage-class) and the [`ConstraintValidator<T>`](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Validating-with-Constraints--(Basics)#the-constraintvalidatort-class) classes.
* A sophisticated implementation of the [Specification Pattern](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Specification-Pattern), which could be used to implement business rules, for example.
* The [`Clock`](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Clocks) class and specific implementations of the `IClock` interface, allowing you to effortlessly control time from your unit tests as well as use your own `IClock` implementation in production.
* The [`StringTemplate`](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/StringTemplates) and [`Identifier`](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Identifiers) classes, which allow you to work with format strings of which the arguments are not identified by index but by name.

---
### Kingo.BuildingBlocks.Server
_Still under construction..._

---
### Kingo.BuildingBlocks.Server.TestEngine
_Still under construction..._

---
### Kingo.BuildingBlocks.Clients
_Still under construction..._
