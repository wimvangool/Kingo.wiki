### MicroService Design, Implementation & Testing Philosophy

Ever since [Service-Oriented Architectures](https://en.wikipedia.org/wiki/Service-oriented_architecture) became 'a thing', people have been redefining the exact definition of a 'service'. In the early days, when *asmx*, SOAP and WebServices were popular technologies, many regarded services in a Service-Oriented Architecture to be roughly equivalent to WebServices, running a specific API at a specific address. Later, the definitions became more conceptual, defining a service as a 'loosely coupled, self-contained logical component' that could be developed, tested and deployed independently from other services.

Today, many people and organizations still have slightly different views on what a service exactly is, but in my experience the majority agrees that a service is _something_ that has at least the following properties:

- A service has a **public interface or contract**, that defines which features are available and how they can be used (by other services).
- A service has a **private or hidden implementation** (i.e. invisible to other services).
- A service has a **clearly defined, single responsibility** within the rest of the service landscape.
- A service is **compile-time independent** from other services (i.e. its code does not directly depend on other services, apart from the fact that it may depend on _some version_ of a contract of another service).
- A service is **run-time independent** from other services (i.e. if other services are temporarily unavailable, it should still be available itself and keep processing requests as well as it can).
- A service has its **own version** and can be **deployed**, **started**, **stopped**, **paused** or **updated** independently of other services.
- A service communicates with other services through **messages**, either _synchronously_ or _asynchronously_.

Note that all of these properties are completely platform and technology agnostic. This is why Service-Oriented systems can be built on any platform with any technology and using any programming language, as long a you follow the basic principles of Service-Orientation. One of the big advantages of service-orientation is, in fact, that because services are so loosely coupled (if designed correctly), you can have a service landscape containing a mix of services running on different platforms, using different technology stacks and are implemented using a plethora of different programming languages (whether or not this is actually desirable is a whole other thing, but it's flexible nonetheless). 





### Creating a new MicroService

### Installing the Kingo packages