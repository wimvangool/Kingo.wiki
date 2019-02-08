When I first started working as a professional software developer in 2008, most companies were slowly migrating and refactoring their old, fat, monolithic applications into smaller components, inspired by the promise of the **Service-Oriented Architecture**: a system composed entirely of a **set of distributed services**, talking to each other over a network.

At that time, the IT-landscape of most companies consisted of a plethora of different, standalone applications - most of them purchased, some custom built. The main problem these companies faced was that these applications were isolated units that integrated poorly, had overlapping features and all had their own private copies of data, more often than not resulting in data-inconsistencies and trouble telling what the 'true' source of that data was.

#### SOA 1.0

The promise of the Service-Oriented Architecture was that it would deliver systems where integration of features and synchronization of data would be improved and where the problem of overlap in features would be reduced, because each feature could be implemented in a single service that could be re-used anywhere. In addition, by storing all data into one or more databases, abstracted away by a service, consistency and integrity of data would be guaranteed. By marking those databases as the **master** of that data, other applications could just sync their state with these services to ensure they were up-to-date, and everybody would be happy.

That was also the time at which technologies such as **SOAP** and **WebServices** were popular, and the definition of SOA and its 'service' seemed to align perfectly with these technologies. Consequently, every service was built as a WebService, hosting a specific API through **asmx** to provide access to its features, such as performing a calculation, sending an e-mail, storing a document or returning a piece of data to show on a screen.

I remember that _a part_ of that promise was kept (as is the case with most new technologies and ideas). By far the biggest improvement compared to the old systems was that every specific set of data was now encapsulated and managed by a single service across the entire domain, which had several big advantages:

- Instead of having copies of data spread out over many application's databases and Excel-sheets, we now had a single source of truth which companies could rely on.
- Integration between services and applications became much easier, because each service could expose its features to manipulate and/or retrieve specific pieces of data through its API, also providing the opportunity to add all the appropriate security, logging and performance features in one place.

So at this time, a service looked something like this:

[Image]

Note that services were purely functional units with a contract and an implementation consisting of logic and data - the parts we have been referring to as the **back-end** or **server-side** of a system. **User Interfaces** or **clients** were built as separate units on top of the back-end services.

Having gained some experience in building these types of systems, we began to identity different **types** of services, where each type would indicate what specific role or purpose a service had in the service landscape. The most common types I encountered were the following:

- Business Services (or Data Services), which were the foundational services that encapsulated a specific data-set and typically contained some business logic to safely manipulate this data.
- Process Services, which would coordinate long running processes (which state was kept in a private database), and more often than not would use distributed transactions over several Business Services to ensure atomic changes over an entire subsystem.
- Platform Services, which would be used for things like security/SSO, message brokers/service bus implementations, etc.
- Integration Services, which would be used to integrate legacy systems, applications or external services (as a sort of gateway)

So a typical architectural design of a service landscape looked something like this:

[Image]

#### Limitations of SOA 1.0

The step towards Service-Orientation was a big, positive development. But the systems were far from perfect yet. Not because the technologies and languages were lacking features or elegant syntax (which they were, by the way), but because there was a major flaw in the architectural design of SOA 1.0: we were looking at services like distributed objects that would be mostly talking to each other using **[Remote Procedure Calls](https://en.wikipedia.org/wiki/Remote_procedure_call)** (like objects in OO call each other's methods and wait for it to return). This meant that services were still highly run-time dependent on each other: if, for example, service **A** received a request and needed service **B** to fulfill that request, like a Process Service depending on another Business Service, then service **A** would fail if service **B** would be unavailable for some reason. Moreover, if service **B** would dependent on service **C** for _its_ operation, the dependency and availability problem would grow exponentially - and this was not uncommon, because it was actually encouraged to design your system like this.

...
