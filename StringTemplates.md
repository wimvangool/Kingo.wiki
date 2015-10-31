### Overview
* [Basic Usage](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/StringTemplates/_edit#basic-usage)
* [Using the same placeholder multiple times](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/StringTemplates/_edit#using-the-same-placeholder-multiple-times)
* [Accessing fields and properties within the template](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/StringTemplates/_edit#accessing-fields-and-properties-within-the-template)
* [Applying argument-specific formatting]( https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/StringTemplates/_edit#applying-argument-specific-formatting)
* [Concatenation](https://github.com/wimvangool/Kingo.BuildingBlocks/wiki/StringTemplates/_edit#concatenation)

The `StringTemplate` class extends the .NET Framework's standard support for formatting strings by allowing named arguments to be included in the format string. In addition, placeholders can be used to access public fields or properties of the argument instance. The name of each argument used in the format string must be a valid C# identifier, or the `StringTemplate` class will not accept the format string.

`StringTemplate` instances are **immutable** (like regular `strings`) and are created by parsing a (format) string through one of the `Parse`-methods. The placeholders in the string can then be replaced by using one of the `Format` overloads. The `Format`-methods replace all matching placeholders and then return a new `StringTemplate` instance. Any placeholders that were not matched by the arguments provided will remain present in the returned instance, so that a full format can be carried out with several (chained) calls to the `Format` methods. When you want to retrieve the formatted result as a regular `string`, just call the `ToString()` method on the instance.

### Basic Usage

```csharp    
    var template = StringTemplate.Parse("Hi, my name is {name} and I am {age} year(s) old.");
        
    // 'Hi, my name is John Doe and I am 32 year(s) old.'.
    var result = template.Format("name", "John Doe").Format("age", 32).ToString();
```

### Using the same placeholder multiple times

```csharp    
    var template = StringTemplate.Parse("{x} is equal to {x} but not equal to {y}.");
       
    // '1 is equal to 1 but not equal to 2.'
    var result = template.Format("x", 1).Format("y", 2).ToString();
```

### Accessing fields and properties within the template

```csharp    
    var template = StringTemplate.Parse("Hi, my name is {person.Name.FirstName} and I am {person.Age} year(s) old.");
    var person = new { Name = new { FirstName = "John", LastName = "Doe" }, Age = 20 };
    
    // 'Hi, my name is Jack and I am 20 year(s) old.'
    var result = template.Format("person", person).ToString();
```

### Applying argument-specific formatting

```csharp    
    var template = StringTemplate.Parse("Your current balance is {amount:C2}.");    
    
    // 'Your current balance is € 1234,57.'.
    var result = template.Format("amount", 1234.5678, new CultureInfo("nl")).ToString();
```

### Supplying multiple arguments in one call

```csharp    
    var template = StringTemplate.Parse("Here's the grocery list: {first}, {second} and {third}.");    
    var arguments = new Dictionary<string, object>
    {
        { "first", "apples" },
        { "second", "milk" },
        { "third", "eggs" }
    };
    
    // 'Here's the grocery list: apples, milk and eggs.'
    var result = template.Format(arguments).ToString();
```

### Concatenation

```csharp    
    var template = StringTemplate.Parse("Hi, my name is {name}") + " and I am {age} year(s) old.";
        
    // 'Hi, my name is John Doe and I am 32 year(s) old.'.
    var result = template.Format("name", "John Doe").Format("age", 32).ToString();
```