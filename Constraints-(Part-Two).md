### Overview

* [The `IConstraint<TValueIn, TValueOut>` interface](#the-iconstrainttvaluein-tvalueout-interface)
* [Creating a constraint pipeline](#creating-a-constraint-pipeline)
* [The `.MapInputToOutput()` method](#the-mapinputtooutput-method)
* [The `IConstraintWithErrorMessage<TValueIn, TValueOut>` interface](#the-iconstraintwitherrormessagetvaluein-tvalueout-interface)
* [The `IsInstanceOfConstraint<TValueIn, TValueOut> class`](#the-isinstanceofconstrainttvaluein-tvalueout-class)
* [The `AsConstraint<TValueIn, TValueOut>` class](#the-asconstrainttvaluein-tvalueout-class)
* [Using AND, OR and INVERT on filter-constraints](#using-and-or-and-invert-on-filter-constraints)
* [Built-in filter-constraints](#built-in-filter-constraints)
* [Implementing a custom filter-constraint](#implementing-a-custom-filter-constraint)

In [Part One](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints--(Part-One)), we discussed the _Specification Pattern_ and how this pattern is implemented in the `Kingo.BuildingBlocks` framework using the following interfaces and classes:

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

### Creating a constraint pipeline
Suppose, for example, you have a value of type `int?` and you want to check that this value is not **null** _and_ is smaller than **8**. It would be simple enough to implement a custom constraint that does this for us, but we could also chain two built-in constraints to do the same:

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

When we call `.IsNotSatisfiedBy(int?, out IErrorMessage, out int)` on this constraint, the composite constraint first invokes the `HasValueConstraint<int>`. If it fails (_valueIn_ is **null**), it stops executing and outputs the error message produced by the `HasValueConstraint<int>` instance. Otherwise, the `HasValueConstraint<int>` will output the number that was entered, which is immediately forwarded to the `IsSmallerThanConstraint<int>`.

Again, if this one fails, execution is stopped and its error message is returned through the _errorMessage_ parameter. If it succeeds, _valueOut_ is set to the value of _valueIn_ that was validated. Basically, its just another form of the **Pipes-and-Filters Pattern**, where each constraint acts like a filter that may fail and output an error message:

_Image here..._

### The `.MapInputToOutput()` method
Since the `HasValueConstraint<TValue>` 'transforms' a `Nullable<TValue>` to an instance of `TValue`, it implements the `IConstraint<TValue?, TValue>` interface (where `TValue` must be a value type). You could say that this constraint is a native filter-constraint. 

On the other hand, the `IsSmallerThanConstraint<int>` is just a 'regular' constraint that checks but does not transform its input value, and so it does not implement the `IConstraint<TValueIn, TValueOut>` interface. To use it inside the constraint pipeline, you can call the `.MapInputToOutput()` method on this constraint - which is part of the `IConstraint<TValue>` interface (and we didn't show earlier). The `.MapInputToOuput()` method converts this constraint into one that implements the `IConstraint<TValue, TValue>` interface - just passing along the input value when the constraint was satisfied by it. This trick makes it possible to use _any_ constraint inside a constraint pipeline - whether you actually transform the value or not.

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

Its utility is in the fact that the `IConstraintWithErrorMessage<TValueIn, TValueOut>` methods preserve the type information of the filter-constraint implementing it - that is, it returns instance of `IConstraintWithErrorMessage<TValueIn, TValueOut>` instead of `IConstraintWithErrorMessage<TValueIn>`:

```csharp

var constraint = new HasValueConstraint<int>().WithName("name").WithErrorMessage("error message");
if (constraint.IsNotSatisfiedBy(valueIn, out errorMessage, out valueOut))
{
    Console.WriteLine(errorMessage.ToString());
}
else
{
    // Do something with valueOut...
}

```

### The `IsInstanceOfConstraint<TValueIn, TValueOut>` class
Besides the `HasValueConstraint<TValue>` class, the `Kingo.BuildingBlocks` framework comes with a few other built-in filter constraints. Probably the most useful one is the `IsInstanceOfConstraint<TValueIn, TValueOut>` class. Needless to say, this constraint checks whether or not the input of type `TValueIn` can be converted (cast) to a value of type `TValueOut` and returns an error message if it can't. It's use is also straightforward:

```csharp

object valueIn = GetSomeValue();
string valueOut;
IErrorMessage errorMessage;

var constraint = new IsInstanceOfConstraint<object, string>();
if (constraint.IsNotSatisfiedBy(valueIn, out errorMessage, out valueOut))
{
    Console.WriteLine(errorMessage.ToString());
}
else
{
    // Do something with the resulting string value here...
}

```

### The `AsConstraint<TValueIn, TValueOut>` class
The `AsConstraint<TValueIn, TValueOut>` class is similar to the `IsInstanceOfConstraint<TValueIn, TValueOut>` class, but differs in that it never actually fails. It attempts to cast the input of type `TValueIn` to an instance of `TValueOut` by using the **as** operator - which is why `TValueOut` must be a reference type. This means that if the conversion fails - or the input is a **null** value, the resulting output will be **null**, but it never returns an error message. (In other words: The `IsSatisfiedBy()` methods always return **true**, whereas the `IsNotSatisfiedBy()` overloads always return **false**.) Because of this behavior, you should only use the `AsConstraint<TValueIn, TValueOut>` class in cases where you'll know the conversion will succeed - if you're not, use the `IsInstanceOfConstraint<TValueIn TValueOut>` class, because you'll receive an appropriate error message if the conversion fails.

So why not always just use the `IsInstanceOfConstraint<TValueIn, TValueOut>` class? Well, that's because regular casting is slightly more expensive than using the **as** operator, so in scenarios where you are only casting a value to connect it to another constraint that requires an input value of a certain type, but you are certain the cast will succeed, use the `AsConstraint<TValueIn, TValueOut>`:

```csharp

object valueIn = GetUserInput();
string valueOut;
IErrorMessage errorMessage;

var isNotNull = new IsNotNullConstraint().MapInputToOutput();
var asString = new AsConstraint<object, string>();
var containsValue = new StringContainsConstraint("Some value").MapInputToOutput();
var constraint = isNotNull().And(asString).And(containsValue);
if (constraint.IsNotSatisfiedBy(valueIn, out errorMessage, out valueOut))
{
    Console.WriteLine(errorMessage.ToString());
}
else
{
    // Do something with the resulting string value here...
}

```

### Using AND, OR and INVERT on filter-constraints
Since the `IConstraint<TValueIn, TValueOut>` extends the `IConstraint<TValue>` interface, all types that implement the former also support the logical operator methods defined by the latter. In other words, we can still use `.And(IConstraint<TValueIn>)`, `.Or(IConstraint<TValueIn>)` and `.Invert(StringTemplate, Identifier)` on a filter-constraint - no strings attached. However, because these methods are not overloaded by the `IConstraint<TValueIn, TValueOut>` interface, you will lose the ability to chain the resulting constraint, unless you call `.MapInputToOutput()` on the result:

```csharp
object value = GetSomeValue();
IErrorMessage errorMessage;

var isInt = new IsInstanceOfConstraint<object, int>().WithName("a");
var isString = new IsInstanceOfConstraint<object, string>().WithName("b");

// Result is of type IConstraintWithErrorMessage<object>.
var constraint = isInt.Or(isString).WithErrorMessage("{member.FullName} ({member.Type}) must be of type '{a.Type.Name}' or '{b.Type.Name}'."); 
if (constraint.IsNotSatisfiedBy(value, out errorMessage))
{
    // Value (type) must be of type 'Int32' or `String`.
    Console.WriteLine(errorMessage.ToString());
}

```

### Built-in filter-constraints
_TODO..._

### Implementing a custom filter-constraint
It goes without saying that you can implement your own filter-constraint. Analogous to [implementing a regular constraint](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints--(Part-One)#implementing-a-custom-constraint), filter-constraints can be implemented by implementing the `IConstraint<TValueIn, TValueOut>` interface, but the easiest route to do so is to inherit from the generic abstract `Constraint<TValueIn, TValueOut>` base class. Suppose, for example, we want to create a constraint that takes a `string` and checks if this value can be converted to an instance of the `System.Drawing.Color` struct, then start as follows:

```csharp

public sealed class IsColorConstraint : Constraint<string, Color>
{
    public IsColorConstraint() { }    
}    

```

Then add the necessary copy constructors and implement the `.WithErrorMessage(StringTemplate)` and `.WithName(Identifier)` methods:

```csharp

public sealed class IsColorConstraint : Constraint<string, Color>
{
    public IsColorConstraint() { }  

    private IsColorConstraint(IsColorConstraint constraint, StringTemplate errorMessage)
        : base(constraint, errorMessage) { }  

    private IsColorConstraint(IsColorConstraint constraint, Identifier name)
        : base(constraint, name) { }  

    public override IConstraintWithErrorMessage<string, Color> WithName(Identifier name)
    {
        return new IsColorConstraint(this, name);
    }

    public override IConstraintWithErrorMessage<string, Color> WithErrorMessage(StringTemplate errorMessage)
    {
        return new IsColorConstraint(this, errorMessage);
    }
}    

```

Also, don't forget to define a custom error message that is a little bit more descriptive than the default error message:

```csharp

    protected override StringTemplate ErrorMessageIfNotSpecified
    {
        get { return StringTemplate.Parse("{member.FullName} ({member.Value}) is not a valid color'."); }
    }

```

Finally, implement the constraint-logic by overriding the `IsSatisfiedBy(string, out Color)` method:

```csharp

    public override bool IsSatisfiedBy(string valueIn, out Color valueOut)
    {
        try
        {
            valueOut = Color.FromName(valueIn);
            return true;
        }
        catch
        {
            valueOut = Color.Empty;
            return false;
        }
    }

```

Your constraint should now compile and be ready to use. There is still room for improvement, however. Note that the base implementation of the `IsSatisfiedBy(string)` method (the one _without_ the output parameter inherited from the `IConstraint<TValueIn>` interface), just calls the `IsSatisfiedBy(string, out Color)` with a dummy out parameter. In some cases, this doesn't matter much, but in this case we pay a penalty that we don't have to pay when the `IsSatisfiedBy(string)` method is called, namely catching the `Exception` if the conversion fails, which is relatively expensive. If all we need to do is to check whether or not the input value _would_ convert without performing the actual conversion, we can sometimes optimize the `IsSatisfiedBy(TValue)` method by providing a different implementation.

In this case, the documentation of the `Color.FromName(string name)` method tells us that the conversion will succeed if and only if _name_ resembles the name of one of the values of the `KnownColor` enumeration. As such, we can simply check if the provided value meets this requirement inside the `IsSatisfiedBy(string)` method:

```csharp   

    public override bool IsSatisfiedBy(string value)
    {
        return _KnownColorValues.Value.Any(name == value);
    }

    private static readonly Lazy<string[]> _KnownColorValues = new Lazy<string[]>(LoadColorValues, true);

    private static string[] LoadColorValues()
    {
        return Enum.GetNames(typeof(KnownColor));
    }

```

When implementing filter-constraints, always look for opportunities like this to improve the performance of your constraint.

This concludes Part Two. Now take a cup of coffee and prepare for [Part Three](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints-(Part-Three)), where we'll look at using constraints to implement validation logic.


