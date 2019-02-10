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









