Documentation is still underway. I'm in the process of writing this documentation and some explanatory samples and tutorials. I expect to add a basic set of guidance in the upcoming weeks.

February 5th, 2019.

---
Welcome to the **Kingo** Wiki! Here you will hopefully find all information about the design principals of the framework and the guidance you need to start using the framework in your projects. We try hard to keep this documentation up-to-date, but if you miss something or have any other questions, please just send me an [e-mail](vangool.w+kingo@gmail.com).

If you are new to this place, I encourage you to first read [the introduction and reading guide](https://github.com/wimvangool/Kingo/wiki/Introduction-and-Reading-Guide) of this Wiki, so that you can quickly find your way around here.

### Evolution of Service-Oriented Architectures

- [SOA 1.0: From Applications to Service-Orientation](https://github.com/wimvangool/Kingo/wiki/SOA-1.0)
- [SOA 2.0: Moving towards Scalable Architectures](https://github.com/wimvangool/Kingo/wiki/SOA-2.0)
- [SOA 2.5: MicroServices and other new Technologies](https://github.com/wimvangool/Kingo/wiki/SOA-2.5)

### MicroService Design

- [Contract & Behavior](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior)
- [Implementation & Structure](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure)
  
### MicroService Development Strategy

- [MicroService Development Process in a Nutshell](https://github.com/wimvangool/Kingo/wiki/MicroService-Development-Process)
- [Step 1 - Creating a simple Technical Design](https://github.com/wimvangool/Kingo/wiki/Step-1-Creating-a-Technical-Design)
- [Step 2 - Implementing the Business Logic Layer](https://github.com/wimvangool/Kingo/wiki/Step-2-Implementing-the-Business-Logic-Layer)
- [Step 3 - Implementing the Data Access Layer](https://github.com/wimvangool/Kingo/wiki/Step-3-Implementing-the-Data-Access-Layer)
- [Step 4 - Implementing the Endpoint Layer](https://github.com/wimvangool/Kingo/wiki/Step-4-Implementing-the-Endpoint-Layer)
- [Step 5 - Implementing the Presentation Layer](https://github.com/wimvangool/Kingo/wiki/Step-5-Implementing-the-Presentation-Layer)
- [Step 6 - Deploying your Service](https://github.com/wimvangool/Kingo/wiki/Step-6-Deploying-your-Service)

### Getting Started: Building a simple MicroService

- [Tutorial Introduction: Building a MasterMind Game](https://github.com/wimvangool/Kingo/wiki/Tutorial-Introduction)
- _[Setting up your Visual Studio Solution](https://github.com/wimvangool/Kingo/wiki/Setting-up-Visual-Studio-Solution)_
- _[Adding test-projects to the Solution](https://github.com/wimvangool/Kingo/wiki/Adding-Test-Projects-to-the-Solution)_

##### Feature A: Starting and Quitting a Game

- [Design & Specification](https://github.com/wimvangool/Kingo/wiki/Feature-A-Design-and-Specification)
- Step 1: Implementing & Testing the **Contract**   
  * _Adding & Implementing the Commands and Events_
  * _Adding & Implementing the Request and Response_
- Step 2: Implementing & Testing the **Business Logic Layer**      
  * _Adding & Implementing the BusinessLogicTestRunner_
  * _Adding & Implementing the StartGameHandler_
  * _Adding & Implementing the QuitGameHandler_
  * Error Handling with the MicroProcessor
  * _Extending our Test Suite with Alternate Flows_ 
- Step 3: Implementing & Testing the Data Access Layer    
  * _Adding & Implementing the DataAccessTestRunner_
  * _Adding & Implementing the GameRepository_
  * _Adding & Implementing the GetGameStatusQuery_
- Step 4: The Endpoint Layer
  * Implementing & Testing the Endpoint Layer
  * _Adding & Implementing the EndpointTestRunner_ 
  * _Adding & Implementing the GameController_
  * Configuring the MicroProcessor
  * Understanding the MicroProcessor Pipeline
  * _Adding Validation & Logging to the Pipeline_
- Step 5: The Presentation Layer
  * Implementing & Testing the Presentation Layer
  * _Adding & Implementing the GameControllerProxy_
  * _Adding & Implementing the GameConsole_

##### Feature B: Entering a Code

- [Design & Specification](https://github.com/wimvangool/Kingo/wiki/Feature-B-Design-and-Specification)
- Step 1: Extending the Contract
- Step 2: Extending the Business Logic Layer
- Step 3: Extending the Data Access Layer
- Step 4: Extending the Endpoint Layer
- Step 5: Extending the Presentation Layer

##### Feature C: Winning or Losing the Game

- [Design & Specification](https://github.com/wimvangool/Kingo/wiki/Feature-C-Design-and-Specification)
- Step 1: Extending the Contract
- Step 2: Extending the Business Logic Layer
- Step 3: Extending the Data Access Layer
- Step 4: Extending the Endpoint Layer
- Step 5: Extending the Presentation Layer

##### Feature D: Adding scores and high-scores

- [Design & Specification](https://github.com/wimvangool/Kingo/wiki/Feature-D-Design-and-Specification)
- Step 1: Extending the Contract
- Step 2: Extending the Business Logic Layer
- Step 3: Extending the Data Access Layer
- Step 4: Extending the Endpoint Layer
- Step 5: Extending the Presentation Layer

##### Review

- [Review of current process and design](https://github.com/wimvangool/Kingo/wiki/Tutorial-Review)

### Improving our Domain Model with Aggregates & Repositories

- [Introduction to the **AggregateRoot** and **Repository** base classes](https://github.com/wimvangool/Kingo/wiki/Introduction-to-the-AggregateRoot-and-Repository-classes)
- _Refactoring the Game class_
- _Refactoring the GameRepository_

### Publishing & Subscribing to Events with the MicroServiceBus

- [Introduction to the **MicroServiceBus** base class](https://github.com/wimvangool/Kingo/wiki/Introduction-to-the-MicroServiceBus-class)
- _Publishing Events to Azure Service Bus_
- _Subscribing to Events from Azure Service Bus_

### Event-Sourcing your MicroServices

- [Leveraging the **AggregateRoot** and **Repository** classes for Event-Sourced Aggregates](https://github.com/wimvangool/Kingo/wiki/Leveraging-the-AggregateRoot-and-Repository-classes-for-Event-Sourcing)
- _Refactoring the Game class_
- _Refactoring the GameRepository_
- _Refactoring our database: building an Event-Store in SQL Server_

### Versioning

- [Versioning your Service Contract](https://github.com/wimvangool/Kingo/wiki/Service-Contract-Versioning)
- [Versioning your Service Data](https://github.com/wimvangool/Kingo/wiki/Service-Data-Versioning)


