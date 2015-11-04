### Overview

In Part One, we discussed the _Specification Pattern_ and how this pattern is implemented in the `Kingo.BuildingBlocks` framework using the following interfaces and classes:

* The `IConstraint<TValue>` interface defines the basic members of a constraint.
* The `IConstraintWithErrorMessage<TValue>` interface extends the `IConstraint<TValue>` interface by adding methods to update the name of error message of a constraint.
* The `Constraint<TValue>` is the generic abstract base class you can inherit from when you want to implement a custom constraint.

In this part, we introduce the `IConstraint<TValueIn, TValueOut>` interface and related types, which basically allow you to create a _pipeline_ of constraints, where each constraint not only validates a value, but also transforms and outputs its value, so that it can be used by the next constraint, and so on.

### The `IConstraint<TValueIn, TValueOut>` interface
The `IConstraint<TValueIn, TValueOut>` extends the `IConstraint<TValue>` interface by adding the following members:

```csharp

    public interface IConstraint<TValueIn, TValueOut> : IConstraint<TValueIn>
    {
        IConstraint<TValueIn, TResult> And<TResult>(IConstraint<TValueOut, TResult> constraint);

        bool IsSatisfiedBy(TValueIn valueIn, out TValueOut valueOut);

        bool IsNotSatisfiedBy(TValueIn valueIn, out IErrorMessage errorMessage, out TValueOut valueOut);
    }

```

As you can see, implementors of the `IConstraint<TValueIn, TValueOut>` interface act somewhat like a function with type parameter `TValueIn` as the input type and `TValueOut` as the output type. When you call the `.IsSatisfiedBy(TValueIn, out TValueOut)` method, the constraint first validates the input value like a regular constraint, but if _valueIn_ satisfies the constraint, it also transforms _valueIn_ to a type of `TValueOut` and returns the result through its _valueOut_ out parameter. If the constraint fails for _valueIn_, _valueOut_ is set to its default value. In a sense, it works just like the `int.TryParse(string, out int)` method.

The `IsNotSatisfiedBy(TValueIn, out IErrorMessage, out TValueOut)` also overloads its `IConstraint<TValue>`-sibling by adding an out-parameter for the output value, but, as you might guess, this method produces an output value only if it returns **false** instead of **true**.

The generic `.And<TResult>(IConstraint<TValueOut, TResult>)` method is the one that enables you to create a chain or pipeline of constraints, each one validating and transforming the value it receives. As you can deduce from its signature, an instance of `IConstraint<TValueIn, TValueOut>` can be linked to an instance of `IConstraint<TValueOut, TResult>`, where the first constraint outputs a value of type `TValueOut`, which is the input type of the second constraint. Combining these two constraints results in a constraint that takes a value of type `TValueIn` as input and eventually outputs a value of type `TResult`, thus returning an instance of type  `IConstraint<TValueIn, TResult>`.

### Creating a constraint pipeline using AND


