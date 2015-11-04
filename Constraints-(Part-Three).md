### Overview

In [Part One](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints--(Part-One)) we introduced the _Specification Pattern_ and how this pattern is implemented through the `IConstraint<TValue>` interface and related types. The [Part Two](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints-(Part-Two)), we saw how you can use filter-constraints to create a constraint pipeline, where each constraint validates and transforms a value and then hands it to the next constraint, all on the the basis of the `IConstraint<TValueIn, TValueOut>` interface. In this part, we'll be using constraints to perform a form of **validation** or **verification** on members of a certain type.

### The `MemberConstraintSet<TMessage>` class
Thus far, the benefits of constraints as implemented in the `Kingo.BuildingBlocks` framework may have seemed to be limited. Although the integration of names and error messages into the Specification Pattern implementation makes it a bit more sophisticated and useful, the real return-of-investment comes from applying constraints to perform validation on the members of a specific _Data Transfer Object_ (DTO) or _message_.

At the boundaries of any typical application, and sometimes within an application, communication is done through _messaging_. Messages are, whatever their way or format of transport is, plain data-packets with a name and payload. In .NET, and particularly in WCF, messages are typically modeled as classes with public fields and/or properties, defining the name and shape of the message and its data. In contrast to 'real' objects, which hide and protect their data to remain in a valid state all the time, messages typically expose their data, allowing it to be changed at will, until the message is ready to be sent or processed.

```csharp

public sealed MakeReservationCommand
{
    public string ReservationId;
    public DateTimeOffset Time;
    public int NumberOfPeople;
}

```

