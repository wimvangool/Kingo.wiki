### MicroService Design, Implementation & Testing Philosophy

When I first started working as a professional software developer in 2008, most companies were slowly migrating and refactoring their old, fat, monolithic applications into smaller components, inspired by the promise of the **Service-Oriented Architecture**: a system composed entirely of a set of distributed services, talking to each other over a network. At that time, most companies were using a relatively small set of applications that were rather large, complex, had overlapping features and integrated poorly, resulting in tons of manual labour to enter data from one system or application into another.

The promise of the Service-Oriented Architecture was that it would deliver systems where integration of features and synchronization of data would be improved and where the problem of overlap in features would be reduced, because each feature could be implemented in a single service that could be re-used anywhere.

That was also the time at which technologies such as **SOAP** and **WebServices** were popular, and the definition of SOA and its service seemed to align perfectly with these technologies. Consequently, every service was built as a WebService, exposing a specific API to provide access to its features, such as performing a calculation, sending an e-mail, storing a document or returning a piece of data to show on a screen.

I remember that part of that promise was kept. By far the biggest improvement compared to the old systems was that every specific set of data was now encapsulated and managed by a single service across the entire domain, which had several big advantages:

- Instead of having copies of data spread out over many application's databases and Excel-sheets, we now had a single source of truth which companies could rely on.
- Integration between services and applications became much easier, because each service could expose its features to manipulate and/or retrieve specific pieces of data through its API, also providing the opportunity to add all the appropriate security, logging and performance features in one place.

So at this time, a service looked something like this:

[Image]

Note that services were purely functional units with a contract and an implementation consisting of logic and data - the parts we have been referring to as the **back-end** or **server-side** of a system. **User Interfaces** or **clients** were built as separate units on top of the back-end services. Some people referred to the User Interfaces as **front-end services**, others did not consider them to be true services at all, because they didn't comply with the current definition of a service.

Having gained some experience in building these types of systems, 

#### Our view on Service-Oriented Architecture

#### Structure of a Service



#### Behavior of a Service




### Creating a new MicroService

### Installing the Kingo packages