### Overview

### Messages - the only way to travel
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

### The need for validation
Unlike 'regular' objects in the Object-Oriented world - you know, the ones that **hide** and **protect** their data to remain in a valid state all the time - messages typically do not validate their data when it's assigned or updated. Their primary goal is to get this data from **A** to **B** - or at least to provide a means to do so - and not to worry about what that data actually is. As such, chances are that messages sometimes contain 'invalid data': values that make no sense regarding their purpose or meaning. In fact, most messages have default constructors and rely on the fact that its fields or properties will be set to valid values before it is sent or processed.

```csharp

// Creating or sending an 'invalid message' is perfectly possibly in most scenarios.
var command = new MakeReservationCommand(null, DateTimeOffset.MinValue, -3);

_reservationProxy.MakeReservation(command);

```

Since most messages can become 'invalid' at some point, it is common to check the validity of a message at certain points in your code. Of course, the primary place where a message should be validated is near the code where the message is being processed. This could be, for example, upon arrival of the message at a WCF-service or MVC-controller. Since validating messages is relatively cheap - performing simple checks on its values only - invalid messages _should be discarded as soon as possible_ so that as little computing resources as possible are spent on requests that will fail somewhere down the road anyway.

So what's the best way to implement or validate a message, then? Well, there's not really one single accepted solution for this, actually. In fact, implementing a message as demonstrated earlier is perfectly fine. When you want to add validation-logic to it, you can also implement it as you like. However, we wouldn't be reflecting on this if the `Kingo.BuildingBlocks` framework didn't provide an off-the-shelf solution for implementing messages and their validation. :-)

### The `IMessage` and `IMessage<TMessage>` interfaces
The framework contains two interfaces that you can implement to mark a type as a message in your application. The `IMessage` interface inherits from the `IValidateable` interface and thereby inherits the ability to _validate_ itself:

```csharp

public interface IValidateable
{
    ErrorInfo Validate(); 
}

public interface IMessage : IValidateable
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

Note that the non-generic `Message` class was not designed to be inheriting from directly, since its constructors are all internal.

### Message copying
The default implementation of the `Copy()` method of the `Message<TMessage>` class copies the message using the [DataConstractSerializer](https://msdn.microsoft.com/en-us/library/system.runtime.serialization.datacontractserializer(v=vs.110).aspx). This is because the `DataContractSerializer` is a reasonably fast serializer and now avoids the need the implement your own copy-logic for each and every message. This does require you, however, to mark your messages with the appropriate `[DataContract]` and `[DataMember]` attributes, and all relevant members must be serializable by the `DataContractSerializer`. This downside is perhaps somewhat mitigated by the fact that if you'll be using WCF to send and receive your messages - an educated guess when developing .NET-applications - then you would probably be defining your messages are DataContracts anyway.

```csharp

// By default, the `Message<TMessage>.Copy()` method creates a deep copy of the message for you.
var message = new MakeReservationCommand("John Doe", TomorrowAtSeven(), 4);
var copy = message.Copy();

```


