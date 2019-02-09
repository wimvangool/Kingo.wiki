[<< Back to Part II](https://github.com/wimvangool/Kingo/wiki/Evolution-of-SOA-and-MicroService-Design-(Part-II))

Today, the world has fully embraced the **event-driven, service-oriented architecture**. People use different names for it - EDA, SOA, Web-Scale Architecture, Reactive System - depending on which characteristic or specific flavour of the architecture they want to highlight, but in essence I now see pretty much any system build as a set of autonomous, distributed, run-time independent services that are developed, tested and deployed in isolation and that communicate with each other primarily through asynchronous messaging patterns (e.g. [a service-bus](https://en.wikipedia.org/wiki/Enterprise_service_bus) or [message-broker](https://en.wikipedia.org/wiki/Message_broker)). Schematically, today's view on service-oriented architecture could be depicted as follows:

[Image]

#### MicroServices

One of the most recent developments to implement each service as a **[MicroService](https://martinfowler.com/articles/microservices.html)**. But why? What makes a MicroService different from what we just used to call a **service**? Are they simply smaller versions of the latter, or something different entirely?

The answer is: yes - they are just smaller versions of the same thing. Architecturally speaking, MicroServices are no different from Services: they are both independent units that have some kind of logic and private state, sending and receiving messages.

The term MicroService has been introduced to steer towards a design where services become so small that they really only support one specific feature and do this really, really well (such as sending e-mails). By chopping up your service-landscape into tiny little pieces, you also gain the ability to develop, test and update these little pieces independently from one another. It feels like ultimate agility.

But, there is a cost to this, because every service, no matter how fat or tiny, has a specific footprint in terms of code, configuration and resources required to host it in production.

Of course, this is not the end of the road. New technologies are popping up every day to support this architecture or even attempt to bring it to the next level:

- NoSQL databases, such as [Key-Value Stores](https://en.wikipedia.org/wiki/Key-value_database), [Graph Databases](https://en.wikipedia.org/wiki/Graph_database), [Document Databases](https://en.wikipedia.org/wiki/Document-oriented_database), etc.
- Platforms that provide advanced Event-Souring capabilities
- Various service-bus or message-broker products
- Containerization or sand-boxing of services
- And much, much more...

And yet, there is one thing I always see myself doing over and over again: writing the basic plumbing code to implement these

