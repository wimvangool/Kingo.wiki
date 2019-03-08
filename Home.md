Documentation is still underway. I'm in the process of writing this documentation and some explanatory samples and tutorials. I expect to add a basic set of guidance in the upcoming weeks.

February 5th, 2019.

---
Welcome to the **Kingo** Wiki! Here you will hopefully find all information about the design principals of the framework and the guidance you need to start using the framework in your projects. We try hard to keep this documentation up-to-date, but if you miss something or have any other questions, please just send me an [e-mail](vangool.w+kingo@gmail.com).

### Introduction & Reading Guide

This Wiki serves both as a theoretical and practical guide on how to design, implement and test MicroServices with the Kingo framework. To sketch a little context on how this framework came to be and what my motivation was to implement it, I've written a little  article about the **Evolution of Service-Oriented Architectures**, completely from my own perspective and by no means complete - just for the interested reader.

After this introduction, the majority of the Wiki explains my view on MicroService Development by guiding you through the process of actually implementing one. In this tutorial, we will be building a simple, console-based MasterMind Game, which will be implemented as a single MicroService.

In each step of the tutorial, I will often start out with a bit of theory and fundamentals - the rationale behind my approach - and then show how that theory can be applied in practice using the (components of) the Kingo framework.

The tutorial starts with describing the structure and behavior of a MicroService as a whole and gets you running by setting up a new Visual Studio Solution according to mindset of the framework, containing the global structure of the service.

With the service architecture in place, we take a closer look to the implementation of features and how to test them. While adding one feature after another, we will discuss how to implement the service contract, the front-end and the back-end, and explain all the basic components and design patterns implemented and/or supported by the framework. This part of the tutorial will be completed with a simple yet working version of the MasterMind Game and a review on the design and implementation so far.

The tutorial will then continue by improving the implementation of the domain by leveraging the tactical design patterns of DDD. In this part, you will be learning how to implement a Domain Model with aggregates and repositories.   

Next, we will be focusing on how to publish events to an external service-bus such as Azure Service Bus and also how to subscribe to (events published on) the service-bus - still using the MasterMind Game as an example.

After this, we will head into more advanced patterns by explaining how one could refactor/implement the whole domain using an Event-Store as a backing store, also known as Event-Sourcing.

In the last section of the tutorial, we will go into versioning - that is, how to version your service contract _and_ your data (the latter being especially helpful if you use an Event-Store).

When completing the entire tutorial, you will have covered about 90% - 95% of the capabilities and features of the Kingo framework. The final parts of the framework are discussed separately as tips, tricks & hidden gems.  

### Evolution of Service-Oriented Architectures

- [SOA 1.0: From Applications to Service-Orientation](https://github.com/wimvangool/Kingo/wiki/SOA-1.0)
- [SOA 2.0: Moving towards Scalable Architectures](https://github.com/wimvangool/Kingo/wiki/SOA-2.0)
- [SOA 2.5: MicroServices and other new Technologies](https://github.com/wimvangool/Kingo/wiki/SOA-2.5)

### Getting Started: Building a simple MicroService

- [Tutorial Introduction: Building a MasterMind Game](https://github.com/wimvangool/Kingo/wiki/Tutorial-Introduction)

##### MicroService Design

- [Contract & Behavior](https://github.com/wimvangool/Kingo/wiki/A1-MicroService-Contract-&-Behavior)
- [Implementation & Structure](https://github.com/wimvangool/Kingo/wiki/A2-MicroService-Implementation-&-Structure)
- _[Setting up your Visual Studio Solution](https://github.com/wimvangool/Kingo/wiki/A3-Setting-up-Visual-Studio-Solution)_
  
##### MicroService Realization & Testing

- The Purpose of Testing
- Defining the Test Pyramid

- Feature A: Starting and Quitting a Game
  * Design & Specification
  * Step 1: Implementing & Testing the **Contract**   
    - _Adding & Implementing the Commands and Events_
    - _Adding & Implementing the Request and Response_
  * Step 2: Implementing & Testing the **Business Logic Layer**      
    - _Adding & Implementing the BusinessLogicTestRunner_
    - _Adding & Implementing the StartGameHandler_
    - _Adding & Implementing the QuitGameHandler_
    - Error Handling with the MicroProcessor
    - _Extending our Test Suite with Alternate Flows_ 
  * Step 3: Implementing & Testing the Data Access Layer    
    - _Adding & Implementing the DataAccessTestRunner_
    - _Adding & Implementing the GameRepository_
    - _Adding & Implementing the GetGameStatusQuery_
  * Step 4: The Endpoint Layer
    - Implementing & Testing the Endpoint Layer
    - _Adding & Implementing the EndpointTestRunner_ 
    - _Adding & Implementing the GameController_
    - Configuring the MicroProcessor
    - Understanding the MicroProcessor Pipeline
    - _Adding Validation & Logging to the Pipeline_
  * Step 5: The Presentation Layer
    - Implementing & Testing the Presentation Layer
    - _Adding & Implementing the GameControllerProxy_
    - _Adding & Implementing the GameConsole_

- Feature B: Entering a Code
  * Design & Specification
  * Step 1: Extending the Contract
  * Step 2: Extending the Business Logic Layer
  * Step 3: Extending the Data Access Layer
  * Step 4: Extending the Endpoint Layer
  * Step 5: Extending the Presentation Layer

- Feature C: Winning or Losing the Game
  * Design & Specification
  * Step 1: Extending the Contract
  * Step 2: Extending the Business Logic Layer
  * Step 3: Extending the Data Access Layer
  * Step 4: Extending the Endpoint Layer
  * Step 5: Extending the Presentation Layer

- Feature D: Adding scores and high-scores
  * Design & Specification
  * Step 1: Extending the Contract
  * Step 2: Extending the Business Logic Layer
  * Step 3: Extending the Data Access Layer
  * Step 4: Extending the Endpoint Layer
  * Step 5: Extending the Presentation Layer

- Review of current process and design

### Improving our Domain Model with Aggregates & Repositories

- Introduction to the **AggregateRoot** and **Repository** base classes
- _Refactoring the Game class_
- _Refactoring the GameRepository_

### Publishing & Subscribing to Events with the MicroServiceBus

- Introduction to the **MicroServiceBus** base class
- _Publishing Events to Azure Service Bus_
- _Subscribing to Events from Azure Service Bus_

### Event-Sourcing your MicroServices

- Leveraging the **AggregateRoot** and **Repository** classes for Event-Sourced Aggregates
- _Refactoring the Game class_
- _Refactoring the GameRepository_
- _Refactoring our database: building an Event-Store in SQL Server_

### Versioning

- Versioning your Contract and API
- Versioning your Data


