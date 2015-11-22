The `Identifier` class can be used to parse string literals that must conform to the naming specification of C# identifiers. Once created, `Identifier` instances are **immutable**. Their primary use is in safely passing around strings that are supposed to represent identifiers, such as names of [StringTemplate](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/StringTemplates) arguments, fields and properties.

---
### Basic Usage

```csharp
    var identifier = Identifier.Parse("someinstance");
```

---
### Use TryParse to avoid Exceptions

```csharp
    string unsafeInput = Console.ReadLine();
    Identifier identifier;

    if (Identifier.TryParse(unsafeInput, out identifier))
    {
        Console.WriteLine("You've supplied a valid identifier: " + identifier.ToString());
    }
    else
    {
        Console.WriteLine("Sorry, but '" + identifier.ToString() + "' is not a valid identifier...");
    }
```