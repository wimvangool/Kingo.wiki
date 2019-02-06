Documentation is still underway. I'm in the process of writing this documentation and some explanatory samples and tutorials. I expect to add a basic set of guidance in the upcoming weeks.

February 5th, 2019.

---
### Purpose, Principals & Scope
The **Kingo** framework is a set of **.NET Standard 2.0** libraries meant to speed up the development of **event-driven** (micro-)services in a Service-Oriented landscape. We attempt to achieve this by combining a set of design, implementation and testing principals with a set of libraries that are specifically designed to follow these principals. Consequently, if you choose to adopt and adhere to the design guidelines of the framework, we promise you the following results:

- A clear understanding on how MicroServices can be implemented in a way that is solid, structured, platform-agnostic and future-proof.

- A way to design and implement your MicroServices the same way over and over again, regardless of which platforms, frameworks or architectural patterns you wish to apply (ranging from CRUD to Domain-Driven Design and from CQRS to Event-Sourcing).

- A way to test your MicroServices using a layered approach, where each test-layer builds on its lower layers to integrate and test more components while re-using the lower layer's scenarios, so that your tests become just as clean and maintainable as your application-code.

Having said this, we won't pretend as if the principals or guidelines of the **Kingo** framework are the _only_ way to implement MicroServices or if they are somehow the _Gold Standard_ of the day. If, for example, you love the [Actor Model](https://en.wikipedia.org/wiki/Actor_model), then [Akka.NET](https://petabridge.com/bootcamp/) might be more for you.

However, if you see yourself regularly implementing MicroServices with the most common frameworks and architectural patterns for .NET out there (such as ASP.NET/Owin, Entity Framework and a relational database to back it up), then the **Kingo** framework might help you become more productive and write cleaner code.

Note that the **Kingo** framework was designed to easily integrate with any other (infrastructural) framework of your choice and to not limit your choices in this area in any particular way.

Whether it be messaging frameworks such as NServiceBus, MassTransit or RabbitMQ, ORM's like Entity Framework or NHibernate, or any dependency injection framework of your preference: they will all plug-in just fine. The main design principal of the framework was not to rely on any other (infrastructural) framework but only to build on Microsoft's common .NET Standard libraries.

### Guidance & Documentation

- [Getting Started](https://github.com/wimvangool/Kingo/wiki/Getting-Started)
  - [MicroService Design, Implementation & Testing Philosophy](https://github.com/wimvangool/Kingo/wiki/Getting-Started#microservice-design-implementation--testing-philosophy)
  - [Creating a new MicroService](https://github.com/wimvangool/Kingo/wiki/Getting-Started#creating-a-new-microservice)
  - [Installing the Kingo packages](https://github.com/wimvangool/Kingo/wiki/Getting-Started#installing-the-kingo-packages)

- [Implementing Message Handlers](https://github.com/wimvangool/Kingo/wiki/Implementing-Message-Handlers)
- [Implementing Queries](https://github.com/wimvangool/Kingo/wiki/Implementing-Queries)
- [Implementing Endpoints](https://github.com/wimvangool/Kingo/wiki/Implementing-Endpoints)
- [Configuring & Implementing a MicroProcessor](https://github.com/wimvangool/Kingo/wiki/Configuring-&-Implementing-a-MicroProcessor)
- [Building complex test scenarios]
- [Implementing Aggregates & Repositories](https://github.com/wimvangool/Kingo/wiki/Implementing-Aggregates-&-Repositories)
- [Understanding the UnitOfWork, ResourceManagers & Transactions](https://github.com/wimvangool/Kingo/wiki/Understanding-the-UnitOfWork,-Transactions-&-ResourceManagers)
- [Publishing Events with the MicroServiceBus](https://github.com/wimvangool/Kingo/wiki/Publishing-Events-with-the-MicroServiceBus)
- [Exception Handling](https://github.com/wimvangool/Kingo/wiki/Exception-Handling)
- [Understanding the MicroProcessor Pipeline](https://github.com/wimvangool/Kingo/wiki/Understanding-the-MicroProcessor-Pipeline)
