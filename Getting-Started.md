### MicroService Design, Implementation & Testing Philosophy

Ever since [Service-Oriented Architectures](https://en.wikipedia.org/wiki/Service-oriented_architecture) became 'a thing', people have been redefining the exact definition of a 'service'. In the early days, when *asmx*, SOAP and WebServices were popular technologies, many regarded services in a Service-Oriented Architecture to be roughly equivalent to WebServices, running a specific API at a specific address. Later, the definitions became more conceptual, defining a service as a 'loosely coupled, self-contained logical component' that could be developed, tested and deployed independently from other services.

Today, many people and organizations still have slightly different views on what a service exactly is, but in my experience the majority agrees that a service is _something_ that has at least the following characteristics:

1. A service has a **clearly defined, single responsibility** within the rest of the service landscape.
2. A service **adds value** to the **business** in one or two ways: either _directly_ as a **standalone application** or _indirectly_ by **supporting other services** and/or **handling one specific part of a (business) process** - or both.
3. In order to integrate with other services, services have a **public interface or contract**, that defines which features are available and how they can be used.
4. A service has a **private or hidden part** (i.e. invisible to other services) that actually **implements** the public contract.
5. A service communicates with other services _only_ through **messages**, either _synchronously_ or _asynchronously_.
6. A service has a specific identity (name) and version.
7. A service is **compile-time independent** from other services (i.e. its code does not directly depend on other services, apart from the fact that it may depend on _some version_ of a contract of another service).
8. A service is **run-time independent** from other services (i.e. if other services are temporarily unavailable, it should still be available itself and keep processing requests as well as it can).
9. A service can be **deployed**, **started**, **stopped**, **paused** or **updated** independently from other services.

So why is this so important to note here? Well, the main purpose of the **Kingo** framework is to define a set of principals and guidelines on how a **service** can be build - but before we can do that, we must have a very clear definition of what we think a service is, how it should behave and how it is structured.

#### Structure of a Service
So given the description of a service so far, let's make it more concrete and look at the structural components of a service: what is it made of?

First of all, each service must have a **public interface** or **contract** (1) that is then _implemented_ by one or more components that are **private** or hidden to the rest of the world (2). In standard UML, we can translate this into the following simple diagram:

[Image]



#### Behavior of a Service




### Creating a new MicroService

### Installing the Kingo packages