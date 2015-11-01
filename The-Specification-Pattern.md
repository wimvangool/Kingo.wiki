### Overview

A few years ago, [Eric Evans](https://domainlanguage.com/) and [Martin Fowler](http://www.martinfowler.com/) talked about the [Specification Pattern](https://en.wikipedia.org/wiki/Specification_pattern). This **Design Pattern** uses `Specification<T>` classes to encapsulate bits and pieces of business logic for a certain type of `T`, essentially checking whether or not a certain instance of `T` satisfies the specification at hand. In the `Kingo.BuildingBlocks` framework, the Specification Pattern is implemented through _constraints_ and extends the pattern in several ways. 

### The `IConstraint<TValue>` interface
In the typical variant - the one Eric and Martin talk about - specifications are mere containers of the specification-logic. The `Kingo.BuildingBlocks` framework adds to this the notion of a **Name** and an **ErrorMessage** for each constraint. Before we explain why this has certain advantages, let's take a look at the (stripped down version of the) `IConstraint<TValue>` interface:

```csharp
    public interface IConstraint<TValue>
    {
        #region [====== And, Or & Invert ======]

        IConstraint<TValue> And(IConstraint<TValue> constraint);

        IConstraintWithErrorMessage<TValue> Or(IConstraint<TValue> constraint);

        IConstraint<TValue> Invert(StringTemplate errorMessage, Identifier name = null);

        #endregion

        #region [====== IsSatisfiedBy & IsNotSatisfiedBy ======]
       
        bool IsSatisfiedBy(TValue value);

        bool IsNotSatisfiedBy(TValue value, out IErrorMessage errorMessage);

        #endregion
    }
```

As you can see in the definition above, the `IConstraint<TValue>` interface largely resembles the `ISpecification<T>` interface of Evans and Fowler, providing several methods to combine a constraint with another one (`.And()` & `.Or()`), to invert it (`.Invert()`) and to check whether or not the constraint is satisfied by a particular instance of `TValue` (`.IsSatisfiedBy(TValue)`). In addition, it also contains a method to check whether or not the constraint is _not_ satisfied by a certain instance of `TValue` (`IsNotSatisfiedBy(TValue, out IErrorMessage)`). When this method returns **true**, it returns the error message that was associated with the constraint that failed as well, which can then be used for typical stuff like throwing exceptions, logging or showing errors messages in the UI:

```csharp
    IErrorMessage errorMessage;
    
    var constraint = CreateSomeConstraint();
    if (constraint.IsNotSatisfiedBy(someValue, out errorMessage))
    {
        // Do something with the error message here...
    }
```

### The `IConstraintWithErrorMessage<TValue>` interface
The observant reader may have noticed that the `.Or()` method does not return an instance of `IConstraint<TValue>` but of `IConstraintWithErrorMessage<TValue>`. This interface extends the `IConstraint<TValue>` interface by adding several methods to update the `Name` and/or `ErrorMessage` of a constraint:

```csharp
    public interface IConstraintWithErrorMessage<TValue> : IConstraint<TValue>
    {
        IConstraintWithErrorMessage<TValue> WithName(Identifier name);

        IConstraintWithErrorMessage<TValue> WithErrorMessage(StringTemplate errorMessage);
    }
```

Note that the methods `.WithName(Identifier)` and `.WithErrorMessage(StringTemplate)` do not actually update the name or error message of the constraint, but return a copy of the constraint with the updated values. This is because every constraint should be **immutable**.

### Using and combining constraints
The framework comes with many built-in constraints, mostly for basic comparison, null-checks, etc. Before we explain how to implement your own constraint, however, we will use these built-in constraints to show you how constraints can be used, how to specify your own error messages and how constraints can be combined to create _composite_ constraints. Let's take the generic `IsEqualToConstraint<TValue>` to check whether or not a certain integer is equal to a specific value and obtain an error message if it isn't:

```csharp    
    var value = int.Parse(Console.ReadLine());
    var other = int.Parse(Console.ReadLine());

    IErrorMessage errorMessage;

    var constraint = new IsEqualToConstraint<int>(other);
    if (constraint.IsNotSatisfiedBy(value, out errorMessage))
    {
        Console.WriteLine(errorMessage.ToString());
    }
    else
    {
        Console.WriteLine("You entered the same number twice!");
    }
```

The example shows that two numbers are entered and then compared. If they are not the same number, the error message returned by the constraint is printed. If you were to enter **8** and **10**, for example, the error message will be something like _'Value (8) must be equal to '10'.'_.
