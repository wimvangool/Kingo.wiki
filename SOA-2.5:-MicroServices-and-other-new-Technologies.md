[<< SOA 2.0: Moving towards Scalable Architectures](https://github.com/wimvangool/Kingo/wiki/SOA-2.0:-Moving-towards-Scalable-Architectures)

Today, the world has fully embraced the **event-driven, service-oriented architecture**. People use different names for it - EDA, SOA, Web-Scale Architecture, MicroService Architecture, Reactive Systems - depending on which characteristic or specific flavour of the architecture they want to highlight, but in essence I now see pretty much any system build as...

- a set of autonomous, distributed, run-time independent services
- that are developed, tested and deployed in isolation and
- that communicate with each other primarily through asynchronous messaging patterns (e.g. [a service-bus](https://en.wikipedia.org/wiki/Enterprise_service_bus) or [message-broker](https://en.wikipedia.org/wiki/Message_broker)).

Each service represents one slice of the layered cake that's called the IT-landscape, taking on a specific, focussed responsibility. Services can be grouped together in Bounded Contexts and can be assigned a specific service-type. Also, depending on their type, features or specific context they are part of, the platform, frameworks, programming language or design patterns applied may differ from one service to another.

All things combined, the modern, service-oriented architecture can be depicted as follows:

[Image]

#### MicroServices

One of the most recent developments in SOA are **[MicroServices](https://martinfowler.com/articles/microservices.html)**. But what are MicroServices? What makes a MicroService different from a regular **service** in the service landscape? Are they simply smaller versions of the latter, or something different entirely?

The answer is: yes - they are just **smaller versions of the same thing**. Architecturally speaking, MicroServices are no different from any other service: they are both independent units that have a **public contract**, some kind of **hidden logic** and **private state**, interacting with other services through messaging patterns.

The term **MicroService** has been introduced to steer towards a design where services become so small that they really only support one specific feature and do this really, really well (such as sending e-mails). By chopping up your service-landscape into tiny little pieces, every service can be focused on a single thing. You also gain the ability to develop, test and update these little pieces independently from one another. It feels like ultimate agility.

But, there is a cost to this, because every service, no matter how fat or tiny, has a specific footprint and overhead in terms of code, maintainance costs, configuration and resources required to host it in production. For example, instead of maintaining a few builds and release pipelines, you now have to manage and maintain _many_.

Whether or not to use MicroServices is a matter of choice that dependends on your specific situation. It's also not an all-or-nothing choice: you can have some fatty services or native applications live together with a few really small, focused services. There is no right or wrong here - just do what fits your situation best.

#### Containers

Another technology that has been around for a while but has gotten some real traction nowadays is the **containerzation** or **sand-boxing** of each service so that each service is hosted inside a tiny, lightweight virtual box called a **container**.

#### Designing and Implementing MicroServices

So now that we have a little context and understand what services or MicroServices are, how do we implement them? Well, the answer depends on what you mean by _how_. Just focusing on .NET and Microsoft technologies, there really are numerous...

- platforms (.NET Standard, .NET Core, .NET Framework, Azure),
- frameworks (ASP.NET, Owin, WCF, Entity Framework, NHibernate),
- database types (Relational Databases, Key-Value Stores, Graph Databases, Document Databases, Event-Stores),
- service-bus or message-broker products (Azure Service Bus, NServiceBus, MassTransit, RabbitMQ),
- programming languages (C#, VB, F#) and
- architectural patterns (CQRS, DDD, Event-Sourcing)

...to choose from, it really depends on your particular project or situation what's the best combination.

However, having said this, I have found that no matter which platform, framework, database type or architectural pattern you pick: there is a clear **structural** and **behavioral design pattern** to implementing services that you can apply over and over again.

The structural pattern I'm talking about is, of course, the [Onion Architecture]() (also known as [Port and Adapters] or [Hexagon]()). With the Onion Architecture you divide your service into several layers, each layer wrapping around another layer, like an onion. The Onion Architecture states that layers may only depend on more centered, inner layers, but not the other way around - so dependencies only point inwards. The most inner layer - the core - doesn't have any dependencies whatsoever. The key here is to implement your application logic at the center, and try to push all infrastructural stuff (repositories, proxies, endpoints - stuff that usually depends on the specific platform, database or other technologies you have chosen) to the outermost layers, so that you can test each layer in isolation. Which brings us to the second behavioral pattern: the service as a **message-in/message-out black box state machine**.

Up to this day I've seen developers test their **business logic** like this:

- Implement a **domain model** (doesn't matter if its **[anemic]()** or not)
- Make sure the **entities** or **aggregates** of the domain model are retrieved and saved through repositories declared as interfaces
- Implement a **message handler** that manipulates the model and saves the changes back through the same repository and possibly also publishes some events to an injected services bus
- Write a bunch of tests that **mock** the repository, and which verify if the entity that was saved **was altered as expected**

When they move up one level in the Onion Architecture, they test write their integration tests (now also involving the database) something along the following lines:

- Generate some random test data
- Seed the database with this test data, typically by saving one or more entities to the database by directly invoking the `Save(entity)`-methods on the appropriate repositories.
- Retrieve an entity or invoke a stored procedure and verify whether or not the expected result was returned.
- Clear the database

So what's the common pattern here? All tests are **white box** tests that are heavily tied to the internal implementation of your service (your **domain model**, your **repositories**, etc.). This makes it really hard to properly refactor your service without also changing the tests that are your safety-net in the first place. Moreover, these tests typically verify if your code is correct by **looking at the internal state** (i.e. what was saved to or read from a repository) of your service, which is a really cumbersome way of testing, really...

So after some time, I got tired of this approach and looked at testing from another perspective: what if we could just look at services as **black-boxes** with a bunch of **hidden logic** and **private state**, and also test them that way? What if we could just throw a message at a service and just see what comes out and use _that_ to verify if the service is working as expected?

Well, as it turns out, if your service is part of an **event-driven** architecture, then for each internal state transition (i.e. a change in the database) it will publish an event! So all you have to do is setup and implement your service like a state-machine that consumes messages from one side and publishes events on the other side, and use that mechanism to base our tests on. Basically, the just don't care how the internal state is stored of how your domain model/business logic is implemented: all we care if that the **externally visible behavior** of the service is as expected:

[Image]

Alright, so the model depicted above is a very elegant way to test the **business logic** of your service - but what about queries? The answer is simple, really: just **re-use** the (happy flow) scenario's you already implemented to test your business logic to **implicity build the internal state** of your service (i.e. database), and then just execute a query (i.e. invoking a stored procedure) to see if it returns the data you expected.

[Image]

The benefits of this approach to testing are **marvelous**:

- First of all, your tests have truly become independent of your implementation, allowing you to refactor at will without ever having to change your tests, saving you time, money, frustration and a lot of bugs in the process.
- Secondly, you no longer have to write any tests that artificially setup or seed the state of your service explicitly, saving you precious time and a lot of unnecessary code.
- Moreover, since your tests initialize the internal state of your service **through your own logic**, the internal state **is guaranteed to be consistent**







