### Overview

A few years ago, [Eric Evans](https://domainlanguage.com/) and [Martin Fowler](http://www.martinfowler.com/) talked about the [Specification pattern](https://en.wikipedia.org/wiki/Specification_pattern). This **Design Pattern** uses `Specification<T>` classes to encapsulate bits and pieces of business logic for a certain type of object `T`, essentially checking whether or not a certain instance satisfies the specification at hand. The main method on such `Specification<T>` class was the `IsSatisfiedBy(T value)` method, returning a boolean indicating whether or not the specification was satisfied or not:

```csharp
   var flower = GetFlower();

   var isBlueSpecification = new IsBlueSpecification();
   if (isBlueSpecification.IsSatisfiedBy(flower))
   {
       // The flower is blue.
   }
   else
   {
       // The flower is not blue.
   }   
```

The real elegance of this pattern is that it can be used to combine several different rules or specifications using ordinary boolean logic:

```csharp
   var flower = GetFlower();

   var isBlueSpecification = new IsBlueSpecification();
   var isRedSpecification = new IsRedSpecification();
   var isBlueOrRedSpecification = isBlueSpecification.Or(isRedSpecification);
   if (isBlueOrRedSpecification.IsSatisfiedBy(flower))
   {
       // The flower is eiter red or blue.
   }
   else
   {
       // The flower is red nor blue.
   }   
```

For simple specifications this may seem over-engineered, but for an application with lots of different types of specifications, both simple and complex, the Specification-pattern can really help tackle this complexity and keep your code readable, testable and maintainable.

### The Basic Constraint interfaces and classes
In the `Kingo.BuildingBlocks` framework, the Specification-pattern is implemented through **constraints** and extends it in several ways. In the typical variant - the one Eric and Martin talk about - specifications are mere containers of the specification-logic. The `Kingo.BuildingBlocks` framework adds to this the notion of a **Name** and an **ErrorMessage** for each constraint. Before we explain why this has certain advantages, let's take a look at the stripped down version of the `IConstraint<TValue>` interface:

```csharp
    #region [====== And, Or & Invert ======]

    IConstraint<TValue> And(IConstraint<TValue> constraint);

    IConstraintWithErrorMessage<TValue> Or(IConstraint<TValue> constraint);

    IConstraint<TValue> Invert(StringTemplate errorMessage, Identifier name = null);

    #endregion

    #region [====== IsSatisfiedBy & IsNotSatisfiedBy ======]
       
    bool IsSatisfiedBy(TValue value);

    bool IsNotSatisfiedBy(TValue value, out IErrorMessage errorMessage);

    #endregion
```

As you can see in the definition above, the `IConstraint<TValue>` interface largely resembles the `ISpecification<T>` interface of Evans and Fowler, providing several methods to combine a constraint with another one (`.And()` & `.Or()`), to invert it (`.Invert()`) and to check whether or not the constraint is satisfied by a particular instance of `TValue` (`.IsSatisfiedBy(TValue)`). In addition, it also contains a method to check whether or not the constraint is _not_ satisfied by a certain instance of `TValue` (`IsNotSatisfiedBy(TValue, out IErrorMessage)`). When this method returns true, it returns the error message that was associated with the constraint that failed as well, which can then be used for typical stuff like throwing exceptions, logging or showing errors messages in the UI.




