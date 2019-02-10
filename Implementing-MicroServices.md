[So now that we have a little context and understand what services or MicroServices are](https://github.com/wimvangool/Kingo/wiki/SOA-2.5:-MicroServices-and-other-new-Technologies), how do we implement them? Well, the answer depends on what you mean by _how_. Just focusing on .NET and Microsoft technologies, there really are numerous...

- platforms (.NET Standard, .NET Core, .NET Framework, Azure),
- frameworks (ASP.NET, Owin, WCF, Entity Framework, NHibernate),
- database types (Relational Databases, Key-Value Stores, Graph Databases, Document Databases, Event-Stores),
- service-bus or message-broker products (Azure Service Bus, NServiceBus, MassTransit, RabbitMQ),
- programming languages (C#, VB, F#) and
- architectural patterns (CQRS, DDD, Event-Sourcing)

...to choose from, it really depends on your particular project or situation what's the best combination.

However, having said this, I have found that no matter which platform, framework, database type or architectural pattern you pick: there is a clear **structural** and **behavioral design pattern** to implementing services that you can apply over and over again.

The structural pattern I'm talking about is, of course, the [Onion Architecture]() (also known as [Port and Adapters] or [Hexagon]()). With the Onion Architecture you divide your service into several layers, each layer wrapping around another layer, like an onion. The Onion Architecture states that layers may only depend on more centered, inner layers, but not the other way around - so dependencies only point inwards. The most inner layer - the core - doesn't have any dependencies whatsoever. The key here is to implement your application logic at the center, and try to push all infrastructural stuff (repositories, proxies, endpoints - stuff that usually depends on the specific platform, database or other technologies you have chosen) to the outermost layers, so that you can test each layer in isolation. 
