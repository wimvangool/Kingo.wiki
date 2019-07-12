On the [previous page](https://github.com/wimvangool/Kingo/wiki/MicroService-Components-&-Integration) we introduced the **service contract** as one of the main components of a service. On this page, we are going to dive deeper into the contract and explain what it typically contains and how it is implemented. We will then describe which types of messages exist and how services typically process them. 

### The Service Contract
  
The contract of a service is a set of libraries that contain all **messages** that can either be **sent** or **received** by that service. There are basically **four types of messages** that can be defined inside a contract:

- **Commands**, which represent a **request** to perform a specific operation (i.e. execute business logic/mutate data).
- **Events**, which represent a **change** or **fact of interest** in the system (i.e. an operation that has been performed, a timer that has gone off, etc).
- **Queries**, which are read-operations on a service that are actually represented by **Request**/**Response**-message pairs where...
  - the **Request**-message contains the **parameters** of the Query, and...
  - the **Response**-message contains the **result** of the query.

As we will discuss later in more detail, every **request**-message that is consumed by a service (i.e. the Commands and Request-message of a Query) needs to be **validated** by the service before it will process it. When a message is **validated**, the service basically checks whether or not the message contains all the required data and whether or not that data is valid (i.e. contains sensible values, such as an age that is not negative or a start- and end-date forming a valid period).

Message validation is typically implemented by declaring or programming **constraints** on the properties of a message. It is encouraged to include all **validation-constraints** into the service contract along with the messages, because the two are intimately related. Moreover, by putting the validation-constraints into the same library, consumers of your contract can pre-validate each message (e.g. a Command) before they send it to your service.

> Note that more often than not, validation-constraints are declared on the properties of a message by **validation-attributes**, which automatically binds these constraints to the messages.

Aside from the messages and their validation-constraints, a service contract can also contain **interfaces** and **proxies** that are helpful for clients and other services to connect and talk to your service's **api**. When doing so, it may be helpful to put these components in a different library, separate from the message-library, so that consumers that only need a reference to your message-library don't require a reference to your proxies and all the possible infrastructural libraries and dependencies that come with it. As such, a service contract is typically implemented as follows:

- One library containing all messages and their validation logic.
- One library containing all interfaces and proxies of your api.
  
![Service Contract](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Service-Contract.png)

### Processing Commands

**Commands** are messages that represent a **request** to a service to perform a specific (business) operation. These operations usually **mutate** some data and save those changes back to a database (or to whatever storage is used). The code that performs those changes to the data is called the **business logic** of a service. (Along the same lines, the **rules** that serve to check whether or not the mutations are allowed are typically called the **business rules**).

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

**Events** are messages that represent a specific **change**, **fact** or other **occurrence of interest** in the system. As explained previously, Events are most commonly used to represent the outcome of a business operation, reflecting the changes made in the system. For example, while processing a **PlaceOrderCommand**, the service may publish an **OrderPlacedEvent** as a result, indicating a new order has been placed (i.e. **added** to the system).

The **naming convention for Events** is **_Noun-Verb_-Command** in passed tense, (without the dashes). Typical examples are:

- OrderPlacedCommand
- UserRegisteredCommand
- ChatStartedCommand 

So Events can be triggered by Commands, but Events themselves can also trigger operations that produce even more Events. Suppose, for example, that an **OrderService** publishes the **OrderPlacedEvent**, then an **EmailService** may handle this event by sending an e-mail to the customer. The operation may produce yet another event, such as the an **OrderConfirmationEmailSentEvent**:

![Choreography Flow](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Choreography-Flow.png) 

> This mechanism is at the heart of event-driven systems, where each service can publish and subscribe to events independently. As such, **business processes** are implemented implicitly [through choreography](https://github.com/wimvangool/Kingo/wiki/SOA-2.0#Asynchronous-by-default) instead of implemented explicitly in separate services, coordinating the whole thing. It is also what makes services inherently **run-time independent** from each other.

Although both Commands and Events can trigger operations and changes in the system, there is, however, one **major difference** between processing Commands and Events: Commands **can fail** because of failed **authorization**, **validation** or **business rule** as described earlier, whereas Events **cannot fail** in such a way. The reason for this is that Commands represent a **request**, and **requests can be denied**. Events, on the other hand, represent a simple **fact** or **change** in the system, and as we know, **facts cannot be denied** (or at least it doesn't make any sense to do so). In other words, services never return a functional error when processing an Event. What services can do, however, is choose to **ignore** an event if circumstances no longer require to make further changes in the system. In short, a service can either perform certain operations and publish new Events as a result, or just do nothing when processing an Event:

![Event Processor](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/EventProcessor.png)

### Processing Queries

**Queries** represent **read-operations** of a service. Where Commands and Events may trigger business operations and changes in a system, queries **just retrieve data** and are **not allowed to make any changes in the system**. Note that when we talk about _changes in the system_, we typically mean mutating the **business data** that is being managed and protected by our **business rules** - writing to logs, tracing the flow of operations or profiling an application is always allowed.   

When processing a Query, a service actually processes the **Request** of that Query and, if all goes right, simply returns the **Response**: 

![Query Processor](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/QueryProcessor.png)

Since no mutations are performed, a service will **not publish any Events** when it executes a Query. (Again, an exception is made for Events that represent meta-data meant for monitoring the system.) 

Queries can, however, **fail** (i.e. be **denied**) like Commands can, because just as with Commands they represent a **request**. The only difference with Commands is that Queries do not execute business rules, so can not fail for that reason, but only for the following reasons:

- The sender or user **is not authorized** to execute the query, or
- The request of the query **is not valid**.

![Query Processor Error](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/QueryProcessor-Error.png)

Another difference between Commands and Queries is that Queries **can only be executed synchronously**, whereas Commands can be executed synchronously or asynchronously, depending on context and preference. The reason that Queries can only be executed synchronously is that the sender of the **Request** is expecting an immediate **Response**, and so the sender must wait for the Query to complete and receive that response from the service.

> The seasoned engineer may argue that for long-running Queries, a service may actually execute a Query asynchronously by preparing or building a Response and then publish that Response on a service-bus, for example. This would allow the sender of the Request to simply receive the Response at the moment it is ready instead of having to actively wait for it. Although such flow might, in some situations, be a viable option, I would argue that this design can no longer be called a Query but is rather a specific Command/Event-scenario.  

### Functional versus Technical Errors 

So far, we've talked about the possibility that requests (i.e. Command and Queries) may **fail** because authorization, validation or a business rule failed. When a service denies a request for such reason, we are talking about a **functional error**. Functional errors are, generally speaking, errors that are returned **by design**. This means that these errors are actually **part of the functional specification** of a service.

However, there are also many things that can go wrong while processing any type of message that are not part of the functional specification. Examples of such errors are:

- Network failures, preventing your service to connect to its database, publish its events or query other services.
- Insufficient memory (either in RAM or on disk).
- Memory or disk failures.
- Problems related to the operating system, resulting in a sudden shutdown of our service.

These kinds of errors are known as **technical errors**, and they can basically occur at any place and at any time on your system. Since we, as application developers, have no control over them, the only thing we can do is handle them as gracefully as possible. This implies that, when a technical error occurs while a message is being processed, a service must make sure it protects the integrity of its data (e.g. by rolling back a running transaction), log the error details and return an appropriate error to the sender of that message, if possible. For web api's, the appropriate error code to return is **500 (Internal Server Error)** or a more specific code in the **5xx**-range if it applies.

From a client's perspective, when a service returns a technical error, all it can do is re-attempt to send the request in the hope it will be processed successfully the second or the third time. If the message is handled asynchronously (e.g. when handling an Event), it is usually delivered through some sort of **persistent queue** that keeps a copy of the message until it is processed successfully by the service. In these cases, when the service fails with a technical error, the message is simply placed back in this queue and redelivered later.

When the sender of a message receives back a technical error code from a service, it may choose to retry sending that message a few times until the operation succeeds. The reason why this may actually work is that some unexpected problems, such as glitches in a network connection or temporary unavailability of a resource, can actually be very short-lived and solved within the next second or so. Unfortunately, other problems may actually require an administrator (crashed disk) or developer (bug) to fix, and consecutive retry attempts will then also fail, which is why retry-policies should be configured to retry only a fixed number of times - otherwise your are only wasting resources or are, quite possibly, making things worse by flooding a service with the same message(s) again and again.

A better way to handle this situation, if you don't want your message to be lost because the service keeps failing to process it, is to persist the message and retry once the problem has been solved. This strategy is actually used by most message brokers, which will put your message(s) into a **dead-letter queue** if the service keeps returning errors when trying to process it, giving you the opportunity to move back those messages to the main processing queue once the service is fixed.

This concludes our analysis of a MicroService's behavior when looking at it as a **black box**, [which paves the way to go looking at its internal structure](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure).



     



