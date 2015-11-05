### Overview

In [Part One](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints--(Part-One)) we introduced the _Specification Pattern_ and how this pattern is implemented through the `IConstraint<TValue>` interface and `Constraint<TValue>` class. The [Part Two](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints-(Part-Two)), we saw how you can use filter-constraints to create a constraint pipeline, where each constraint validates and transforms a value and then hands it to the next constraint. Filter-constraints all implement the `IConstraint<TValueIn, TValueOut>` interface and most inherit from the `Constraint<TValueIn, TValueOut>` base class.  In this part, we'll be using constraints to perform a form of **validation** or **verification** on members of a certain type.

### Messages and DTO's
In virtually all software environments, _messages_ play an important role in exchanging information between processes and applications. In .NET, messages are often modeled as classes with public fields or properties, also known as _Data Transfer Objects_. Because messages are often only transportation vehicles that don't actively check or protect their data, messages can be in a so-called **invalid state**, meaning the values they carry don't make sense regarding their purpose or meaning. For a more in-depth discussion on messages and their design, we refer to [this part of the framework](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Messages). What's important to know here is that because messages can be in an invalid state, they need to be **validated** at certain times. There are several ways to do this, but on this page, we'll focus on validating message with the `ConstraintValidator<T>`.

### The `ConstraintValidator<T>` class
The `ConstraintValidator<T>` class is a validator that implements the `IValidator<T>` interface:

```csharp

public interface IValidator<in T>
{
    ErrorInfo Validate(T instance);
}

```

It was already briefly mentioned in [the topic on messages](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Messages#the-constraintvalidatort-class) and how to validate them. On that page, we discussed the `MakeReservationCommand` class which represented a message that could be used to make online reservations at a diner:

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

We also explained how validation could be integrated into the message by overriding the `.CreateValidator()` method, returning a `IValidator<MakeReservationCommand>` that would implement the validation-logic for this message. We then briefly introduced the `ConstraintValidator<T>` class a means to implement this validation logic using a fluent syntax:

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

The example shown here demonstrates the basic purpose of the `ConstraintValidator<T>` class, namely to validate the values of messages or other DTO's quickly and elegantly using a fluent syntax.


