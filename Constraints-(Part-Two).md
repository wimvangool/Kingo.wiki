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
Suppose, for example, you have a value of type `int?` and you want to check that this value is not **null** _and_ is smaller than a specific value, such as **8**, for example. It would be simple enough to implement a custom constraint that does this for us, but we could also chain two built-in constraints to do the same:

```csharp

    var input = Console.ReadLine();
    int? valueIn = string.IsNullOrWhiteSpace(input) ? null : int.Parse(input);
    int valueOut;
    IErrorMessage errorMessage;

    var hasValue = new HasValueConstraint<int>();
    var isSmallerThanEight = new IsSmallerThanConstraint<int>(8);
    var constraint = hasValue.And(isSmallerThanEight.MapInputToOutput());
    if (constraint.IsNotSatisfiedBy(valueIn, out errorMessage, out valueOut))
    {
        Console.WriteLine(errorMessage.ToString());
    }

```

In the example above, we let the user enter a number. However, when he decides to enter nothing (or just white space), we interpret the value as **null**. We then build a constraint pipeline by chaining the `HasValueConstraint<int>` with the `IsSmallerThanConstraint<int>`. This results in a composite constraint that first checks whether or not a number was entered, and if so, whether or not it is smaller than **8**.

When we call `.IsNotSatisfiedBy(int?, out IErrorMessage, out int)` on this constraint, the composite constraint first invokes the `HasValueConstraint<int>`. If it fails (valueIn is **null**), it stops executing and outputs the error message produced by the `HasValueConstraint<int>` instance. Otherwise, the `HasValueConstraint<int>` will output the number that was entered, which is immediately forwarded to the `IsSmallerThanConstraint<int>`.

Again, if this one fails, execution is stopped and its error message is returned through the _errorMessage_ parameter. If it succeeds, _valueOut_ is set to the value of _valueIn_ that was validated. Basically, its just another form of the **Pipes-and-Filters Pattern**, where each constraint acts like a filter that may fail and output an error message:

_Image here..._

### The `.MapInputToOutput()` method
Since the `HasValueConstraint<TValue>` 'transforms' a `Nullable<TValue>` to an instance of `TValue`, it implements the `IConstraint<TValue?, TValue>` interface (where `TValue` must be a value type). You could say that this constraint is a native filter-constraint. 

On the other hand, the `IsSmallerThanConstraint<int>` is just a 'regular' constraint that just checks but does not transform its input value, and so it does not implement the `IConstraint<TValueIn, TValueOut>` interface. To use it inside the constraint pipeline, you can call the `.MapInputToOutput()` method on this constraint - which is part of the `IConstraint<TValue>` interface, deliberately omitted earlier. The `.MapInputToOuput()` method converts this constraint into one that implements the `IConstraint<TValue, TValue>` interface - just passing along the input value when the constraint was satisfied by it. This trick makes it possible to use _any_ constraint inside a constraint pipeline - whether you actually transform the value or not.

### The `IConstraintWithErrorMessage<TValueIn, TValueOut>` interface
Most constraints that implement the `IConstraint<TValueIn, TValueOut>` interface also implement the `IConstraintWithErrorMessage<TValueIn, TValueOut>`  interface. Just like its brother - the `IConstraintWithErrorMessage<TValue>` interface - this interface adds methods to a constraint to update its name or error message:

```csharp

    public interface IConstraintWithErrorMessage<TValueIn, TValueOut> : IConstraint<TValueIn, TValueOut>, IConstraintWithErrorMessage<TValueIn>
    {
        new IConstraintWithErrorMessage<TValueIn, TValueOut> WithName(string name);

        new IConstraintWithErrorMessage<TValueIn, TValueOut> WithName(Identifier name);

        new IConstraintWithErrorMessage<TValueIn, TValueOut> WithErrorMessage(string errorMessage);

        new IConstraintWithErrorMessage<TValueIn, TValueOut> WithErrorMessage(StringTemplate errorMessage);
    }

```

Its utility is in the fact that the `IConstraintWithErrorMessage<TValueIn, TValueOut>` methods preserve the type information of the filter-constraint implementing it - that is, it returns instance of `IConstraintWithErrorMessage<TValueIn, TValueOut>` instead of `IConstraintWithErrorMessage<TValueIn>` .

### The `IsInstanceOfConstraint<TValueIn, TValueOut>` class
Besides the `HasValueConstraint<TValue>` class, the `Kingo.BuildingBlocks` framework comes with a few other built-in filter constraints. Probably the most useful one is the `IsInstanceOfConstraint<TValueIn, TValueOut>` class.

### The `AsConstraint<TValueIn, TValueOut>` class



