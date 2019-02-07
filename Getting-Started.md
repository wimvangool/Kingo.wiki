### MicroService Design, Implementation & Testing Philosophy

Ever since [Service-Oriented Architectures](https://en.wikipedia.org/wiki/Service-oriented_architecture) became 'a thing', people have been redefining the exact definition of a 'service'. In the early days, when *asmx*, SOAP and WebServices were popular technologies, many regarded services in a Service-Oriented Architecture to be roughly equivalent to WebServices, running a specific API at a specific address. Later, the definitions became more conceptual, defining a service as a 'loosely coupled, self-contained logical component' that could be developed, tested and deployed independently from other services.

Today, many people and organizations still have slightly different views on what a service exactly is, but in my experience the majority agrees that a service is _something_ that has at least the following characteristics:

1. A service has a **public interface or contract**, that defines which features are available and how they can be used (by other services).
2. A service has a **private or hidden implementation** (i.e. invisible to other services).
3. A service has a **clearly defined, single responsibility** within the rest of the service landscape.
4. A service is **compile-time independent** from other services (i.e. its code does not directly depend on other services, apart from the fact that it may depend on _some version_ of a contract of another service).
5. A service is **run-time independent** from other services (i.e. if other services are temporarily unavailable, it should still be available itself and keep processing requests as well as it can).
6. A service has its **own version** and can be **deployed**, **started**, **stopped**, **paused** or **updated** independently of other services.
7. A service communicates with other services through **messages**, either _synchronously_ or _asynchronously_.

Besides these common characteristics, we would like to add some extra properties to the definition of a service:

- A service represents or is at least part of a single conceptual boundary, also known as a **[Bounded Context](https://martinfowler.com/bliki/BoundedContext.html)**, within which terms/language has a very specific meaning (also known as the **[Ubiquitous Language](https://martinfowler.com/bliki/UbiquitousLanguage.html)**)

This last characteric is derived from the world of Domain-Driven Design, where the entire service landscape is divided into one or more **Bounded Contexts** that are meant to define very clear language and communication boundaries, so that communication and terminology within those boundaries is clear and unambiguous, and where the need to _translate_ specific terms (in between these boundaries), either in speech or in technology between services, is also clearly defined.

So why is this so important to note here? Well, the main purpose of the **Kingo** framework is to define a set of principals and guidelines on how a **service** can be build - but before we can do that, we must have a very clear definition of what we think a service is, how it should behave and how it is structured.

#### Structure of a Service
So given the description of a service so far, let's make it more concrete and look at the structural components of a service: what is it made of?

First of all, each service must have a **public interface** or **contract** (1) that is then _implemented_ by one or more components that are **private** or hidden to the rest of the world (2):

[Image]

These parts are often called the **back-end** part of a service or application. In addition, each service may or may not have several **front-ends** (or front-end _components_) that are actually part of the same service. These front-end parts may be ...

#### Behavior of a Service




### Creating a new MicroService

### Installing the Kingo packages