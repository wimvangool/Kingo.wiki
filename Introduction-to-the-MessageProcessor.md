In today's enterprise application development, developers are flooded with patterns, practices, different types of architectures, and so on. No matter which patterns or architecture is eventually picked, implementation of these systems eventually boils down to creating two types of components: front-end components and back-end components.

Front-end components are, by definition, meant to let a user interact with a system, whereas back-end components are typically pure digital-to-digital devices. Surely, there are different _types_ of back-end components, such a process services, data services and what have you. However, technically speaking, all these back-end components simply receive messages from certain parts of a system and perform tasks accordingly, possibly sending new messages to yet other parts of the system.

When you look closely at what back-end services typically do when receiving commands or events, then you'll notice virtually any message is handled something along the following lines:

1. Message is received and the appropriate function to handle the message is called.
2. A bunch of data is collected from one or more data sources.
3. Some business logic is executed.
4. Some data is stored back on disk or send over the network to other parts of the system.

Although this is, of course, an overly simplified view of what might happen when handling a message, it basically covers the happy flow of 99% of your use cases. The MessageProcessor was specifically designed to implement that part of your back-end components that handle incoming commands and events by:

1. resolving the right handlers, while
2. injecting the dependencies used to retrieve all necessary data, and then
3. letting your code execute the business logic, where-after
4. all changes are automatically flushed if required.

All this can be achieved without demanding any type of infrastructure other than the .NET framework itself. The total list of features can be summarized as follows:

* Implement custom message handlers that listen to an external or internal message bus.
* Implement your own custom pipeline that is automatically executed each time a message is handled.
* Let all dependencies of your handlers or other infrastructural components be automatically registered with and then resolved by your dependency injection framework of choice (or implement you own). At the time of writing, Unity is supported out-of-the-box (available as separate component), but more will be provided for you in the future.
* Let your infrastructural components enlist themselves in the active unit of work, such that they are automatically flushed when all work has been completed without error. When multiple components are enlisted, they can even be flushed in parallel, all this while being transaction-aware.

Much of the implementation of the framework is based on the thoughts and patterns described on blogs and in books, especially in the area of Domain Driven Design and CQRS. I owe credits to everybody in the community that helped me gain valuable insights and provided code samples to tackle complex problems very elegantly.






