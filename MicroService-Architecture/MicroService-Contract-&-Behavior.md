On the [previous page](https://github.com/wimvangool/Kingo/wiki/MicroService-Components-&-Integration) we introduced the **service contract** as one of the main components of a service. On this page, we are going to dive deeper into the contract and explain what it typically contains and how it is implemented. We will then describe which types of messages exist and how services typically process them. 

### The Service Contract
  
The contract of a service is a set of libraries that contain all **messages** that can either be **sent** or **received** by that service. There are basically **four types of messages** that can be defined inside a contract:

- **Commands**, which represent a **request** to perform a specific operation (i.e. execute business logic/mutate data).
- **Events**, which represent an occurrence of some sort (i.e. an operation that has been performed, a timer that has gone off, etc).
- **Queries**, which are read-operations on a service that are actually represented by **Request**/**Response**-message pairs where the **Request**-message contains the **parameters** of the Query, and the **Response**-message contains the **result** of the query.

As we will discuss later in more detail, every **request**-message that is consumed by a service (i.e. the Commands and Queries), need to be **validated** by the service before it will process it. When a message is **validated**, the service basically checks whether or not the message contains all the required data and whether or not that data is valid (i.e. contains sensible values, such as an age that is not negative or a start- and end-date forming a valid period).

It is encouraged to include all **validation logic** into the service contract along with the messages, because the two are intimately related. Moreover, by putting the validation logic into the same library, consumers of your contract can (re)use this validation-logic to validate each message (e.g. a Command) before they send it to your service.

Aside from the messages and their validation logic, a service contract can also contain **interfaces** and **proxies** that are helpful for clients and other services to connect and talk to your service's **api**. When doing so, it may be helpful to put these components in a different library, separate from the message-library, so that consumers that only need a reference to your message-library don't require a reference to your proxies and all the possible infrastructural libraries and dependencies that come with it. As such, a service contract is typically implemented as follows:

- One library containing all messages and their validation logic.
- One library containing all interfaces and proxies of your api.
  
![Service Contract](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Service-Contract.png)

### Processing Commands

**Commands** are messages that represent a **request** to a service to perform a specific (business) operation. These operations usually involve **mutation** of data and saving/committing those changes back to the database (or wherever that data is stored). The code that performs those changes to the data is called the **business logic** of a service. (Along the same lines, the **rules** that serve to check whether or not the mutations are allowed are typically called the **business rules**).

The **naming convention for Commands** is **_Verb-Noun_-Command** (without the dashes). Typical examples are:

- PlaceOrderCommand
- RegisterUserCommand
- StartChatCommand

In an event-driven system, if a Command is processed successfully, any changes in the system are not only persisted back to the data-store of that service, but they are also **published as a set of events**. Each event then typically **reflects one specific change or mutation** of a specific entity in the system (e.g. **OrderPlacedEvent**), but it can also represent other events of interest to the business that do not necessarily reflect a data-change (e.g. **OrderConfirmationEmailSent**).

If we look at a service as a **black box** or simple **state machine**, then we can depict this behavior as follows:

![Command Processor](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/CommandProcessor.png)

Of course, Commands can also **fail**. If for some reason the command cannot not be processed, the service will **return an error**. Reasons for returning an error are when...

- the sender or user is **not authorized** to execute the command,
- the command self is **invalid** (e.g. required fields are missing) or
- a **business rule was violated** while processing the command.
 
In all such cases, no mutations are performed and no events are published. This can be depicted as follows:

![Command Processor Error](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/CommandProcessor-Error.png)

Note that returning errors works well if Commands are sent **synchronously**, so that the sender of that command can receive and act upon the returned error. A typical use case of this is when a Command is sent from a **web-client** by a **http-request** and then receives back a **http-response** from the service with status-code **400 (Bad Request)**. The client could then, for example, show an error to the user and let the user fix the error, if possible.

If Commands are sent and processed **asynchronously**, however, returning errors makes much less sense, because in this case the sender is not able to receive and see the error. This is why the sender of a Command, especially when a Command is being sent and handled asynchronously, should be pretty confident that the Command can be handled without error, or else the sender may assume the Command was processed successfully while in reality it was not. You would not, for example, want to show a message in the UI to a user that his order was placed successfully while in the background his order was denied (although there are ways to fix these kinds of problems by giving this customer a discount for his next order, for example, so he may forgive the mistake on our part).

Alternatively, instead of returning errors, services may also just **publish some other, specific events** in cases where something doesn't exactly go according to plan. For example, suppose a service has a business rule that customers are only allowed to place **one order a day**, and some customer attempts to place a second order on one day. Normally, this would violate that business rule and the service would return an error for this command. However, we could also just process the Command and publish an event like **OrderDeniedEvent**, indicating that a **PlaceOrderCommand** came in but was denied for some reason. This design also makes it possible for other services to act upon this 'error' or failure to process an order  (instead of only the sender of the command).  

### Processing Events

**Events** are messages that represent a specific **change**, **fact** or other **occurrence of interest** in the system. Events are most commonly used to represent the outcome of a business operation, reflecting the changes made in the system. For example, while processing a **PlaceOrderCommand**, the service may publish an **OrderPlacedEvent** as a result, indicating a new order has been placed (i.e. **added** to the system).

The **naming convention for Events** is **_Noun-Verb_-Command** in passed tense, (without the dashes). Typical examples are:

- OrderPlacedCommand
- UserRegisteredCommand
- ChatStartedCommand 

So Events can be triggered by Commands, but Events themselves can also trigger operations that produce even more Events - either in the service that published the first event, or in other services. Suppose, for example, than an **OrderService** publishes the **OrderPlacedEvent**, then an **EmailService** may handle this event by sending an e-mail to the customer and publish an **OrderConfirmationEmailSentEvent**:

![Choreography Flow](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Choreography-Flow.png) 

> This mechanism is at the heart of event-driven systems, where each service can publish and subscribe to events independently. As such, **business processes** are implemented implicitly [through choreography](https://github.com/wimvangool/Kingo/wiki/SOA-2.0#Asynchronous-by-default) instead of implemented explicitly in separate services, coordinating the whole thing. It is also what makes services inherently **run-time independent** from each other.

Although both Commands and Events can trigger business logic and changes in the system, there is, however, one **major difference** between processing Commands and Events: whereas Commands may **fail** (that is, be denied **by design**), Events **cannot fail**. The reason for this is that Commands represent a **request**, and requests can be denied for reasons mentioned above (authorization, validation or business rules). Events, on the other hand, represent a simple **fact** or **change**, and so a service can _choose_ to act upon that Event, but it wouldn't make sense for a service to return an error or deliberately throw an exception while processing an Event. Consequently, a service can either perform certain operations and publish new Events as a result, or just do nothing when processing an Event:

![Event Processor](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/EventProcessor.png)

### Processing Queries

**Queries** are the **read-operations** of a service. Where Commands and Events may trigger business operations and changes in a system, queries **just retrieve data** and are **not allowed to make any changes in the system**. _Should_ a query make changes in the system, it is called a _side-effect_ - and this is thoroughly discouraged because it complicates design and may lead to unwanted consequences in the system.

> Note that when we talk about _changes in the system_, we typically mean the **business data** that is being managed and protected by our **business rules**. Logging, tracing and all other sorts of meta-data operations are always allowed to write to their logs or databases while Queries are executed or any other operation is being performed a service.  

As mentioned above, every query is represented by a (optional) **Request**-message and a **Response**-message in the contract of a service. Since queries are not allowed to make any changes, a service will also **never publish any Events** when it executes a Query. As such, Queries are very simple operations on a service-level:

![Query Processor](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/QueryProcessor.png)

However, just as Commands, Queries represent a **request**, so they can **fail** for almost the same reasons a Command can fail:

- The sender or user **is not authorized** to execute the query, or
- The request of the query **is not valid**.

![Query Processor Error](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/QueryProcessor-Error.png)

Note that since queries do not trigger any business logic, they cannot fail for a business rule violation. In addition, Queries are typically implemented in such way that the data returned in the Response **is filtered** based on the rights, roles or claims a user has, instead of returning an error. For example, suppose I am logged into a web-shop and I navigate to **https://www.thewebshop.com/Orders** to see all the orders I have placed in the past. Instead of returning all orders in the system, it will **filter the orders** based on my account and just _leave out_ the orders I am not supposed to see. As such, returning errors from Queries is much less common than from Commands. That being said, its still possible and the sender or client should be aware of that.

Lastly, another difference between Commands and Queries is that Queries **can only be executed synchronously**, because they always return a **Response**, and so it would not make sense to execute them asynchronously.

### Functional versus Technical Errors 

So far, we've talked about the possibility that Commands and Queries may fail **for functional reasons**, in which
case services return an error to the sender of that request. These types of errors are known as **Functional Errors**, and they are returned **by design**. However, there are also many things that can go wrong while processing a Command, Event or Query that we cannot reasonably foresee - things that are typically concerned with the infrastructure, platform or network the software is running on. Examples of such errors are:

- Network failures, preventing your service to connect to its database, publish its events or query other services.
- Insufficient memory (either in RAM or on disk).
- Memory or disk failures.
- Problems related to the operating system, resulting in a sudden shutdown of our service.

These kinds of errors are known as **Technical Errors**, and they can occur anywhere and anytime. Since we, as application developers, have no control over them, the only thing we can do is handle them as gracefully as possible and make sure we do everything in our power to protect the integrity of our data (e.g. making backups of and use transactions where possible). When a **Technical Error** occurs, all the service can do is attempt to roll back all the changes it made so far and return a technical error to the sender of the message, if possible. (Using the **http-protocol**, that would be a **500 (Internal Server Error)** response, for example.)

From a client's perspective, when a service returns a technical error, all it can do is re-attempt to send the request in the hope it will be processed successfully the second of third time. If the message is sent asynchronously, such as with Events, for example, it is usually delivered through some sort of **persistent queue** that keeps a copy of the message until it is processed successfully by the service. In these cases, when the service fails with a technical error, the message is simply placed back in this queue and redelivered later.

It is common in these scenarios to configure some sort of **retry-policy** so that messages are redelivered at most **N** times, and if still unsuccessful, are then **dead-lettered** (i.e. placed in a **dead-letter queue**), so that when a service fails completely or is unavailable for a considerable amount of time, the infrastructure is not spending all its resources on redelivering the same messages over and over again. Once a message gets **dead-lettered**, manual intervention is typically required. What typically happens in these cases is that the failure of the service gets investigated, gets fixed, and once the service is up and running again, all dead-lettered messages are moved back to their original queue, so that the service can start processing them normally again (and no information is lost).

So now that we have a general idea about the black box behavior of a service, [let's zoom in on its internal structure](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure).



     



