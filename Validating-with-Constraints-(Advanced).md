---
### Overview
* [Validating members of members](#validating-members-of-members)
* [Supported Expressions](#supported-expressions)
* [Putting constraints on calculated values](#putting-constraints-on-calculated-values)
* [Apply entire constraint sets to child members](#apply-entire-constraint-sets-to-child-members)
* [Error Inheritance Levels](#error-inheritance-levels)
* [Implementing a custom `ErrorInfoBuilder`](#implementing-a-custom-errorinfobuilder)

In [Part One](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Specification-Pattern) and [Two](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Pipes-and-Filters-Pattern) we explained how the `Kingo.BuildingBlocks` framework implements the  **Specification Pattern** using constraints and how it implements a form of the **Pipes-and-Filters Pattern** using filter-constraints. In [Part Three](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Validating-with-Constraints--(Basics)) we applied these constraints to perform basic validation of a message and its members. On this page, we will dig deeper into message validation using the `MemberConstraintSet<T>` and `ConstraintValidator<T>` classes and cover some more advanced topics.

---
### Validating members of members
On the previous page, we already [briefly mentioned](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Validating-with-Constraints--(Basics)#option-3---combining-option-1-and-2) the ability to apply constraints to the 'members of a member' by placing a constraint on the `.Length` property of a `string`-member:

```csharp

validator.VerifyThat(m => m.NumberAsString.Length).IsInRange(1, 5);

```

If this constraint fails, when `NumberAsString` has a length of  **7**, for example, you will get the following error message:

_NumberAsString.Length (7) must be within the following range: [1, 5]._

Note that the validator emits the **fully qualified name** of the member, which makes it easy to track down which member or property was invalid. Interestingly enough, if `NumberAsString` is **null**, we don't get a `NullReferenceException`, but a decent error message:

_NumberAsString (\<null\>) must refer to an instance of an object._

So how did that happen? Well, that's because when you supply an `Expression` to the `VerifyThat<TValue>(Expression<Func<T, TValue>>)` overload, the `MemberConstraintSet<T>` class will analyze your expression and **break it down  to a chain of smaller constraints** if you are applying a constraint to a member of a member. In this case, it rewrites your expression internally as:

```csharp

validator.VerifyThat(m => m.NumberAsString, "NumberAsString").IsNotNull().And((m, x) => x.Length, "Length").IsInRange(1, 5);

```

In fact, the validator now actually stores two constraints: one for the `NumberAsString` member (is not null) and one for the `NumberAsString.Length` member (is in range of [1, 5]). This is why it is not necessary to add a null-check to parent-members manually.

If you want, you can descend down an arbitrary number of levels to apply constraints to members of members of members of...well, you get the point:

```csharp

// This expression...
validator.VerifyThat(m => m.ChildMessage.StringValue.Length).IsEqualTo(8);

// ... is interpreted as...
validator.VerifyThat(m => m.ChildMessage, "ChildMessage").IsNotNull()
    .And((m, x) => x.StringValue, "StringValue").IsNotNull()
    .And((m, x) => x.Length, "Length").IsEqualTo(8);

```

---
### Supported Expressions
As you can see from the previous examples, the expression analyzer deduces the names of each member from the expression so that it can reconstruct the fully qualified name of a member when its constraint fails. However, it can only do this if the supplied expression is of the form **m(.MemberExpression)**\*, where **MemberExpression** is a _public_ **field**, **property** or **index** expression. When you refer to a **field** or **property**, the name of the (child) member will be equal to that field or property. When you use an indexer, either on an array or any other type that has a default indexer declared on it, the name of the child member will reflect the index, such as **[0]** or **[KeyOne, KeyTwo]**:

```csharp

// Error Message: "ChildMember.Value must be equal to '10'."
validator.VerifyThat(m => m.ChildMember.Value).IsEqualTo(10);

// Error Message: "ChildMember[3] must be equal to '10'."
validator.VerifyThat(m => m.ChildMember[3]).IsEqualTo(10);

// Error Message: "ChildMember[One, Two] must be equal to '10'."
validator.VerifyThat(m => m.ChildMember["One", "Two"]).IsEqualTo(10);

```

If your expression doesn't conform to this style, the validator will throw an `ExpressionNotSupportedException` telling you which part of the expression is illegal. Note that you are free to use any sort of expression as an **index value**. This way, you could, for example, address the last element of an array, regardless of the exact length of that array if you don't know it up front:

```csharp

// If ChildMember.Length == 7, then error message is: "ChildMember[6] must be equal to '5'."
validator.VerifyThat(m => m.ChildMember[m.ChildMember.Length - 1]).IsEqualTo(5);

```

Moreover, indexers are broken down using the built-in `IConstraintMemberBuilder<T, TValue>.HasItem<TValue>()` method. This method checks whether or not the indexed object contains an item at the specified index, and if not, fails with the following error message:

_ChildMember (5 item(s)) contains no element at key or index [6]._

---
### Putting constraints on calculated values
It is also possible to put constraints on _calculated values_ by dynamically assigning a name to the calculated value:

```csharp

validator.VerifyThat(m => m.ToString(), "ToString").IsNotNullOrEmpty();

```

This is possible because the `VerifyThat<TValue>(Func<T, TValue>, string)` overload does not take an `Expression` but an ordinary `Func<T, TValue>` as its first parameter. It will then use the supplied name as the name of the member inside the error message. Although its probably not very common to use this type of validation, it can come in handy when you want to put a constraint on a message that does not expose the value you want to validate through a field, property or indexer and you don't have access to the source code of the message to add it _or_ it would be poor design to do so purely to validate its value.

---
### Apply entire constraint sets to child members
There are cases when a simple check on a member constraint doesn't fill your needs. Suppose, for example, you have a message with a collection of child messages...

```csharp

public sealed class EventCollection
{
    public readonly IReadOnlyList<object> Events;

    public EventCollection(IEnumerable<object> events)
    {
        Events = new List<object>(events);
    }
}

```

...and you have the following requirements...

* The list of the events must not be null and contain one element.
* The first event is an instance of type `AppointmentScheduledEvent`
    * This event's _AppointmentId_ is not an empty `Guid`.
    * This event's _OrganizerId_ equals a certain value.
    * This event's _PeopleInvited_ must contain a certain value. 

...then we could write that down as follows:

```csharp

var validator = new ConstraintValidator<EventCollection>();

validator.VerifyThat(m => m.Events.Count).IsEqualTo(1);
validator.VerifyThat(m => m.Events[0]).IsInstanceOf<AppointmentScheduledEvent>().And(eventValidator =>
{
    eventValidator.VerifyThat(@event => @event.AppointmentId).IsNotEmpty();
    eventValidator.VerifyThat(@event => @event.OrganizerId).IsEqualTo(ExpectedOrganizerId);
    eventValidator.VerifyThat(@event => @event.PeopleInvited).Satisfies(people => people.Any(id.Equals(ExpectedPersonId)));    
});

```

Whereas the first constraint immediately covers our first requirement (`Events` is not null and has exactly one item), the seconds constraint first checks whether or not that item is of the expected type and **then adds several child-constraints** to this event using the `And<TValue>(Action<IMemberConstraintSet<TValue>)` method. As you can see, this method effectively allows you to apply several constraints to the value that will be passed to it by the last outer constraint, in this case the `.InstanceOfFilter<AppointmentScheduledEvent>()` filter-constraint. Combining `And<TValue>(Action<IMemberConstraintSet<TValue>)` with filter-constraints is especially powerful because it allows you to easily declare multiple constraints on the converted value, like a casted value in this case.

Naturally, the nested constraints are only verified when the outer constraint passes; that is, if `Events[0]` is actually a type of `AppointmentScheduledEvent`, in this case. If a nested constraint fails, the name of the associated child member is reconstructed from top to bottom. So if the `AppointmentId` of the first event is not valid, you can expect the following error message:

_Events[0].AppointmentId (00000000-0000-0000-0000-000000000000) must not be empty._

Furthermore, adding nested constraints can also go down an arbitrary number of levels:

```csharp

validator.VerifyThat(m => m.XValue).IsInstanceOfType<X>().And(xValidator =>
{
    xValidator.VerifyThat(x => x.YValue).IsInstanceOfType<Y>().And(yValidator =>
    {
        yValidator.VerifyThat(y => y.ZValue).IsInstanceOfType<Z>().And(zValidator =>
        {
            // Error Message: XValue.YValue.ZValue.Value (59) must be equal to '100'.
            zValidator.VerifyThat(z => z.Value).IsEqualTo(100);
        });
    });
});

```

---
### Error Inheritance Levels
On the previous page we introduced and explained the role of the [`IErrorMessageReader` interface](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Validating-with-Constraints--(Basics)#the-ierrormessagereader-interface). This interface contains a couple of overloads that take an `ErrorInheritanceLevel` as a parameter, which we ignored deliberately earlier. When writing error messages of failed constraints to a reader, the `MemberConstraintSet<T>` uses this parameter to indicate whether or not the error message is directly associated to the specified member, of that the error message was _inherited_ from one of its child members. This makes sense when you realize that when a certain constraint fails, the `MemberConstraintSet<T>` class not only writes the error message to a reader for the member itself, but **also for all its parent members**.

To understand what's happening here, let's look back at validating the length of a simple `string` member:

```csharp

validator.VerifyThat(m => m.NumberAsString.Length).IsInRange(1, 5);

```

When the length of the string is invalid, the following calls are made to the `IErrorMessageReader`:

```csharp

reader.Add(errorMessage, "NumberAsString.Length", inheritanceLevel /* 0 */);
reader.Add(errorMessage, "NumberAsString",        inheritanceLevel /* 1 */);
reader.Add(errorMessage, "",                      inheritanceLevel /* 2 */);

```

Now, why should you want to add the same error message multiple times to the same reader like this? Well, the rationale behind this mechanism is that certain consumers of the error messages, such as those binding to the `IDataErrorInfo` interface, which is implemented by the returned `ErrorInfo` class, for example, only expect error messages to be returned for the direct child members of a message. In other words, when `NumberAsString.Length` is not valid, the resulting error message can only be picked up the by consumer if it's accessible under its parent `NumberAsString`:

```csharp

var validator = new ConstraintValidator<SomeMessage>();
validator.VerifyThat(m => m.NumberAsString.Length).IsInRange(1, 5);

IDataErrorInfo errorInfo = validator.Validate(message);
var error = errorInfo["NumberAsString"];
if (error != null)
{
    Console.WriteLine(error);
}

```

In fact, because the message itself is the ultimate parent of every member, it automatically inherits _all_ error messages of constraints that failed. This means that if validation for a certain message fails, the `ErrorInfo.Error` property will always return _some_ error message - either from a failed message constraint or inherited from one of its invalid children.

This, of course, raises the question of what happens when a parent _and_ one or more of its children are invalid, and multiple error messages are added to the reader for the same member. When building an `ErrorInfo` instance, the `ErrorInfoBuilder` used by the `ConstraintValidator<T>` (the builder that implements `IErrorMessageReader`), then by default selects the **first error message** with the **lowest inheritance** level for each member and uses that as the resulting error message. This means that if a parent inherits several error messages from its children (_inheritanceLevel > 0_), but also has a directly associated error message (_inheritanceLevel = 0_), it will output only its own error message. If it inherits multiple error messages from some children with the same inheritanceLevel, it simply selects the first one that was added to the reader.

---
### Implementing a custom `ErrorInfoBuilder`
You can change this behavior by creating a sub-class of the `ErrorInfoBuilder` class and overriding the `ConvertToSingleErrorMessage(SortedErrorMessageList)` method. This method takes a list of error messages for a certain member, sorted by inheritance level, and returns a single resulting error message that will be the resulting error message for that member. You could, for example, choose to concatenate all error messages instead of selecting the first one with the highest preference:

```csharp

public class ErrorMessageConcatenator : ErrorInfoBuilder
{
    public ErrorMessageConcatenator(IFormatProvider formatProvider)
        : base(formatProvider) { }

    protected override string ConvertToSingleErrorMessage(SortedErrorMessageList errorMessages)
    {
        return string.Join(Environment.NewLine, errorMessages.Select(errorMessage => errorMessage.Value);
    }
}

```

Then, in order to use this new concatenator, you must also create a sub-class of the `ConstraintValidator<T>` class and override its `CreateErrorInfoBuilder(IFormatProvider)` method to return an instance of your custom `ErrorInfoBuilder` class:

```csharp

public class CustomValidator<T> : ConstraintValidator<T>
{
    protected virtual ErrorInfoBuilder CreateErrorInfoBuilder(IFormatProvider formatProvider)
    {
        return new ErrorMessageConcatenator(formatProvider);
    }
}

```

This then finally concludes the four-part series on constraints, filters and validation.