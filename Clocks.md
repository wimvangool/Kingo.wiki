Every .NET application uses the current date and/or time in one way or another. The .NET Framework provides the  [DateTime](https://msdn.microsoft.com/en-us/library/system.datetime(v=vs.110).aspx) and younger [DateTimeOffset](https://msdn.microsoft.com/en-us/library/system.datetimeoffset(v=vs.110).aspx) structures for this. Their static `.Now()` and `.UtcNow()` methods allow us to obtain the date and time of the current machine, which can then be used as a timestamp, for example, or to perform some other time-based calculation as part of your business logic.

However, the problem with directly calling these methods in your code is that it becomes hard to control (e.g. mock or stub) the current system's time in automated tests. Being able to control time as well as any other IO-related dependency in your tests can be crucial, especially if your business logic is based on very specific time-related events.

### The Clock class
For this reason, the `Kingo.BuildingBlocks` framework contains the `Clock` class. The `Clock` class can be used to obtain the current date and time through it static `Clock.Current` property:

```csharp
    var currentDateAndTime = Clock.Current.LocalDateAndTime();
```

The `Clock.Current` property actually returns an instance of the `IClock` interface, which in turn contains all methods necessary to read the current date and time for the local time zone or in UTC time - just like the `.Now` and `.UtcNow()` methods of the `DateTimeOffset` structure. In fact, by default, the `IClock` instance returned will simply use these methods to obtain the current date and time values for you. _(Note that the `IClock` type work with `DateTimeOffset` instances only, since that's now the recommended DateTime-structure in the .NET Framework. You can convert these instances back to `DateTime` values if your code still depends on them.)_

### Overriding the current date and time
The beauty of the `Clock` class is that is provides two methods to override the current clock by providing you own `IClock`-instance: `Clock.Override(IClock)` and `Clock.OverrideAsyncLocal(IClock)`. Both methods returns an instance of the `IDisposable` class representing a scope in which the specified clock will be active:

```csharp
    using (var scope = Clock.Override(clockToUse))
    {
        // Current date and time has now changed on any thread.
        var currentDateAndTime = Clock.Current.LocalDateAndTime()
    }

    using (var scope = Clock.OverrideAsyncLocal(clockToUse))
    {
        // Current date and time has now changed on threads that share the current LogicalCallContext.
        var currentDateAndTime = Clock.Current.LocalDateAndTime()
    }
```

The first method behaves somewhat like a **static override**: each and every thread in the current `AppDomain` will now obtain the current date and time based on the instance you have provided. The second method, `OverrideAsyncLocal(IClock)`, will do the same, but only for threads that share the current [LogicalCallContext](https://msdn.microsoft.com/en-us/library/system.runtime.remoting.messaging.logicalcallcontext(v=vs.110).aspx). This is particularly handy for controlling time in Unit Tests, where each test may run on it's own thread and `LogicalCallContext` and you don't want these tests to interfere with each other. (Take a look at the `AsyncLocal<T>` class to see how this is done.)

### Built-in Clock implementations


### Implement a custom Clock