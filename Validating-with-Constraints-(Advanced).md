### Overview

In [Part One](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Specification-Pattern) and [Two](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Pipes-and-Filters-Pattern) we explained how the `Kingo.BuildingBlocks` framework implements the  **Specification Pattern** using constraints and how it implements a form of the **Pipes-and-Filters Pattern** using filter-constraints. In [Part Three](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Validating-with-Constraints--(Basics)) we applied these constraints to perform basic validation of a message and its members. On this page, we will dig deeper into message validation using the `MemberConstraintSet<T>` and `ConstraintValidator<T>` classes and cover some more advanced topics.

### Validating members of members
On the previous page, we already [briefly mentioned](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Validating-with-Constraints--(Basics)#option-3---combining-option-1-and-2) the ability of applying constraints to the 'members of a member' by placing a constraint on the `.Length` property of a `string`-member:

```csharp

validator.VerifyThat(m => m.NumberAsString.Length).IsInRange(1, 5);

```

If this constraint fails, - `NumberAsString` has a length of  **7**, for example - you will get the following error message:

_NumberAsString.Length (7) must be within the following range: [1, 5]._

Note that the validator emits the **fully qualified name** of the member, which makes it easy to track down which member or property was invalid. Interestingly enough, if `NumberAsString` is **null**, we don't get a `NullReferenceException`, but a decent error message:

_NumberAsString (\<null\>) must refer to an instance of an object._

So how did that happen? Well, that's because when you supply an `Expression` to the `VerifyThat<T, TValue>(Expression<Func<T, TValue>>)` overload, the `MemberConstraintSet<T>` class will analyze your expression and **break it down  to a chain of smaller constraints** if you are applying a constraint to a member of a member. In this case, it rewrites you expression internally as:

```csharp

validator.VerifyThat(m => m.NumberAsString).IsNotNull().And((m, x) => x.Length).IsInRange(1, 5);

```