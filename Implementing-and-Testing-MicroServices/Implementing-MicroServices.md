[So now that we have a little context and understand what services or MicroServices are](https://github.com/wimvangool/Kingo/wiki/SOA-2.5), how do we implement them? Well, the answer depends on what you mean by _how_. If you are talking about which platforms, technologies or frameworks to pick, there really is numerous stuff to choose from:

- platforms (.NET Standard, .NET Core, .NET Framework, Azure),
- frameworks (ASP.NET, Owin, WCF, Entity Framework, NHibernate),
- database types (Relational Databases, Key-Value Stores, Graph Databases, Document Databases, Event-Stores),
- service-bus or message-broker products (Azure Service Bus, NServiceBus, MassTransit, RabbitMQ),
- programming languages (C#, VB, F#) and
- architectural patterns (CQRS, DDD, Event-Sourcing)

And which ones you pick really depends on your particular project or situation what's the best combination, so there's no common answer for that.

However, if you are talking about how to **design and structure** your service and its internal components so that you can easily integrate whatever platform, database or framework you pick for the rest of the implementation, then I'd always recommend the [Onion Architecture](https://www.google.com/search?q=onion+architecture).

_TODO..._


