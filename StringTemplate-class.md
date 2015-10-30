# The StringTemplate class
The `StringTemplate` class extents the .NET Framework's standard support for formatting strings by allowing named arguments to be included in the format string. In addition, placeholders can be used to access public fields or properties of the argument instance. The name of each argument used in the format string must be a valid C# identifier, or the `StringTemplate` class will not accept the format string.

## Basic Usage

```csharp
    // Create an instance of the StringTemplate class by parsing the format string.
    var template = StringTemplate.Parse("Hi, my name is {name} and I am {age} year(s) old.");
    
    // Then format the string by providing the necessary argument instances by name.
    // This will return 'Hi, my name is John Doe and I am 32 year(s) old.'.
    var result = template.Format("name", "John Doe").Format("age", 32).ToString();
```
