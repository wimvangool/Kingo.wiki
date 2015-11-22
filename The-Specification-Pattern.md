---
### Overview

* [The `IConstraint<TValue>` interface](#the-iconstrainttvalue-interface)
* [The `IConstraintWithErrorMessage<TValue>` interface](#the-iconstraintwitherrormessagetvalue-interface)
* [Invoking Constraints](#invoking-constraints)
* [Supplying custom error messages](#supplying-custom-error-messages)
* [Combining Constraints using AND](#combining-constraints-using-and)
* [Combining Constraints using OR](#combining-constraints-using-or)
* [Inverting Constraints](#inverting-constraints)
* [Built-in Constraints](#built-in-constraints)
* [Implementing a custom Constraint](#implementing-a-custom-constraint)
* [Implementing inverse Constraints](#implementing-inverse-constraints)

A few years ago, [Eric Evans](https://domainlanguage.com/) and [Martin Fowler](http://www.martinfowler.com/) talked about the [Specification Pattern](https://en.wikipedia.org/wiki/Specification_pattern). This **Design Pattern** uses `Specification<T>` classes to encapsulate bits and pieces of business logic for a certain type of `T`, essentially checking whether or not a certain instance of `T` satisfies the specification at hand. In the `Kingo.BuildingBlocks` framework, the Specification Pattern is implemented through _constraints_ and extends the pattern in several ways. 

---
### The `IConstraint<TValue>` interface
In the typical variant - the one Eric and Martin talk about - specifications are mere containers of the specification-logic. The `Kingo.BuildingBlocks` framework adds to this the notion of a **Name** and an **ErrorMessage** for each constraint. Before we explain why this has certain advantages, let's take a look at the (stripped down version of the) `IConstraint<TValue>` interface:

```csharp
    public interface IConstraint<TValue> : IConstraint
    {
        #region [====== And, Or & Invert ======]

        IConstraint<TValue> And(IConstraint<TValue> constraint);

        IConstraintWithErrorMessage<TValue> Or(IConstraint<TValue> constraint);

        IConstraint<TValue> Invert(StringTemplate errorMessage, Identifier name = null);

        #endregion

        #region [====== IsSatisfiedBy & IsNotSatisfiedBy ======]
       
        bool IsSatisfiedBy(TValue value);

        bool IsNotSatisfiedBy(TValue value, out IErrorMessageBuilder errorMessage);

        #endregion
    }
```

As you can see in the definition above, the `IConstraint<TValue>` interface largely resembles the `ISpecification<T>` interface of Evans and Fowler, providing several methods to combine a constraint with another one (`.And()` & `.Or()`), to invert it (`.Invert()`) and to check whether or not the constraint is satisfied by a particular instance of `TValue` (`.IsSatisfiedBy(TValue)`). In addition, it also contains a method to check whether or not the constraint is _not_ satisfied by a certain instance of `TValue` (`IsNotSatisfiedBy(TValue, out IErrorMessageBuilder)`). When this method returns **true**, it returns the error message that was associated with the constraint that failed as well, which can then be used for typical stuff like throwing exceptions, logging or showing errors messages in the UI:

```csharp
    IErrorMessageBuilder errorMessage;
    
    var constraint = CreateSomeConstraint();
    if (constraint.IsNotSatisfiedBy(someValue, out errorMessage))
    {
        // Do something with the error message here...
    }
```

---
### The `IConstraintWithErrorMessage<TValue>` interface
The observant reader may have noticed that the `.Or()` method does not return an instance of `IConstraint<TValue>` but of `IConstraintWithErrorMessage<TValue>`. This interface extends the `IConstraint<TValue>` interface by adding several methods to update the `Name` and/or `ErrorMessage` of a constraint:

```csharp
    public interface IConstraintWithErrorMessage<TValue> : IConstraintWithErrorMessage, IConstraint<TValue>
    {
        IConstraintWithErrorMessage<TValue> WithName(Identifier name);

        IConstraintWithErrorMessage<TValue> WithErrorMessage(StringTemplate errorMessage);
    }
```

Note that the methods `.WithName(Identifier)` and `.WithErrorMessage(StringTemplate)` do not actually update the name or error message of the constraint, but return a copy of the constraint with the updated values. This is because every constraint should be **immutable**.

---
### Invoking constraints
The framework comes with many built-in constraints, mostly for basic comparison, null-checks, etc. Before we explain how to implement your own constraint, we will use these built-in constraints to show you how constraints can be used, how to specify your own error messages and how constraints can be combined to create _composite_ constraints. Let's take the generic `IsEqualToConstraint<TValue>` to check whether or not a certain integer is equal to a specific value and obtain an error message if it isn't:

```csharp    
    var value = int.Parse(Console.ReadLine());
    var other = int.Parse(Console.ReadLine());

    IErrorMessageBuilder errorMessage;

    var constraint = new IsEqualToConstraint<int>(other);
    if (constraint.IsNotSatisfiedBy(value, out errorMessage))
    {
        // 'Value (value) must be equal to (other).'
        Console.WriteLine(errorMessage.ToString());
    }
    else
    {
        Console.WriteLine("You entered the same number twice!");
    }
```

The example shows that two numbers are entered and then compared. If they are not the same number, the error message returned by the constraint is printed. If you were to enter **8** and **10**, for example, the error message will be something like _'Value (8) must be equal to '10'.'_.

---
### Supplying custom error messages
If you want to supply your own error message, use the one of the `.WithErrorMessage()` overloads:

```csharp    
    var value = int.Parse(Console.ReadLine());
    var other = int.Parse(Console.ReadLine());

    IErrorMessageBuilder errorMessage;

    var constraint = new IsEqualToConstraint<int>(other).WithErrorMessage("The first value ({member.Value}) was different from the second value ({constraint.Other}).");
    if (constraint.IsNotSatisfiedBy(value, out errorMessage))
    {
        // 'The first value (value) was different from the second value (other).'
        Console.WriteLine(errorMessage.ToString());
    }
    else
    {
        Console.WriteLine("You entered the same number twice!");
    }
```

The error message you supply for a constraint must be a valid [StringTemplate](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/StringTemplates). When a constraint fails, it formats this template by supplying argument-values for the **member** and the **constraint** identifiers in the string. The **member** identifier can be used to display information about the member or value that was checked by the constraint, whereas the **constraint** identifier is replaced by the constraint that failed. Since the `StringTemplate` class supports access of fields and properties of the arguments provided, you can display things like name, value and type about a **member** or any parameters of the **constraint**, such as the _other_ value provided for the `IsEqualToConstraint<int>`. By default, you can access the following properties/information of a **member** inside the error message:

* `member` (`string`) - The fully qualified name of a member, or a friendly format of the type of the member.
* `member.DisplayName` (`string`) - Same as using `member`
* `member.FullName` (`string`) - The fully qualified name of a member.
* `member.Name` (`string`) - The simple name of a member.
* `member.Value` (`object`) - The value of a member.
* `member.Type` (`Type`) - The type of a member.

The properties you can use on the **constraint** identifier of course depend on the type on constraint that failed. It is common, however, that all values you can supply to the constructor of a constraint will be exposed through a public property on that constraint by the same name of the associated constructor parameter in upper camel case; so _other_ becomes _Other_, _value_ becomes _Value_, etc.
 
---
### Combining constraints using AND
One of the primary design principles of the Specification Pattern is that you can combine several simple constraints into one _composite_ constraint using the `And()` and `.Or()` overloads on a constraint. Suppose, for example, that we want a value to be anywhere between **2** en **8** (inclusive), than we can do this as follows:

```csharp
    var value = int.Parse(Console.ReadLine());
    IErrorMessageBuilder errorMessage;

    var isLargerThanOrEqualToTwo = new IsGreaterThanOrEqualToConstraint<int>(2);
    var isSmallerThanOrEqualToEight = new IsSmallerThanOrEqualToConstraint<int>(8);

    var constraint = isLargerThanOrEqualToTwo.And(isSmallerThanOrEqualToEight);
    if (constraint.IsNotSatisfiedBy(value, out errorMessage))
    {
        Console.WriteLine(errorMessage.ToString());
    }    
```

When either of the two child-constraints fail, the error message of the constraint that failed is forwarded to and returned by the composite constraint, enabling you to display a detailed message about which of the underlying constraints actually failed.

---
### Combining constraints using OR
You can also combine constraints using one of the logical `Or()` overloads:

```csharp
    var value = int.Parse(Console.ReadLine());
    IErrorMessageBuilder errorMessage;

    var isEqualToTwo = new IsEqualToConstraint<int>(2);
    var isEqualToEight = new IsEqualToConstraint<int>(8);

    var constraint = isEqualToTwo.Or(isEqualToEight);
    if (constraint.IsNotSatisfiedBy(value, out errorMessage))
    {
        Console.WriteLine(errorMessage.ToString());
    }    
```

As you can guess, the resulting composite constraint will fail if the supplied value is neither **2** or **8**. However, because a logical OR-constraint will, by definition, fail only if _all_ of its child-constraints fail, it's not obvious what the resulting error message will be in this case. In scenarios like the one above, where you don't supply your own error message, an OR-constraint will fall back to a default error message, which will be something along the lines of _'Value (x) is not valid'_.

To provide a better error message, you can simply change the error message of the OR-constraint in the way we demonstrated earlier:

```csharp
    var constraint = isEqualToTwo.Or(isEqualToEight).WithErrorMessage("{member} ({member.Value}) must be equal to either 2 or 8.");
```

This improves the error message, but hardcoding the values of the child-constraints into the error message is not very convenient. You could, of course, use basic string-formatting to create the error message dynamically, but an even better way is to **rename** the child-constraints and refer to these constraints by this name in the template string:

 ```csharp
    var value = int.Parse(Console.ReadLine());
    IErrorMessageBuilder errorMessage;

    var isEqualToTwo = new IsEqualToConstraint<int>(2).WithName("left");
    var isEqualToEight = new IsEqualToConstraint<int>(8).WithName("right");

    var constraint = isEqualToTwo.Or(isEqualToEight).WithErrorMessage("{member} ({member.Value}) must be equal to either {left.Other} or {right.Other}.");
    if (constraint.IsNotSatisfiedBy(value, out errorMessage))
    {
        // Value (value) must be equal to either 2 or 8.
        Console.WriteLine(errorMessage.ToString());
    }    
```

The `.WithName()` overloads take a `string` or `Identifier` as the new name of the constraint and, just like the `.WithErrorMessage()` overloads, return a copy of the constraint, assigning the new name to this copy. (Note that the default name of a constraint is **constraint**.) When an OR-constraint fails, it will utilize _all descendant non-composite constraints_ as argument-values for its associated error message, matching each argument-name with the name of the descendant. This enables us to refer to the **left** and **right** child constraints within the string template and display their values in the resulting error message. Hence, we can use this mechanism to refer to constraints even further down the hierarchy if we want to:

 ```csharp
    var value = int.Parse(Console.ReadLine());
    IErrorMessageBuilder errorMessage;

    var isEqualToTwo = new IsEqualToConstraint<int>(6).WithName("a");
    var isLargerThanOrEqualToTen = new IsGreaterThanOrEqualToConstraint<int>(10).WithName("b");
    var isSmallerThanOrEqualToTwenty = new IsSmallerThanOrEqualToConstraint<int>(20).WithName("c");

    var andConstraint = isLargerThanOrEqualToTen.And(isSmallerThanOrEqualToTwenty);
    var orConstraint = isEqualToTwo.Or(andConstraint).WithErrorMessage("{member} ({member.Value}) must be equal to {a.Other} or be in the range of [{b.Other}, {c.Other}].");

    if (orConstraint.IsNotSatisfiedBy(value, out errorMessage))
    {
        // Value (value) must be equal to 2 or be in the range of [10, 20].
        Console.WriteLine(errorMessage.ToString());
    }    
```

In the example above, all leaf-constraints are assigned a unique name (**a**, **b** and **c**). **b** and **c** are composed into an AND-constraint. Then **a** is composed with this AND-constraint into an OR-constraint. Suppose we supply **6** as a value to this constraint, then **a** will fail first. The OR-constraint will then ask the AND-constraint to verify this value. The AND-constraint will first check constraint **b**, which fails, and thus the AND-constraint also fails. Since both children of the OR-constraint have now failed, it takes the custom error message, scans through the constraint-hierarchy, formats the error message along the way and then finally returns it through the out-parameter.

TODO: Image...

---
### Inverting constraints
The third and final logical operation you can apply to a constraint is _negation_ by calling one of the `.Invert()` overloads. As you would expect, these methods return a constraint that represents the logical opposite of the one that was inverted. Some overloads of the `Invert()` method accept an error message and/or a name that will be assigned to the inverted constraint:

```csharp
    var value = int.Parse(Console.ReadLine());
    IErrorMessageBuilder errorMessage;

    var constraint = new IsEqualToConstraint<int>(10).Invert("{member} ({member.Value}) is not supposed to be equal to {constraint.Other}.");
    if (constraint.IsNotSatisfiedBy(value, out errorMessage))
    {
        Console.WriteLine(errorMessage.ToString());
    }
```

Note that you cannot change the error message or name of an inverted constraint once it has been created, because all `.Invert()` overloads return an instance of `IConstraint<TValue>` - not of `IConstraintWithErrorMessage<TValue>`. If you don't specify a custom name or error message to the `.Invert()` method, the returned constraint will use its default name or error message.

---
### Built-in Constraints
_TODO..._

---
### Implementing a custom Constraint
If you want to implement your own constraint it would, technically speaking, be sufficient to create a class that implements the `IConstraint<TValue>` interface. However, it is almost always better to just inherit from the abstract `Constraint<TValue>` class and fill in the blanks. Suppose, for example, you want to implement a constraint that checks whether or not a `Color` is equal to a predefined `Color` and you want to call this constraint the `IsColorConstraint`, then start by creating the `IsColorConstraint` class and let this class inherit from the generic `Constraint<TValue>` class as follows:

```csharp

    public sealed class IsColorConstraint : Constraint<Color>
    {
        
    }

```

Note that it is a good habit to make your constraints **sealed** and **immutable**. Assuming you want to be able to inject the color to check for into the constraint, add the following code to the class:

```csharp
        private readonly Color _color;

        public IsColorConstraint(Color color)
        {
            _color = color;
        }

        public Color Color
        {
            get { return _color; }
        } 
```

Make sure you expose the color that is passed to the constructor through a public property so that it can be used inside an error message, as demonstrated earlier, by specifying something like _{constraint.Color}_ in the string template.

You can now implement the constraint logic by overriding the `IsSatisfiedBy(Color value)` method:

```csharp
        public override bool IsSatisfiedBy(Color value)
        {
            return _color == value;
        }
```

If you were to implement a constraint where the value is a reference type, and a check on **null** makes no sense, feel free to throw an `ArgumentNullException` from the `IsSatisfiedBy(TValue)` method.

To complete the first version of your constraint, you must also override the `.WithName(Identifier)` and `.WithErrorMessage(StringTemplate)` methods. These methods should return a copy of your constraint, where the copy contains the new name or error message. You do this by adding two private _copy constructors_ to your class like so:

```csharp

        // Copy constructor for new error message.
        private IsColorConstraint(IsColorConstraint constraint, StringTemplate errorMessage)
            : base(constraint, errorMessage)
        {
            _color = constraint._color;
        }

        // Copy constructor for new name.
        private IsColorConstraint(IsColorConstraint constraint, Identifier name)
            : base(constraint, name)
        {
            _color = constraint._color;
        }

```

When implementing these constructors, make sure you call the base constructors and copy all parameters of your constraint. You can then implement the `.WithName(Identifier)` and `.WithErrorMessage(StringTemplate)` methods as follows:

```csharp
        
        public override IConstraintWithErrorMessage<Color> WithName(Identifier name)
        {
            return new IsColorConstraint(this, name);
        }

        public override IConstraintWithErrorMessage<Color> WithErrorMessage(StringTemplate errorMessage)
        {
            return new IsColorConstraint(this, errorMessage);
        }

```

Your constraint class should now compile. However, if someone would write and run the following code, and then enter 'Red' as a color, he or she would be confronted with default error message (_'Value (Red) is not valid.'_):

```csharp
    var value = Color.FromName(Console.ReadLine());
    IErrorMessageBuilder errorMessage;

    var constraint = new IsColorConstraint(Color.Yellow);
    if (constraint.IsNotSatisfiedBy(value, out errorMessage))
    {
        Console.WriteLine(errorMessage.ToString());
    }
```

If you implement a custom constraint, you may want to change the default error message that is shown when your constraint fails. You can do this by overriding the `ErrorMessageIfNotSpecified` property:

```csharp

        protected override StringTemplate ErrorMessageIfNotSpecified
        {
            get { return StringTemplate.Parse("{member} ({member.Value}) does not match the expected color '{constraint.Color}'."); }
        }

```

It is, of course, common to put custom error messages in resource files - the code above is just to illustrate the concept. Also note that a similar property exists to override the default name of a constraint.

The last thing you may want to consider is overriding the `.Invert(StringTemplate, Identifier)` method to control what instance is returned when client code inverts your constraint. By default, the framework wraps your constraint in another constraint instance that will just invert the logic of your constraint. The inverse constraint will use the error message and name provided to the `.Invert(StringTemplate, Identifier)` method (or the default values if not specified). Again, if you want, you can control these default values by supplying your own default values:

```csharp

        public override IConstraintWithErrorMessage<Color> Invert(StringTemplate errorMessage, Identifier name = null)
        {
            return new ConstraintInverter<Color>(this, "{member} ({member.Value}) should not match the color '{constraint.Color}'.")
                .WithErrorMessage(errorMessage)
                .WithName(name);
        }

```

The entire class, after tidying it up a bit, would then look something like this:

```csharp

    public sealed class IsColorConstraint : Constraint<Color>
    {
        private readonly Color _color;

        public IsColorConstraint(Color color)
        {
            _color = color;
        }
        
        private IsColorConstraint(IsColorConstraint constraint, StringTemplate errorMessage)
            : base(constraint, errorMessage)
        {
            _color = constraint._color;
        }
        
        private IsColorConstraint(IsColorConstraint constraint, Identifier name)
            : base(constraint, name)
        {
            _color = constraint._color;
        }

        public Color Color
        {
            get { return _color; }
        }

        #region [====== Name & ErrorMessage ======]

        protected override StringTemplate ErrorMessageIfNotSpecified
        {
            get { return StringTemplate.Parse(ErrorMessages.IsColorConstraint); }
        }

        public override IConstraintWithErrorMessage<Color> WithName(Identifier name)
        {
            return new IsColorConstraint(this, name);
        }

        public override IConstraintWithErrorMessage<Color> WithErrorMessage(StringTemplate errorMessage)
        {
            return new IsColorConstraint(this, errorMessage);
        }

        #endregion

        #region [====== Invert ======]

        public override IConstraintWithErrorMessage<Color> Invert(StringTemplate errorMessage, Identifier name = null)
        {
            return new ConstraintInverter<Color>(this, ErrorMessages.IsNotColorConstraint)
                .WithErrorMessage(errorMessage)
                .WithName(name);
        }

        #endregion

        #region [====== IsSatisfiedBy & IsNotSatisfiedBy ========]

        public override bool IsSatisfiedBy(Color value)
        {
            return _color == value;
        }

        #endregion 
    }

```

---
### Implementing inverse constraints
Another option you have is to implement custom constraints in _pairs_: one regular and one inverse constraint. In such scenario, both constraints will return an instance of each other when the `.Invert(StringTemplate, Identifier)` method is called. For some cases, this may feel like over-engineering it a bit, but it makes perfect sense when both constraints have a reason to exist in their own right. Recall from the previous paragraph that most built-in constraints come in pairs: `IsNullConstraint<T>` & `IsNotNullConstraint<T>`, `IsEqualToConstraint<T>` & `IsNotEqualToConstraint<T>` , etc. This means that if we create an instance of the `IsNullConstraint<T>` class and invert it, we will actually receive an instance of the `IsNotNullConstraint<T>` and vice versa.

Now if we were to take our `IsColorConstraint` class from the previous paragraph and also implement its inverse (`IsNotColorConstraint`), we could implement the `.Invert(StringTemplate, Identifier)` like this:

```csharp

        public override IConstraintWithErrorMessage<Color> Invert(StringTemplate errorMessage, Identifier name = null)
        {
            return new IsNotColorConstraint(Color).WithErrorMessage(errorMessage).WithName(name);
        }

```

This concludes part one on the implementation of the Specification Pattern by constraints. In [Part Two](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Pipes-and-Filters-Pattern) we discuss using constraints as _filters_ inside a **Pipes-and-Filters Pattern**.