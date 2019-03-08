### Introduction and Reading Guide

This Wiki serves both as a **theoretical** and **practical** guide on how to design, implement and test MicroServices with the **Kingo** framework. To sketch a little context on how this framework came to be and what my motivation was to implement it, I've written a little  article about the [Evolution of Service-Oriented Architectures](https://github.com/wimvangool/Kingo/wiki/SOA-1.0), completely from my own perspective and by no means complete - just for the interested reader.

After this introduction, the majority of the Wiki explains my view on MicroService Development by guiding you through the process of actually implementing one. In [this tutorial](https://github.com/wimvangool/Kingo/wiki/Tutorial-Introduction), we will be building a simple, console-based MasterMind Game, which will be implemented as a single MicroService.

In each step of the tutorial, I will often start out with a bit of theory and fundamentals - the rationale behind my approach - and then show how that theory can be applied in practice using the (components of) the Kingo framework.

The tutorial starts with describing [the structure and behavior](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior) of a MicroService as a whole and gets you running by [setting up a new Visual Studio Solution](https://github.com/wimvangool/Kingo/wiki/Setting-up-Visual-Studio-Solution) according to mindset of the framework, containing the global structure of the service.

With the service architecture in place, we take a closer look to the implementation of features and [how to test them](https://github.com/wimvangool/Kingo/wiki/The-Purpose-of-Testing). [While adding one feature after another](https://github.com/wimvangool/Kingo/wiki/Feature-A-Design-and-Specification), we will discuss how to implement the service contract, the front-end and the back-end, and explain all the basic components and design patterns implemented and/or supported by the framework. This part of the tutorial will be completed with a simple yet working version of the MasterMind Game and [a review on the design and implementation so far](https://github.com/wimvangool/Kingo/wiki/Tutorial-Review).

The tutorial will then continue by improving the implementation of the domain by leveraging the tactical design patterns of DDD. In this part, you will be learning how to implement a Domain Model with [aggregates and repositories](https://github.com/wimvangool/Kingo/wiki/Introduction-to-the-AggregateRoot-and-Repository-classes).   

Next, we will be focusing on [how to publish events to an external service-bus](https://github.com/wimvangool/Kingo/wiki/Introduction-to-the-MicroServiceBus-class) such as Azure Service Bus and also how to subscribe to (events published on) the service-bus - still using the MasterMind Game as an example.

After this, we will head into more advanced patterns by explaining how one could refactor/implement the whole domain using an Event-Store as a backing store, also known as [Event-Sourcing](https://github.com/wimvangool/Kingo/wiki/Leveraging-the-AggregateRoot-and-Repository-classes-for-Event-Sourcing).

In the last section of the tutorial, we will go into versioning - that is, how to version your [service contract](https://github.com/wimvangool/Kingo/wiki/Service-Contract-Versioning) _and_ your [service data](https://github.com/wimvangool/Kingo/wiki/Service-Data-Versioning) (the latter being especially helpful if you use an Event-Store).

When completing the entire tutorial, you will have covered about 90% - 95% of the capabilities and features of the Kingo framework. The final parts of the framework are discussed separately as tips, tricks & hidden gems. 