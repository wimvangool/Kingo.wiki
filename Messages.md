---
### Overview

* [Messages - _the only way to travel_](#messages---the-only-way-to-travel)
* [The `IMessage` and `IMessage<TMessage>` interfaces](#the-imessage-and-imessagetmessage-interfaces)
* [The `Message` and `Message<TMessage>` classes](#the-message-and-messagetmessage-classes)
* [Copying a message](#copying-a-message)
* [Validating a message](#validating-a-message)
* [The `Validator<T>` class](#the-validatortmessage-class)
* [The `ConstraintValidator<T>` class](#the-constraintvalidatort-class)
* [Implementing a custom validator](#implementing-a-custom-validator)

---
### Messages - _the only way to travel_
At the boundaries of any typical application, and sometimes within an application, communication is done through _messaging_. When I press a button on a screen, the user interface sends a message to a piece of code that will handle that request, like saving a file or sending my credentials to a domain controller to log me in. When I use a website to make a diner reservation, a message is sent to the webserver that will validate and confirm my reservation. As a result, that server may sent a message in the form of an e-mail to me with a written confirmation so that I don't loose my reservation details when I close my browser afterwards. In other words, messages are everywhere and are key to inter-process communication.

Technically speaking, all messages are just plain data-packets with a **name** and a **payload**. In .NET, and particularly in **WCF**, messages are typically modeled as classes with public fields and/or properties, also known as _Data Transfer Objects_ or _DTO's_. Suppose, for example, we were to build that diner reservation system and wanted to implement the feature of making an online reservation. Central to this Use Case is the `MakeReservationCommand` class, which represents the request of a user wanting to make a reservation:

```csharp

public sealed class MakeReservationCommand
{
    public readonly string ReservationId;
    public readonly DateTimeOffset Time;
    public readonly int NumberOfPeople;

    public MakeReservationCommand(string reservationId, DateTimeOffset time, int numberOfPeople)
    {
        ReservationId = reservationId;
        Time = time;
        NumberOfPeople = numberOfPeople;
    }
}

```

The `MakeReservationCommand` class needs to define all information that is required to complete and confirm a reservation for a customer. What that information is depends on the business context, of course. In this case it would be enough to know _when_ our guests will arrive (_Time_), _how many_ will stay for diner (_NumberOfPeople_) and under what name the reservation was made (_ReservationId_).

Unlike 'regular' objects in the Object-Oriented world - you know, the ones that **hide** and **protect** their data to remain in a valid state all the time - messages typically do not validate their data when it's assigned or updated. Their primary goal is to get this data from **A** to **B** - or at least to provide a means to do so - and not to worry about what that data actually is. As such, chances are that messages sometimes contain **invalid data**: values that make no sense regarding their purpose or meaning.
```csharp

// Creating or sending an 'invalid message' is perfectly possibly in most scenarios.
var command = new MakeReservationCommand(null, DateTimeOffset.MinValue, -3);

_reservationProxy.MakeReservation(command);

```

Since most messages can become 'invalid' at some point, it is common to check the validity of a message at certain points in your code. The primary place where a message should be validated is near the code where the message is being processed - similar to an argument-check for a method. This could be, for example, upon arrival of the message at a WCF-service or MVC-controller. Since validating messages is relatively cheap - performing simple checks on its values only - invalid messages _should be discarded as soon as possible_ so that as little computing resources as possible are spent on requests that will fail somewhere down the road anyway.

---
### The `IMessage` and `IMessage<TMessage>` interfaces
Of course, you can implement message classes anyway you like. In fact, implementing the `MakeReservationCommand` class described earlier would be perfectly fine the way it is. However, if you want to add some extra functionality on your messages, such as validation-logic or copy behavior, then the `Kingo.BuildingBlocks` framework offers some help.

For starters, the framework contains two interfaces that you can implement to mark a type as a message in your application. The `IMessage` interface inherits from the `IValidateable` interface and thereby inherits the ability to _validate_ itself:

```csharp

public interface IValidateable
{
    ErrorInfo Validate(); 
}

public interface IMessage : IValidateable, ICloneable
{
    IMessage Copy();
}

```

As you can see, the `Validate()` method of the `IValidateable` interface returns an instance of the `ErrorInfo` class. If any validation errors are detected, this instance will carry the errors messages associated with these errors. It also implements `IDataErrorInfo` so that it can easily be used to show error messages on a screen in WPF applications. If no errors are detected, implying the message is considered valid, the `ErrorInfo` instance will be empty (`ErrorInfo.HasErrors` will be **false**).

The `IMessage` interface adds to this the ability to create a **deep copy** of a message. Being able to create a copy of a message can be useful, especially when messages are being logged and processed by different threads at the same time.

The `IMessage<TMessage>` interface is another extension to this hierarchy. It doesn't add new functionality, but provides type safety for the `Copy()` method by overloading it as follows:

```csharp

public interface IMessage<TMessage> : IMessage where TMessage : IMessage<TMessage>
{
    new TMessage Copy();
}

```

The `IMessage<TMessage>` uses the same design as, for example, the `IEquatable<T>` interface: whenever you implement it, you must supply the type implementing in for the generic type parameter `TMessage`, like so:

```csharp

public sealed MakeReservationCommand : IMessage<MakeReservationCommand>
{
}

```

---
### The `Message` and `Message<TMessage>` classes
Naturally, the framework also provides default implementations of these interfaces in the form of the abstract base classes `Message` and `Message<TMessage>` where the latter is a sub-class of the former. Needless to say, the `Message` class implements the `IMessage` interface and the `Message<TMessage>` class implements the `IMessage<TMessage>` interface. The easiest way to implement a custom message is to inherit from the abstract `Message<TMessage>` class instead of implementing `IMessage<TMessage>` directly, because the base classes already provide default implementations for both the `Validate()` and the `Copy()` methods for you:

```csharp

[DataContract]
public sealed class MakeReservationCommand : Message<MakeReservationCommand>
{    
    [DataMember] public readonly string ReservationId;
    [DataMember] public readonly DateTimeOffset Time;
    [DataMember] public readonly int NumberOfPeople;

    public MakeReservationCommand(string reservationId, DateTimeOffset time, int numberOfPeople)
    {
        ReservationId = reservationId;
        Time = time;
        NumberOfPeople = numberOfPeople;
    }
}

```

Another bonus from inheriting from the `Message<TMessage>` base class is that it (indirectly) implements the [IExtensibleDataObject](https://msdn.microsoft.com/en-us/library/system.runtime.serialization.iextensibledataobject(v=vs.110).aspx) interface from WCF, so that extra data that comes in and is not used to deserialize the values of your message is not lost in the process. Also note that the non-generic `Message` class was not designed to be inherited from directly, since its constructors are all internal.

---
### Copying a message
The default implementation of the `Copy()` method of the `Message<TMessage>` class copies the message using the [DataContractSerializer](https://msdn.microsoft.com/en-us/library/system.runtime.serialization.datacontractserializer(v=vs.110).aspx). This is because the `DataContractSerializer` is a reasonably fast serializer and it is capable of creating deep copies of a message without much configuration or programming hassle. This does require you, however, to mark your messages with the appropriate `[DataContract]` and `[DataMember]` attributes, and all relevant members must be serializable by the `DataContractSerializer`, as shown in the previous example.

```csharp

// By default, the `Message<TMessage>.Copy()` method creates a deep copy of the message for you.
var message = new MakeReservationCommand("John Doe", TomorrowAtSeven(), 4);
var copy = message.Copy();

```

Of course, if you want to use a different serializer or provide any other custom implementation, just override and implement the `Copy()` method any way you like. If performance is key, the most straightforward way is to copy your messages through a **copy constructor**:

```csharp

[DataContract]
public sealed class MakeReservationCommand : Message<MakeReservationCommand>
{    
    [DataMember] public readonly string ReservationId;
    [DataMember] public readonly DateTimeOffset Time;
    [DataMember] public readonly int NumberOfPeople;

    public MakeReservationCommand(string reservationId, DateTimeOffset time, int numberOfPeople)
    {
        ReservationId = reservationId;
        Time = time;
        NumberOfPeople = numberOfPeople;
    }

    private MakeReservationCommand(MakeReservationCommand message)
        : base(message)
    {
        ReservationId = message.ReservationId;
        Time = message.Time;
        NumberOfPeople = message.NumberOfPeople;
    }

    public override MakeReservationCommand Copy()
    {
        return new MakeReservationCommand(this);
    }
}

```

If you pick this option, make sure you call the base constructor, or the extension data stored in your message is lost in the copy process.

---
### Validating a message
In contrast to the `Copy()` method, which provides a fully functional default implementation, the base implementation of the `Message<TValue>.Validate()` method does nothing. That is, it simply returns an empty `ErrorInfo` object, signaling that the message is valid. If you want to implement validation on your message, you don't override the `Validate()` method directly, but override the `CreateValidator<TMessage>` instead:

```csharp

[DataContract]
public sealed class MakeReservationCommand : Message<MakeReservationCommand>
{    
    [DataMember] public readonly string ReservationId;
    [DataMember] public readonly DateTimeOffset Time;
    [DataMember] public readonly int NumberOfPeople;

    public MakeReservationCommand(string reservationId, DateTimeOffset time, int numberOfPeople)
    {
        ReservationId = reservationId;
        Time = time;
        NumberOfPeople = numberOfPeople;
    }

    protected override IValidator<MakeReservationCommand> CreateValidator()
    {
        // Create and return a custom validator here...
    }
}

```

The `CreateValidator()` method returns an instance of `IValidator<TMessage>`. The `IValidator<TMessage>` interface contains only one method, `Validate(TMessage)`, that returns an instance of the `ErrorInfo` class. The `Message<TMessage>.Validate()` method uses this validator to validate a _copy_ of your message as follows:

```csharp

public abstract class Message<TMessage> : Message, IMessage<TMessage> where TMessage : Message<TMessage>
{
    #region [====== Validation ======]
        
    public override ErrorInfo Validate()
    {
        var validator = CreateValidator();
        if (validator == null)
        {
            return ErrorInfo.Empty;
        }
        return validator.Validate(Copy());
    }
        
    protected virtual IValidator<TMessage> CreateValidator()
    {
        return null;
    }

    #endregion
}

```

This design makes it possible to apply different validation-strategies by using and/or implementing different types of validators. As you can see, though, the default implementation of the `CreateValidator()` method simply returns **null**, which means no validation is required or implemented. If you do want to add validation-logic to your message, you can use one of the built-in validators or implement your own.

---
### The `Validator<TMessage>` class
Since version 3.5, the .NET Framework ships with the abstract `ValidationAttribute` class that can be used to validate members of a class in a declarative fashion. Built-in are a few basic attributes that can be used to declare that a member is _required_ or that it's value must be compared to another property of the class. We could decorate our `MakeReservationCommand` class, for example, as follows:

```csharp

[DataContract]
public sealed class MakeReservationCommand : Message<MakeReservationCommand>
{    
    [DataMember]
    [Required]
    public readonly string ReservationId;

    [DataMember]
    public readonly DateTimeOffset Time;

    [DataMember]
    [Range(1, int.MaxValue)]
    public readonly int NumberOfPeople;

    public MakeReservationCommand(string reservationId, DateTimeOffset time, int numberOfPeople)
    {
        ReservationId = reservationId;
        Time = time;
        NumberOfPeople = numberOfPeople;
    }

    protected override IValidator<MakeReservationCommand> CreateValidator()
    {
        return new Validator<MakeReservationCommand>();
    }
}

```

Here, we have used the `RequiredAttribute` on the _ReferenceId_ member to define that it must have a value. In addition, we have used the `RangeAttribute` on the _NumberOfPeople_ field to ensure its value is greater than or equal to **1**. To actually enforce these constraints you can use the `Validator<T>` class. Basically, the `Validator<T>` class uses all necessary components from the `System.ComponentModel.DataAnnotations` namespace to validate your message. Any error messages generated by the `ValidationAttributes` are then collected and returned in the form of an `ErrorInfo` instance.

If you want more control over this type of validation, the `Validator<T>` class also accepts a delegate in its constructor which it will use to create a custom [ValidationContext](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.validationcontext(v=vs.110).aspx). If you want to know more about how you can validate messages using `ValidationAttributes`, we refer to the documentation on MSDN.

---
### The `ConstraintValidator<T>` class
One advantage of using `ValidationAttributes` to validate the members of a class is that it easy to implement for simple validation. Another advantage is that many people may be familiar with this type of validation because its part of the .NET Framework and has been around for a while. However, for advanced scenario's, such as comparing members with each other or when validation-logic becomes less than trivial, working with validation attributes  is not ideal, because attributes cannot refer to members directly but work with strings and reflection.

For this reason, the `Kingo.BuildingBlocks` framework also ships with the `ConstraintValidator<T>` class. The `ConstraintValidator<T>` uses _constraints_ to validate the members of a class and can be used as follows:

```csharp

[DataContract]
public sealed class MakeReservationCommand : Message<MakeReservationCommand>
{    
    [DataMember] public readonly string ReservationId;
    [DataMember] public readonly DateTimeOffset Time;
    [DataMember] public readonly int NumberOfPeople;

    public MakeReservationCommand(string reservationId, DateTimeOffset time, int numberOfPeople)
    {
        ReservationId = reservationId;
        Time = time;
        NumberOfPeople = numberOfPeople;
    }

    protected override IValidator<MakeReservationCommand> CreateValidator()
    {
        var validator = new ConstraintValidator<MakeReservationCommand>();

        validator.VerifyThat(m => m.ReservationId).IsNotNullOrEmpty();
        validator.VerifyThat(m => m.NumberOfPeople).IsGreaterThanOrEqualTo(1);

        return validator;
    }
}

```

As you can see, the `ConstraintValidator<T>` class allows you to easily add (validation) constraints to (members of) your message while allowing you to write very concise and readable code. It also avoids reflection and offers type-safety in the sense that some constraints can only be added to members of a certain type. Moreover, a general advantage of using delegates to refer to members of a class is that you get compile-time safety - something `ValidationAttributes` cannot offer.

If you must add multiple constraints to a single member, just add them one after the other:

```csharp

    protected override IValidator<MakeReservationCommand> CreateValidator()
    {
        var validator = new ConstraintValidator<MakeReservationCommand>();

        validator.VerifyThat(m => m.ReservationId).IsNotNullOrEmpty();
        validator.VerifyThat(m => m.ReservationId).Length().IsInRange(5, 20);        
        validator.VerifyThat(m => m.NumberOfPeople).IsGreaterThanOrEqualTo(1);

        return validator;
    }

```

_Or_, you can chain them using a [Fluent Interface](https://en.wikipedia.org/wiki/Fluent_interface):

```csharp

    protected override IValidator<MakeReservationCommand> CreateValidator()
    {
        var validator = new ConstraintValidator<MakeReservationCommand>();

        validator.VerifyThat(m => m.ReservationId).IsNotNullOrEmpty().Length().IsInRange(5, 20);        
        validator.VerifyThat(m => m.NumberOfPeople).IsGreaterThanOrEqualTo(1);

        return validator;
    }

```

Of course, you can also specify custom error messages. The error messages you supply will be parsed as a  [StringTemplate](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/StringTemplates), which enables you to refer to the **member** that is being validated or the **constraint** that performs the validation:

```csharp

    protected override IValidator<MakeReservationCommand> CreateValidator()
    {
        var validator = new ConstraintValidator<MakeReservationCommand>();

        validator.VerifyThat(m => m.ReservationId).IsNotNullOrEmpty("{member.FullName} ({member.Value}) is required but was not specified.");        
        validator.VerifyThat(m => m.NumberOfPeople).IsGreaterThanOrEqualTo(1, "A reservation is only valid for at least {constraint.Other} person.");

        return validator;
    }

```

If you want to know more about the `ConstraintValidator<T>` class or what features it offers, we refer to [Part Three](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints-(Part-Three)) on the topic of Constraints. If you haven't already done so, we advise you to first skim through parts [One](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints--(Part-One)) and [Two](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints-(Part-Two)) to understand on what fundaments the `ConstraintValidator<T>` is built.

---
### Implementing a custom validator
For those that require very specific control over validation or just like to code a lot, there is also the option of implementing a custom validator. All you need to do is to create a new class and implement the `IValidator<T>` interface. You can either implement a **generic validator** - like the `Validator<T>` and `ConstraintValidator<T>` - so that it can be re-used, or implement it for a **specific type**. The latter option might be a viable option if you have very specific needs and just want to code everything by hand for that specific message:

```csharp

internal sealed class MakeReservationCommandValidator : IValidator<MakeReservationCommand>
{
    public ErrorInfo Validate(MakeReservationCommand instance)
    {
        if (instance == null)
        {
            throw new ArgumentNullException("instance");
        }
        var builder = new ErrorInfoBuilder();

        ValidateReservationId(builder, instance.ReservationId);
        ValidateNumberOfPeople(builder, instance.NumberOfPeople);

        return builder.BuildErrorInfo();
    }

    private void ValidateReservationId(ErrorInfoBuilder builder, string reservationId)
    {
        if (string.IsNullOrEmpty(reservationId))
        {
            builder.Add("ReservationId is required but was not specified.", "ReservationId");
        }
    }

    private void ValidateNumberOfPeople(ErrorInfoBuilder builder, int numberOfPeople)
    {
        if (numberOfPeople < 1)
        {
            builder.Add("A reservation is only valid for at least one person.", "NumberOfPeople");
        }
    }
}

```

The example above shows how you can use the `ErrorInfoBuilder` class to collect error messages for each member and then call `.BuildErrorInfo()` to create and return an instance of the `ErrorInfo` class. You can add as many error messages for each member as you like, but once you call `.BuildErrorInfo()`, the builder will, by default, only select the first error message that was added for each member, because the `ErrorInfo` class only allows one error message per member and only one error message for the whole instance.

If you want to change this behavior, you can create a sub-class of the `ErrorInfoBuilder` class and override its `.ConvertToSingleErrorMessage(IList<string>)` method:

```csharp

public sealed ConcatenatingErrorInfoBuilder : ErrorInfoBuilder
{
    protected override string ConvertToSingleErrorMessage(IList<string> errorMessages)
    {
        return string.Join(Environment.NewLine, errorMessages);
    }
}

```

Another thing to note is that all `.Add()` overloads take the name of the member as an argument. If you want to add an error message for the whole instance, just supply **null** as a member name.

As a final remark, whether or not you decide to use the `ErrorInfoBuilder`, **never** return **null** from the `Validate(T)` method. If no validation errors were detected, always return `ErrorInfo.Empty`.