[<< Back to Part I](https://github.com/wimvangool/Kingo/wiki/Evolution-of-SOA-and-MicroService-Design-(Part-I))

Given the problems of RPC-style communication, somewhere around 2014, people began to realize that we needed to move towards **asynchronous communication** between services. Asyncronous communication, e.g. using **[Publish/Subscribe](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern)** between services, was not entirely new, but at the time it was applied much less often, because asynchronous communication didn't play well with distributed transactions. You have to realize that the mindset of the time was to hang on to the [ACID-properties](https://en.wikipedia.org/wiki/ACID_(computer_science)) for data, even if that data was now spread out over multiple services and databases.

#### SOA 2.0: Asynchronous by default

Using asynchronous communication - particulary **events** - as the default communication-style between services, meant that services now became much more **run-time independent**, with the occiasional exception where synchronous communication was still required (e.g. requesting an access-token from an OAuth Service), but it also meant we had to drop the guarantees of absolute data consistency between services ([which guarantee we never truly got anyway](https://en.wikipedia.org/wiki/CAP_theorem)).

Consequently, we had to accept that a change in one service would gradually ripple through the system, instead of updating **N** services pretty much at once (or none at all) - something that is now commonly known as **[eventual consistency](https://en.wikipedia.org/wiki/Eventual_consistency)**.

[Image]

At first, many people, primarily database administrators, who had been brought up in a world of atomicity and consistency, were worried we would end up with the same problems we were trying to solve in the first place: having multiple copies of data that were out-of-sync, resulting in lots of confusion and errors. Fortunately, these dark scenarios never really materialized, because people have been working with systems and sources that were eventual consistent for ages before computers even existed, and the requirement to retain full atomic consistency in a distributed system for it to function properly turned out to be _an artificial one_.

The move towards asynchronous, event-driven architectures _did_ force us to rethink some patterns we used to apply, especially regarding implementation of long-running processes (or **[saga's](https://microservices.io/patterns/data/saga.html)** as they were now called), but it was well worth the effort. Instead of having process services **coordinating** or **orchestrating** an entire process top-down, we now much more often used **[choreography](https://stackoverflow.com/questions/4127241/orchestration-vs-choreography)** to execute an entire process from begin to end.

[Image]

[The service types we defined in the first era](https://github.com/wimvangool/Kingo/wiki/Evolution-of-SOA-and-MicroService-Design-(Part-I)#service-types) remained for the most part, but their roles and design slightly changed. For example, since we no longer needed process services to implement long running processes, they were now used to **reconstruct** the current state of a process by **monitoring** the events of a process. This way, the state or progress of a long running process can be displayed in a user interface and/or it can be used to manually or automatically **control** these processes, if necessary.

#### CQRS and Event-Sourcing

In addition, building **BI Services** became much easier (or any other service type, for that matter), because the **event-driven** nature of systems served as a perfect **plug-in** kind-of-architecture, where you could just connect to the **service-bus**, listen to the events of interest, and build your internal state (i.e. a data warehouse) from those. Moreover, architectural patterns such as **[CQRS](https://martinfowler.com/bliki/CQRS.html)** in combination with **[Event-Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)** became much more popular, not only increasing the scalability of the architectures, but also allowing services to **replay historic events** so that other services such as BI Services could (re)build their state as if they had been part of the system from the start - _providing valuable answers to questions we only came to ask today_.

[Image]

#### Domain-Driven Design

Last but not least, the theory and practice of **[Domain-Driven Design](https://en.wikipedia.org/wiki/Domain-driven_design)** had evolved and matured. [The book, concepts and mindset](https://www.google.com/search?q=domain-driven+design+book) of DDD had been around for years already, but its practice had now been interwoven with event-driven, service-oriented architecture completely, and so it had become another elegant architectural tool for the software developer to apply.

For example, by explicitly identifying [Bounded Contexts](https://martinfowler.com/bliki/BoundedContext.html) within an organization and consistently applying the [Ubiquitous Language](https://martinfowler.com/bliki/UbiquitousLanguage.html) inside those contexts, the software architect could now draw a fine, high level overview of a service landscape. By **grouping** services into these bounded contexts, an architect can make well-argumented, strategic decisions on how or when to build, integrate or just buy parts of the system. As such, the Bounded Context and Ubiquitous Language are so-called **strategic sesign patterns**.

[Image]

However, the **tactical design patterns** of DDD, such as **aggregates**, **repositories**, **entities**, **value objects**, **domain events** and so forth, are meant to guide the implementation of a **single** service. It is, in fact, encouraged to only apply the tactical design patterns where they are truly **worth the effort**, because applying these patterns is **an investment** that should somehow be earned back. For very simple, CRUD-like applications, you may not want to spent a lot of time and money on modeling a complex **domain model**, but for services that are part of your **core domain**, having elegant domain models managing the complexity of your business may give you a strategic advantage over you competitors.

> Note that if you choose to apply the tactical design patterns of DDD in a service, then you should also apply CQRS, because we've learned that the Domain Model you will put so much effort into to get right it only meant to perform **business logic** (i.e. the _Command_-side of your service) and should not be concerned with data-retrieval (i.e. the _Query_-side of your service).

#### MicroServices

One of the most recent developments in SOA are **[MicroServices](https://martinfowler.com/articles/microservices.html)**. But what are MicroServices? What makes a MicroService different from a regular **service** in the service landscape? Are they simply smaller versions of the latter, or something different entirely?

The answer is: yes - they are just smaller versions of the same thing. Architecturally speaking, MicroServices are no different from any other services: they are both independent units that have some kind of logic and private state, interacting through messaging patterns.

The term MicroService has been introduced to steer towards a design where services become so small that they really only support one specific feature and do this really, really well (such as sending e-mails). By chopping up your service-landscape into tiny little pieces, every service can be focused on a single thing. You also gain the ability to develop, test and update these little pieces independently from one another. It feels like ultimate agility.

But, there is a cost to this, because every service, no matter how fat or tiny, has a specific footprint and overhead in terms of code, maintainance costs, configuration and resources required to host it in production. For example, instead of maintaining a few builds and release pipelines, you now have to manage and maintain _many_.

Whether or not to use MicroServices is a matter of choice that dependends on your specific situation. It's also not an all-or-nothing choice: you can have some fatty services or native applications live together with a few really small, focused services. There is no right or wrong here - just do what fits your situation best.

This concludes our little journey through the history and evolution of services and service-oriented architecture. Now let's take a look on [how to actually build one >>](https://github.com/wimvangool/Kingo/wiki/Evolution-of-SOA-and-MicroService-Design-(Part-III)).