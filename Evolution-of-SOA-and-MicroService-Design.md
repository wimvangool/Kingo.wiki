When I first started working as a professional software developer in 2008, most companies were slowly migrating and refactoring their old, fat, monolithic applications into smaller components, inspired by the promise of the **Service-Oriented Architecture**: a system composed entirely of a **set of distributed services**, talking to each other over a network.

At that time, the IT-landscape of most companies consisted of a plethora of different, standalone applications - most of them purchased, some custom built. The main problem these companies faced was that these applications were isolated units that integrated poorly, had overlapping features and all had their own private copies of data, more often than not resulting in data-inconsistencies and trouble telling what the 'true' source of that data was.

#### SOA 1.0: The first step to distributed application architecture

The promise of the Service-Oriented Architecture was that it would deliver systems where integration of features and synchronization of data would be improved and where the problem of overlap in features would be reduced, because each feature could be implemented in a single service that could be re-used anywhere. In addition, by storing all data into one or more databases, abstracted away by a service, consistency and integrity of data would be guaranteed. By marking those databases as the **master** of that data, other applications could just sync their state with these services to ensure they were up-to-date, and everybody would be happy.

That was also the time at which technologies such as **[SOAP](https://en.wikipedia.org/wiki/SOAP)**, **[WebServices](https://en.wikipedia.org/wiki/Web_service)**, **[WSDL](https://en.wikipedia.org/wiki/Web_Services_Description_Language)** and other XML-based integration technologies were popular, and the definition of SOA and its 'service' seemed to align perfectly with these technologies. Consequently, every service was built as a WebService, hosting a specific API through **asmx** to provide access to its features, such as performing a calculation, sending an e-mail, storing a document or returning a piece of data to show on a screen.

I remember that _a part_ of that promise was kept (as is the case with most new technologies and ideas). By far the biggest improvement compared to the old systems was that every specific set of data was now encapsulated and managed by a single service across the entire domain, which had several big advantages:

- Instead of having copies of data spread out over many application's databases and Excel-sheets, we now had a single source of truth which companies could rely on.
- Integration between services and applications became much easier, because each service could expose its features to manipulate and/or retrieve specific pieces of data through its API, also providing the opportunity to add all the appropriate security, logging and performance features in one place.

To let services talk to each other, every service had its own formal **contract**, defined as a **set of messages** that were declared with **[XML Schema's](https://en.wikipedia.org/wiki/XML_Schema_(W3C))**. These schema's were then used to generate the appropriate C# classes and what not, so that **serialization** and **deserialization** of these messages was easy and straightforward. The resulting contract-library of a service was automatically uploaded to a shared drive on each build, so that other services could download them and use them.

By sharing copies of a service's contract like this, we basically made **circular dependencies** between services possible while remaining **compile-time independent** from one another:

[Image]

Note that services were seen as purely functional units with a **contract** and an **implementation** consisting of **logic** and **data** - the parts we have been referring to as the **back-end** or **server-side** of a system. **User Interfaces**, also known as **front-ends** or **clients**, were built as separate units on top of the back-end services:

[Image]

Having gained some experience in building these types of systems, we began to identity different **types** of services, where each type would indicate what specific **role** or **purpose** a service had in the service landscape. The most common types I encountered were the following:

- **Business Services** (or **Domain Services**), which were the foundational services that encapsulated a specific data-set and typically contained some business logic to safely manipulate this data.
- **Process Services**, which would coordinate long running processes (which state was kept in a private database), and more often than not would use **distributed transactions** over several Business Services to ensure atomic changes over an entire subsystem.
- **Platform Services**, which would be used for things like security/SSO, message brokers/service bus implementations, etc.
- **Integration Services**, which would be used to integrate legacy systems, applications or external services (as a sort of gateway)

So a typical architectural design of a service landscape looked something like this:

[Image]

#### Limitations of SOA 1.0

The step towards Service-Orientation was a big, positive development. But the systems were far from perfect yet. Not because the technologies and languages were lacking the awesome features or elegant syntax we have today, but because there was a major flaw in the architectural design of SOA 1.0: we were looking at services like distributed objects that would be mostly talking to each other using **[Remote Procedure Calls](https://en.wikipedia.org/wiki/Remote_procedure_call)** (like one object's method _invoking_ another object's method and _must wait_ for it to return).

This meant that services, although being implemented and tested in isolation, were still highly **run-time dependent** on each other. If, for example...

- service **A** receives a request and
- needs to make a call to service **B** to fulfill that request and
- service **B** depends on service **C** for _its_ operation,
- and so on and so forth,

then the call chain would become very fragile very quickly. We even had circular call-chains in most systems for some reason. Any glitch on the network, concurrency issue or timeout would cause the entire call-chain to fail. This problem was only magnified by using distributed transactions, which became **long-running**, **resource intensive** operations and above-all **risky**, because network failures could and would cause transactions to remain in doubt, and let some developer manually investigate and fix the issue in production.

And so, after some time, we invented a better architecture.

#### SOA 2.0: Asynchronous by default

Given the problems of RPC-style communucation, people began to realize that we needed to move towards **asynchronous communication** between services. Asyncronous communication, e.g. by using **events** to transfer data from one service to another, was not entirely new, but it was only used in special use cases, because asynchronous communication didn't play well with distributed transactions. You have to realize that the mindset of the time was to hang on to the [ACID-properties](https://en.wikipedia.org/wiki/ACID_(computer_science)) for data, even if that data was now spread out over multiple services and databases.

Using asynchronous communication as the default communication-style between services (especially events), meant that services now became much more run-time independent, with the occiasional exception where synchronous communication was still required (e.g. requesting an access-token from an OAuth Service), but it also meant we had to drop the guarantees of absolute data consistency between services ([which guarantee we never truly got anyway](https://en.wikipedia.org/wiki/CAP_theorem)).

Consequently, we had to accept that a change in one service would gradually ripple through the system, instead of updating **N** services pretty much at once (or none at all) - something that would quickly become know as **[eventual consistency](https://en.wikipedia.org/wiki/Eventual_consistency)**.

At first, many people, primarily database administrators, who had been brought up in a world of atomicity and consistency, were worried we would end up with the same problems we were trying to solve in the first place: having multiple copies of data that were out-of-sync, resulting in lots of confusion and errors. Fortunately, these dark scenarios never really materialized, because people have been working with systems and sources that were eventual consistent for ages before computers even existed, and the requirement to retain full atomic consistency in a distributed system for it to function properly turned out to be an artificial one.

The move towards asynchronous, event-driven architectures _did_ force us to rethink some patterns we used to apply, especially regarding implementation of long-running processes (or **[saga's](https://microservices.io/patterns/data/saga.html)** as they were now called), but it was well worth the effort. Instead of having process services that would coordinate or orchestrate an entire process top-down, we now much more often used [choreography](https://stackoverflow.com/questions/4127241/orchestration-vs-choreography) and local-state patterns to execute an entire process from begin to end.

As such, the service types we defined in the first era remained for the most part, but their roles and design slightly changed over time, and since we no longer absolutely needed process services to support long running processes, we could build most systems without them. In my experience, the only cases where process services still make sense, is when you want to have a separate service that can monitor, display and steer the processes that are otherwise implemented through business service choreography.



...
