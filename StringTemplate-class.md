# The StringTemplate class
The `StringTemplate` class extents the .NET Framework's standard support for formatting strings by allowing named arguments to be included in the format string. In addition, placeholders can be used to access public fields or properties of the argument instance. The name of each argument used in the format string must be a valid C# identifier, or the `StringTemplate` class will not accept the format string.

`StringTemplate` instances are **immutable** (like regular `strings`) and are created by parsing a (format) string through one of the `Parse`-methods. The placeholders in the string can then be replaced by using one of the `Format` overloads. The `Format`-methods replace all matching placeholders and then return a new `StringTemplate` instance. Any placeholders that were not matched by the arguments provided will remain present in the returned instance, so that a full format can be carried out with several (chained) calls to the `Format` methods. When you want to retrieve the formatted result as a regular `string`, just call the `ToString()` method on the instance.

## Basic Usage

```csharp
    // Create an instance of the StringTemplate class by parsing the format string.
    var template = StringTemplate.Parse("Hi, my name is {name} and I am {age} year(s) old.");
    
    // Then format the string by providing the necessary argument instances by name.
    // This will return 'Hi, my name is John Doe and I am 32 year(s) old.'.
    var result = template.Format("name", "John Doe").Format("age", 32).ToString();
```

## Access fields or properties of the arguments

```csharp
    // Create an instance of the StringTemplate class by parsing the format string.
    var template = StringTemplate.Parse("Hi, my name is {person.Name} and I am {person.Age} year(s) old.");
    var person = new { Name = "Jack", Age = 20 };

    // Then format the string by providing the necessary argument instance by name.
    // This will return 'Hi, my name is Jack and I am 20 year(s) old.'.
    var result = template.Format("person", person).ToString();
```

## Apply argument-specific formatting

```csharp
    // Create an instance of the StringTemplate class by parsing the format string.
    var template = StringTemplate.Parse("Your current balance is {amount:C2}.");    

    // Then format the string by providing the necessary argument instance by name.
    // This will return 'Your current balance is € 1234,57.'.
    var result = template.Format("amount", 1234.5678, new CultureInfo("nl")).ToString();
```

