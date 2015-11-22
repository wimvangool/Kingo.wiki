---
### Overview

* [Messages and DTO's](#messages-and-dtos)
* [The `MemberConstraintSet<T>` class](#the-memberconstraintsett-class)
* [The `IErrorMessageReader` interface](#the-ierrormessagereader-interface)
* [The `ConstraintValidator<T>` class](#the-constraintvalidatort-class)
* [Using Extension Methods to add constraints](#using-extension-methods-to-add-constraints)
* [Adding multiple constraints to a single member](#adding-multiple-constraints-to-a-single-member)
    * [Option 1 - Call `VerifyThat()` multiple times](#option-1---call-verifythat-multiple-times)
    * [Option 2 - Chaining constraints](#option-2---chaining-constraints)
    * [Option 3 - Combining option 1 and 2](#option-3---combining-option-1-and-2)
    * [Option 4 - Create and add a composite constraint](#option-4---create-and-add-a-composite-constraint)    
    * [Option 5 - Create and apply a custom constraint](#option-5---create-and-apply-a-custom-constraint)

In [Part One](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Specification-Pattern) we introduced the _Specification Pattern_ and how this pattern is implemented through the `IConstraint<TValue>` interface and `Constraint<TValue>` class. In [Part Two](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Pipes-and-Filters-Pattern), we saw how you can use filter-constraints to create a _constraint pipeline_, where each filter-constraint validates and transforms a value and then hands it to the next constraint. These filter-constraints all implement the `IFilter<TValueIn, TValueOut>` interface and most inherit from the `Filter<TValueIn, TValueOut>` base class.  In this part, we'll be using constraints to **validate** on members of a certain type.

---
### Messages and DTO's
In virtually all software environments, _messages_ play an important role in exchanging information between processes and applications. In .NET, messages are often modeled as classes with public fields or properties, which are also known as _Data Transfer Objects_. Data Transfer Objects (DTO's) are objects that are merely meant to transport data from one place to another. In contrast to 'regular' objects in the Object-Oriented world, DTO's don't actively protect their data from corruption. Instead, they just allow any value to be assigned to their members, either through their constructor or through their properties:

```csharp

public sealed class MakeReservationCommand
{
    public readonly string ReservationId;
    public readonly int NumberOfPeople;
    public readonly DateTimeOffset Time;

    // DTO's typically just assign the values they are given without performing any checks on that data.
    public MakeReservationCommand(string reservationId, int numberOfPeople, DateTimeOffset time)
    {
        ReservationId = reservationId;
        NumberOfPeople = numberOfPeople;
        Time = time;
    }
}

```

The example above shows a typical implementation of a message (DTO). The constructor simply assigns the values that are provided to it and does not perform any argument-checks. This is by design, because messages are usually serialized to be transported over a wire and then deserialized at the receiver's side. When deserialized, it is not guaranteed that the constructor is called, so it would be unsafe to assume all values the message carries are valid after it has been received and instantiated. In other words: messages that are being serialized and deserialized before being processed are susceptible to carry invalid values, even when they are implemented as immutable objects where the constructors perform argument-checks. Hence, it is better to omit these checks altogether and just accept that messages can be in a so-called **invalid state**. _(For a more in-depth discussion on messages and their design, we refer to [this page](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Messages))_.

Of course, we do have to **validate** a message before we can actually start to _process_ it. Validation can be implemented in any way you like, but on this page we're going to implement it using the `ConstraintValidator<T>` class. This class implements the `IValidator<T>` interface and uses [constraints](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Specification-Pattern) and [filters](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Pipes-and-Filters-Pattern) to declare constraints on the members of a message, which are then checked when its `IValidate(T instance)` method is called. With validation-logic added, a message could look something like this:

```csharp

[DataContract]
public sealed class MakeReservationCommand : Message<MakeReservationCommand>
{
    [DataMember] public readonly string ReservationId;
    [DataMember] public readonly int NumberOfPeople;
    [DataMember] public readonly DateTimeOffset Time;

    // DTO's typically just assign the values they are given without performing any checks on that data.
    public MakeReservationCommand(string reservationId, int numberOfPeople, DateTimeOffset time)
    {
        ReservationId = reservationId;
        NumberOfPeople = numberOfPeople;
        Time = time;
    }

    protected override IValidator<MakeReservationCommand> CreateValidator()
    {
        var validator = new ConstraintValidator<MakeReservationCommand>();

        validator.VerifyThat(m => m.ReservationId).IsNotNullOrEmpty("{member} ({member.Value}) must be specified.");
        validator.VerifyThat(m => m.NumberOfPeople).IsGreaterThan(0, "{member} ({member.Value}) is not valid. A reservation must be made for at least one person.");

        return validator;
    }
}

```

Here you can see that we use the `ConstraintValidator<T>` class to add a constraint to the `ReservationId` and one to the `NumberOfPeople` members, along with some appropriate error messages. Also note that we have updated the `MakeReservationCommand` class to inherit from the `Message<TMessage>` base class ([discussed here](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Messages#the-validatortmessage-class)), which declares the virtual `CreateValidator<T>` method. The `Message<TMessage>` base class contains a `Validate()` method that will use the validator to validate itself and returns a instance of the `ErrorInfo` class containing all error messages for members that were not valid. The following code creates a new instance of a message, validates it and then prints any errors messages:

```csharp

var reservationId = Console.ReadLine();
var numberOfPeople = int.Parse(Console.ReadLine());
var time = Clock.Current.LocalDateAndTime().AddDays(1);

var message = new MakeReservationCommand(reservationId, numberOfPeople, time);
var errorInfo = message.Validate();
if (errorInfo.HasErrors)
{
    foreach (var memberError in errorInfo.MemberErrors)
    {
        Console.WriteLine("{0} is not valid: {1}.", memberError.Key, memberError.Value);
    }
}

```

These examples show only the basic usage of the `ConstraintValidator<T>` class. In the next few paragraphs we will provide more samples and explain how it all works in detail. It all starts with the `MemberConstraintSet<T>` class...

---
### The `MemberConstraintSet<T>` class
The `MemberConstraintSet<T>` class represents a set of constraints that have been specified for a specific type and its members. Its `.VerifyThatInstance()` method lets you specify a constraint for the whole type `T`, whereas the `.VerifyThat()` overloads lets you specify or add constraints for the members of `T`: 

```csharp

public class MemberConstraintSet<T> : IMemberConstraintSet<T>, IErrorMessageWriter<T>
{
    public IMemberConstraint<T, T> VerifyThatInstance() { }

    public IMemberConstraint<T, TValue> VerifyThat(Expression<Func<T, TValue>> fieldOrProperty) { }

    public IMemberConstraint<T, TValue> VerifyThat(Func<T, TValue> fieldOrProperty, string fieldOrPropertyName) { }

    public IMemberConstraint<T, TValue> VerifyThat(Func<T, TValue> fieldOrProperty, Identifier fieldOrPropertyName) { }
}

```

All these methods return an instance of type `IMemberConstraint<T, TValue>`, where `T` is the parent type and `TValue` is the type of the instance or member the constraint can be added for. The `IMemberConstraint<T, TValue>` specifies several overloads to add constraints to it. The basic ones are:

```csharp

public interface IMemberConstraint<T, TValue> : IMemberConstraint<T>
{
    IMemberConstraint<T, TValue> Satisfies(Func<TValue, bool> constraint, string errorMessage = null);

    IMemberConstraint<T, TValue> Satisfies(IConstraint<TValue> constraint);

    IMemberConstraint<T, TValue> Satisfies(Func<T, IConstraint<TValue>> constraintFactory);
}

```

Together they allow you to add constraints for a certain type and its members using an elegant, fluent syntax. Suppose, for example, we are implementing an online agenda and we want to be able schedule appointments with other people, then we _could_ define a `ScheduleAppointmentCommand` as follows:

```csharp

public sealed class ScheduleAppointmentCommand
{
    public readonly Guid OrganizerId;
    public readonly Guid[] PeopleInvited;
    public readonly DateTimeOffset StartTime;
    public readonly DateTimeOffset EndTime;

    public ScheduleAppointmentCommand(Guid organizerId, IEnumerable<Guid> peopleInvited, DateTimeOffset startTime, DateTimeOffset endTime)
    {
        OrganizerId = organizerId;
        PeopleInvited = peopleInvited.ToArray();
        StartTime = startTime;
        EndTime = endTime;
    }
}

```

This message defines _who_ scheduled the appointment (_OrganizerId_), _who_ is invited (_PeopleInvited_) and _when_ the appointment should be scheduled (_StartTime_ and _EndTime_). Now suppose we want to validate this message using constraints, then we could create a new instance of the `MemberConstraintSet<T>` class and add the constraints like this:

```csharp

var constraintSet = new MemberConstraintSet<ScheduleAppointmentCommand>();

constraintSet.VerifyThat(m => m.OrganizerId).Satisfies(new GuidIsNotEmptyConstraint());
constraintSet.VerifyThat(m => m.InvitedPeople).Satisfies(new CollectionIsNotNullOrEmptyConstraint<Guid[]>());
constraintSet.VerifyThatInstance().Satisfies(m => m.StartTime < m.EndTime, "Invalid period specified.");

```

In the sample above we the specify that the _OrganizerId_ must be a non-empty `Guid` by applying the (built-in) `GuidIsNotEmptyConstraint` to it. We also check whether or not the specified collection of invited people is not **null** and contains at least one person. Finally, we check whether the specified time interval is valid. We do this by applying a constraint to the message instead to one of its specific members. Although it would be possible to do the following...

```csharp

constraintSet.VerifyThat(m => m.StartTime).Satisfies(m => new IsSmallerThanConstraint<DateTimeOffset>(m.EndTime));

```

...it is usually better to put constraints on members only if these constraints are not dependent on other members of a message. After all, if **StartTime** is not smaller than **EndTime**, which one of the two is invalid? Both perhaps? Note that is not necessarily wrong to assign a constraint to one or both members if their validity is interrelated, it's just that those interrelated constraints typically fit better on the message that on either specific member. This is why we use the `VerifyThatInstance()` method for this constraint.

---
### The `IErrorMessageReader` interface
Now, suppose we want to check whether or not a specific instance of the `ScheduleAppointmentCommand` class is valid using the `MemberConstraintSet<T>` class, then we can call its `WriteErrorMessages(ScheduleAppointmentCommand, IErrorMessageReader)` method and provide an `IErrorMessageReader`-instance to collect all error messages produced by the constraints. In order to collect these error messages, the `IErrorMessageReader` interface contains the following methods:

```csharp

public interface IErrorMessageReader
{
    void Add(IErrorMessageBuilder errorMessageBuilder, string memberName);

    void Add(IErrorMessageBuilder errorMessageBuilder, string memberName, ErrorInheritanceLevel inheritanceLevel);

    void Add(string errorMessage, string memberName);

    void Add(string errorMessage, string memberName, ErrorInheritanceLevel inheritanceLevel);  
}

```

As the `MemberConstraintSet<ScheduleAppointmentCommand>` instance checks all constraints and collects all the error messages it writes them to the provided reader. Depending on the specific reader implementation, these error messages can then be used for further processing, such as printing them on a screen:

```csharp

private sealed class ErrorMessagePrinter : ErrorMessageReader
{
    public override void Add(string errorMessage, string memberName, ErrorInheritanceLevel inheritanceLevel)
    {
        Console.WriteLine(errorMessage);
    }
}

var startTime = Clock.Current.LocalDateAndTime();
var endTime = startTime.AddDays(-1);
var command = new ScheduleAppointmentCommand(Guid.Empty, Enumerable.Empty<Guid>(), startTime, endTime);

_constraintSet.WriteErrorMessages(command, new ErrorMessagePrinter());

```
 
If run inside a console application, the code above should print something like this in the console:

- _OrganizerId (00000000-0000-0000-0000-000000000000) must not be empty._
- _PeopleInvited must not be null and contain at least one element._

You may notice that we don't expect error message _'Invalid period specified'_ to be printed, even though we specified an invalid period on the message. The reason for this is that the `MemberConstraintSet<T>` class has been designed to **only check instance-constraints when all member-constraints pass**. This design was based on the general assumption that **instance constraints may be based on interdependent members** that should only be checked/executed when those members pass their own constraints. For example, if `StartTime` and `EndTime` were nullable but required nonetheless, then you may want to put a constraint on both `StartTime` and `EndTime` to check whether or not a value has been set. Only if those pass, a constraint to check `StartTime < EndTime` makes sense:

```csharp

validator.VerifyThat(m => m.StartTime).HasValue();
validator.VerifyThat(m => m.EndTime).HasValue();
validator.VerifyThatInstance().Satisfies(m => m.StartTime < m.EndTime);

``` 

Since the `MemberConstraintSet<T>` class is not smart enough to detect which members are used inside the instance constraints, it simply skips the instance constraints when a single member constraint has failed.

---
### The `ConstraintValidator<T>` class
The `ConstraintValidator<T>` class mentioned earlier is a sub-class of the `MemberConstraintSet<T>` class, thus inheriting all its features to dynamically add constraints for a type and its members. What it adds to this is an implementation of the `IValidator<T>` interface, so that a call to `Validate(T)` will capture all error messages and returns them as an `ErrorInfo` instance:

```csharp

var startTime = Clock.Current.LocalDateAndTime();
var endTime = startTime.AddDays(-1);
var command = new ScheduleAppointmentCommand(Guid.Empty, Enumerable.Empty<Guid>(), startTime, endTime);

var validator = new ConstraintValidator<ScheduleAppointmentCommand>();
validator.VerifyThat(m => m.OrganizerId).Satisfies(new GuidIsNotEmptyConstraint());
validator.VerifyThat(m => m.InvitedPeople).Satisfies(new CollectionIsNotNullOrEmptyConstraint<Guid[]>());
validator.VerifyThatInstance().Satisfies(m => m.StartTime < m.EndTime, "Invalid period specified.");

// "OrganizerId" -> "OrganizerId (00000000-0000-0000-0000-000000000000) must not be empty."
// "PeopleInvited" -> "PeopleInvited must not be null and contain at least one element."
ErrorInfo errorInfo = validator.Validate(command);

```

Internally, the `ConstraintValidator<T>` class uses the `ErrorInfoBuilder` class - which implements `IErrorMessageReader` - to build and return an instance of the `ErrorInfo` class.  The `ErrorInfo` class is basically just a read-only bag of error messages, where each error message can be accessed by the name of the associated member:

```csharp

var errorInfo = validator.Validate(someMessage);
string errorMessage;

if (errorInfo.MemberErrors.TryGetValue("OrganizerId", out errorMessage))
{
    Console.WriteLine(errorMessage);
}

```

Error messages that originate from failing **instance constraints** can be accessed directly through the `.Error` property:

```csharp

var errorInfo = validator.Validate(someMessage);

Console.WriteLine(errorInfo.Error);

```

Incidentally, you may be wondering how an error message such as _"{member} is not valid."_ of an instance constraint is formatted, since a message has no name in and of itself. In these cases, the name of the **message type** is used as the name of the member, resulting in an error message like _"ScheduleAppointmentCommand is not valid."_

---
### Using Extension Methods to add constraints
Although a statement like this...

```csharp

validator.VerifyThat(m => m.OrganizerId).Satisfies(new GuidIsNotEmptyConstraint());

```

...works perfectly to make sure _OrganizerId_ is not empty, readability of your code may suffer if you add a lot of constraints like this. For this reason, the framework comes with several extension methods for the `IMemberConstraintBuilder<T, TValue>` interface that allow you to apply all built-in constraints in a slightly more readable fashion:

```csharp

validator.VerifyThat(m => m.OrganizerId).IsNotEmpty();

```

Some of these extension methods are completely generic, such as for all the basic comparison constraints, whereas others are restricted to members of a specific type, such as `Guid` in the example above. Adding extension methods for your own constraints is easy, as you can deduce from the implementation of the `IsNotEmpty()` extension method:

```csharp

public static IMemberConstraintBuilder<T, Guid> IsNotEmpty<T>(this IMemberConstraintBuilder<T, Guid> member, string errorMessage = null)
{
    if (member == null)
    {
        throw new ArgumentNullException("member");
    }
    return member.Satisfies(new GuidIsNotEmptyConstraint().WithErrorMessage(errorMessage));
}  

```

Note that it's always a good idea to provide an optional parameter for a custom _errorMessage_, so that anyone can provide their own error messages if they like.

Now that we have covered the use of extension methods, we will stick to the use of extension methods in our examples, for it makes the code so much better to read.

---
### Adding multiple constraints to a single member
In some cases, checking the value of a member requires more than just a simple null-check or bounds-check. You may be want to check whether a value is equal to _either_ this _or_ that, or check that it is greater than this but _also_ smaller than that, etc. In these situations you have several options and we will discuss them here.

---
#### Option 1 - Call `VerifyThat()` multiple times
The simplest solution to add multiple constraints for a single member is to just call `validator.VerifyThat(m => m.Member)` multiple times for this member:

```csharp

validator.VerifyThat(m => m.Value).IsGreaterThan(0);
validator.VerifyThat(m => m.Value).IsSmallerThan(10);

```

When you do this, the validator will enforce all added constraints on the associated member, where the constraint that was added first is also checked first. Note that once a certain constraint for a certain member fails, the validator will not check any other constraints for that member.

#### Option 2 - Chaining constraints
An alternative to repeating `validator.VerifyThat(m => m.Value)` several times is to **chain** constraints:

```csharp

validator.VerifyThat(m => m.Value).IsGreaterThan(0).IsSmallerThan(10);

```

This code has the same effect as in the previous example, but saves you some lines of code and is arguably a bit easier to read. Chaining constraints like this is possible because each call to `IMemberConstraintBuilder<T, TValue>.Satisfies()` returns another instance of the `IMemberConstraintBuilder<T, TValue>` type, allowing you to add as much constraints as you like using what is called a **fluent API**.

Moreover, chaining constraints for a single member also allows you really put the **Pipes-and-Filters** pattern to use when a value must be checked in several steps, where each step may fail and produce its own error message:

```csharp

validator.VerifyThat(m => m.NumberAsString).IsNotNullOrEmpty().IsInt32().IsGreaterThan(0);

```

In this example, a string-member that actually represents a number is first checked to have a value at all. If so, the `IsInt32()` filter will check whether or not this value can be converted to an integer and parses it if it can. The integer value is then passed to the next constraint, which performs a bounds-check on this value. Not only does this result in a very elegant syntax, it also provides very specific error reporting capabilities, because each constraint or filter in the chain will supply its own error message if it fails.

#### Option 3 - Combining option 1 and 2
Although chaining constraints is great, the checks you can put into a constraint-pipeline are limited to the constraints that 'fit into' the pipeline. Suppose, for example, the `NumberAsString` member should not only be a number greater than **0**, but its length should also be within a certain range. We can check the length of a string as follows:

```csharp

validator.VerifyThat(m => m.NumberAsString.Length).IsInRange(1, 5);

```

Since the `.Length` property is of type `int`, we can then apply a range constraint to it. However, because we now lost the context of its parent, `NumberAsString`, we cannot add more constraints to it in the same pipeline. For this reason, we are forced to create a separate statement that adds the necessary constraints to the `NumberAsString` member:

```csharp

validator.VerifyThat(m => m.NumberAsString.Length).IsInRange(1, 5);
validator.VerifyThat(m => m.NumberAsString).IsInt32().IsGreaterThan(0);

```

Note that in the second statement we omitted the call to `.IsNullOrEmpty()`. The reason for this is that the previous constraint will already implicitly check for us whether or not the parent member of `.Length`, `NumberAsString`, is not null, and then of course check whether or not the length is in the range **[1, 5]**. This makes the `.IsNullOrEmpty()` call in the second statement redundant. If you want to know more about **adding constraints to members of members**, take a look at [the advanced section](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Validating-with-Constraints-(Advanced)#validating-members-of-members).

#### Option 4 - Create and add a composite constraint
For some scenario's, the built-in constraints and the way you can chain them just doesn't cut it. This is often the case when you want a value to satisfy _either_ this _or_ that constraint, because all previous options only allow you to _add_ constraints, implicitly combining them using a logical AND. For scenarios where you need OR, one option is to build a composite constraint [by OR-ing several smaller ones](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Specification-Pattern#combining-constraints-using-or) and then apply that constraint to a member. Suppose, for example, you want a value to be either **0** or **10**, then you can do the following:

```csharp

var isZero = new IsEqualToConstraint<int>(0).WithName("left");
var isTen = new IsEqualToConstraint<int>(10).WithName("right");
var isZeroOrTen = isZero.Or(isTen).WithErrorMessage("{member} ({member.Value}) must be equal to {left.Other} or {right.Other}.");

validator.VerifyThat(m => m.Value).Satisfies(isZeroOrTen);

```

Recall that in the case of OR-ing constraints it is always a good idea to rename the child constraints and supply a custom error message that refers to these child-constraints in order to get a decent error message out of the composite constraint when it fails.

Also note that you can put your composite constraint into your own extension method if you like...

```csharp

public static IMemberConstraintBuilder<T, int> IsZeroOrTen<T>(this IMemberConstraintBuilder<T, int> member)
{
    if (member == null)
    {
        throw new ArgumentNullException("member");
    }
    var isZero = new IsEqualToConstraint<int>(0).WithName("left");
    var isTen = new IsEqualToConstraint<int>(10).WithName("right");
    var isZeroOrTen = isZero.Or(isTen).WithErrorMessage("{member} ({member.Value}) must be equal to {left.Other} or {right.Other}.");

    return validator.VerifyThat(m => m.Value).Satisfies(isZeroOrTen);
}

```

...and then add it to a member like this...

```csharp

validator.VerifyThat(m => m.Value).IsZeroOrTen();

```

...which can be convenient if you want to apply the `.IsZeroOrTen()` constraint on multiple occasions without repeating the logic to create the underlying composite constraint multiple times.

Of course, combining constraints like this to create a more sophisticated composite constraint is not limited to OR-ing constraints. You can combine constraints using AND-, OR- and NOT-operators, as we discussed on the page about the [Specification Pattern](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Specification-Pattern).

#### Option 5 - Create and apply a custom constraint
If you really need some custom logic in your constraint, the last option you have is to create your own custom constraint and then apply it to a member. Suppose you have a string-member that should represent the name of a known system `Color` and you want to add a constraint for that on your message. You could then implement your own `IsColorConstraint` class - [as we discuss here](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Pipes-and-Filters-Pattern#implementing-a-custom-filter-constraint) - and then add it as usual:

```csharp

validator.VerifyThat(m => m.ColorAsString).Satisfies(new IsColorConstraint());

```

Needless to say, custom constraints can also be wrapped inside an extension method to enable you to do the following:

```csharp

validator.VerifyThat(m => m.ColorAsString).IsValidColor();

```

This concludes the basics of applying constraints to members of a message using the `MemberConstraintSet<T>` and `ConstraintValidator<T>` classes. On the [next page](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Validating-with-Constraints-(Advanced)), we will look at some advanced features of these classes and all related types.