### Overview

In [Part One](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Specification-Pattern) and [Two](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/The-Pipes-and-Filters-Pattern) we explained how the `Kingo.BuildingBlocks` framework implements the  **Specification Pattern** using constraints and how it implements a form of the **Pipes-and-Filters Pattern** using filter-constraints. In [Part Three](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Validating-with-Constraints--(Basics)) we applied these constraints to perform basic validation of a message and its members. On this page, we will dig deeper into message validation using the `MemberConstraintSet<T>` and `ConstraintValidator<T>` classes and cover some more advanced topics.

### Validating members of members
On the previous page, we already [briefly mentioned](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/Validating-with-Constraints--(Basics)#option-3---combining-option-1-and-2) the ability of applying constraints to the 'members of a member' by placing a constraint on the `.Length` property of a `string`-member:

```csharp

validator.VerifyThat(m => m.NumberAsString.Length).IsInRange(1, 5);

```

