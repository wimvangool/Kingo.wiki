### Overview

In [Part One](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints--(Part-One)) we introduced the _Specification Pattern_ and how this pattern is implemented through the `IConstraint<TValue>` interface and `Constraint<TValue>` class. The [Part Two](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Constraints-(Part-Two)), we saw how you can use filter-constraints to create a constraint pipeline, where each constraint validates and transforms a value and then hands it to the next constraint. Filter-constraints all implement the `IConstraint<TValueIn, TValueOut>` interface and most inherit from the `Constraint<TValueIn, TValueOut>` base class.  In this part, we'll be using constraints to **validate** on members of a certain type.

### Messages and DTO's
In virtually all software environments, _messages_ play an important role in exchanging information between processes and applications. In .NET, messages are often modeled as classes with public fields or properties, also known as _Data Transfer Objects_. Because messages are often only transportation vehicles that don't actively check or protect their data, messages can be in a so-called **invalid state**, meaning the values they carry don't make sense regarding their purpose or meaning. For a more in-depth discussion on messages and their design, we refer to [this part of the framework](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Messages). What's important to know here is that because messages can be in an invalid state, they need to be **validated** at certain times. There are several ways to do this, but on this page, we'll focus on validating messages with the `ConstraintValidator<T>`, which is bases on the generic `MemberConstraintSet<T>` class.

### The `MemberConstraintSet<T>` class
The `MemberConstraintSet<T>` class represents a set of constraints that have been specified for a specific type and its members. Its `.VerifyThatInstance()` method lets you specify a constraint for the whole type `T`, whereas the `.VerifyThat()` overloads lets you specify or add constraints for specified members of `T`: 

```csharp

public class MemberConstraintSet<T> : IMemberConstraintSet<T>, IErrorMessageWriter<T>
{
    public IMemberConstraint<T, T> VerifyThatInstance() { }

    public IMemberConstraint<T, TValue> VerifyThat(Expression<Func<T, TValue>> fieldOrPropertyExpression) { }

    public IMemberConstraint<T, TValue> VerifyThat(Func<T, TValue> fieldOrProperty, Identifier name) { }
}

```

All these methods return an instance of type `IMemberConstraint<T, TValue>`, where `T` is the parent type and `TValue` is the type of the instance or member the constraint can be added for. Furthermore, the `IMemberConstraint<T, TValue>` specifies several overloads to add constraints to it. The basic ones are:

```csharp

public interface IMemberConstraint<T, TValue> : IMemberConstraint<T>
{
    IMemberConstraint<T, TValue> Satisfies(Func<TValue, bool> constraint);

    IMemberConstraint<T, TValue> Satisfies(IConstraint<TValue> constraint);

    IMemberConstraint<T, TValue> Satisfies(Func<T, IConstraint<TValue>> constraintFactory);
}

```

Together they allow you to add constraints for a certain type and its members using an elegant, fluent syntax. Suppose, for example, we are implementing an online agenda and we want to be able schedule appointments with other people, then we _could_ define a `ScheduleAppointmentCommand` as follows:

```csharp

public sealed class ScheduleAppointmentCommand
{
    public readonly Guid OrganizerId;
    public readonly List<Guid> PeopleInvited;
    public readonly DateTimeOffset StartTime;
    public readonly DateTimeOffset EndTime;

    public ScheduleAppointmentCommand(Guid organizerId, IEnumerable<Guid> peopleInvited, DateTimeOffset startTime, DateTimeOffset endTime)
    {
        OrganizerId = organizerId;
        PeopleInvited = new List<Guid>(peopleInvited);
        StartTime = startTime;
        EndTime = endTime;
    }
}

```

This message defines _who_ scheduled the appointment (_OrganizerId_), _who_ is invited (_PeopleInvited_) and _when_ the appointment should be scheduled (_StartTime_ and _EndTime_). Now suppose we want to validate this message using constraints, then we could create a new instance of the `MemberConstraintSet<T>` class and add the constraints like this:

```csharp

var constraintSet = new MemberConstraintSet<ScheduleAppointmentCommand>();

constraintSet.VerifyThatInstance().Satisfies(m => m.StartTime < m.EndTime);
constraintSet.VerifyThat(m => m.OrganizerId).Satisfies(new GuidIsNotEmptyConstraint());
constraintSet.VerifyThat(m => m.InvitedPeople).Satisfies(new CollectionIsNotNullOrEmptyConstraint<Guid>());

```

In the sample above we the specify that the _OrganizerId_ must be a non-empty `Guid` by applying the (built-in) `GuidIsNotEmptyConstraint` to it. We also check whether or not the specified collection of invited people is not **null** and contains at least one person. Note that in order to apply the `CollectionIsNotNullOrEmptyConstraint<Guid>` we first have to cast the `List<Guid>` member to a member of type `ICollection<Guid>`, since we
 
