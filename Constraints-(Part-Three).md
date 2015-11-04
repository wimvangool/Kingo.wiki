### Overview

In [Part One](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints--(Part-One)) we introduced the _Specification Pattern_ and how this pattern is implemented through the `IConstraint<TValue>` interface and related types. The [Part Two](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints-(Part-Two)), we saw how you can use filter-constraints to create a constraint pipeline, where each constraint validates and transforms a value and then hands it to the next constraint, all on the the basis of the `IConstraint<TValueIn, TValueOut>` interface. In this part, we'll be using constraints to perform a form of **validation** or **verification** on members of a certain type.

### The `ConstraintValidator<TMessage>` class



