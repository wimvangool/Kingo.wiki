[<< Contract & Behavior of a MicroService](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior)

In [Part I](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior) of this series, we talked about the main components of service. We then dived into the service contract and the externally visible behavior of a service by looking at the service's implementation as a message-in/message-out **black box** or **state machine**.

![Service Components](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Service-Components.png)

On this page, Part II, we will look at the **internal structure** of the **Implementation**-component of a MicroService and explain the responsibilities of each layer, its internal components and their relationships with one another. Finally, in [Part III](https://github.com/wimvangool/Kingo/wiki/Setting-up-Visual-Studio-Solution), we will be implementing this architecture in Visual Studio to get our work on the MasterMind Game started.

### The Onion Architecture

The primary design or architecture of a MicroService is a **layered architecture**, where each layer...

- has a **specific responsibility**,
- contains **specific components**, and
- has **specific dependencies** on other layers.

However, whereas a typical layered architecture would be drawn as a stack of layers, each layer _depending on_ (i.e. referencing) its lower layer(s), the layered architecture of a MicroService is drawn as a **hexagonal layered model**, with the 'lowest' layer at the center and the 'upper layers' encircling the inner layers. Because this architecture looks a bit like a sliced onion showing its rings, its often called the **Onion Architecture**:

![Onion Architecture](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Onion-Architecture.png)

The basic principle of the Onion Architecture is to put the **business logic** at the center and put all code related to infrastructure (e.g. your database(s)) and network-communication (e.g. your API, service-bus, proxies to talk to other services) in the outer layers. The main advantage of this design is that it makes it very easy to (unit) test your **business logic** without requiring to setup any infrastructure, because your business logic does not directly depend on it. As we will see in [the series on testing a MicroService](https://github.com/wimvangool/Kingo/wiki/The-Purpose-of-Testing), you can just replace the outer layers with a **Test Layer** and then slowly work your way to the outer layers when writing automated tests, gradually integrating more layers and components in your tests.  

As depicted in the image above, the back-end of a MicroService has **three** main layers:

- The **[Business Logic Layer](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure#The-Business-Logic-Layer)**, which itself is composed of two more layers:
  - The **Application layer**
  - The **Domain Layer**
- The **[Data Access Layer](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure#The-Data-Access-Layer)**
- The **[Endpoint Layer](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure#The-Endpoint-Layer)**

If you also count the **clients** or **front-end** of a service, then that would be the fourth, outer-most layer of your service, also called the **Presentation Layer**, but we will ignore this layer for the moment, because the **clients** are, by definition, not part of **Implementation** component (back-end) of a service.

In the following paragraphs, we will discuss each layer in more detail.

### The Business Logic Layer

So the **Business Logic Layer** contains the **business logic** of your service - but what does that mean? If we look back to [Part I](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior#Commands), we saw that the business logic of a service in concerned with handling **Commands** and **Events**. While processing these messages, some changes are made to the **data** and some **Events** are published as a result to reflect these changes:

![Command Processor](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/CommandProcessor.png) 

If we zoom into this Business Logic Layer, we can see itself actually consists of two more layers:

- The **Application Layer**, and
- The **Domain Layer**

The **Application Layer** is the layer that will actually **receive** and **handle** the Commands and Events. These will be passed to it by the outer layer(s). The Application Layer contains so-called **MessageHandlers** to perform handle these messages, where each MessageHandler is specialized in handling one (or just a few) specific message(s). Here's a small snippet of how such a MessageHandler could look like when it handles the **PlaceOrderCommand**:

```csharp

public sealed class PlaceOrderHandler : IMessageHandler<PlaceOrderCommand>
{
    public async Task HandleAsync(PlaceOrderCommand message)
    {
        ...
    }
}


```

The **Domain Layer** contains the **Domain Model** of the service, which is, shortly put, a **class-model representation** of the **data** of that service (provided you use an Object-Oriented programming language). The Domain Model itself is typically a collection of so-called **Entities**, where each **Entity** represents one logical unit of data.

> When you are already familiar with Domain-Driven Design, you may think that a Domain Model should be a **Rich Domain Model**, where the Entities (i.e. **Aggregates**) fully encapsulate the data and provide public functions to safely manipulate this data. We will discuss these tactical design patterns of DDD in [another chapter]. For now, we will just assume that the Domain Model is more like the **Anemic Domain Model**, exposing the **data** through getters and setters.

When a MessageHandler receives a message, it typically follows the following common pattern:

1. It loads a part of the **Domain Model** in memory (e.g. one or two Entities).
2. It _manipulates_ the model (i.e. adds, updates or removes Entities).
3. It saves the changes back to the database.
4. It publishes a set of events.

When **loading and saving** Entities, a MessageHandler requires access to the database. However, since the Business Logic Layer has no (direct) access to the database, the MessageHandlers are **injected with** one or more **Repositories** - usually through their constructor - which are components that specialize in loading and saving specific Entities from and to a database (or another persistent data-store):

```csharp

public sealed class PlaceOrderHandler : IMessageHandler<PlaceOrderCommand>
{
    private readonly ICustomerRepository _customers;
    private readonly IOrderRepository _orders;

    publc PlaceOrderHandler(ICustomerRepository customers, IOrderRepository orders)
    {
        _customers = customers ?? throw new ArgumentNullException(nameof(customers));
        _orders = orders ?? throw new ArgumentNullException(nameof(orders));
    }

    public async Task HandleAsync(PlaceOrderCommand message)
    {
        ...
    }
}


```

Note that MessageHandlers only refer to an **abstract representation** of these Repositories: their **interfaces**. These **Repository Interfaces** are declared in the **Domain Layer** along with the **Domain Model**, so that MessageHandlers (i.e. the Application Layer) can reference them. Most Repositories provide at least two methods, one for loading an entity in memory by its **id**, and one for saving it back to the data-store:

```

public interface ICustomerRepository
{
    Task<Customer> GetByIdAsync(Guid customerId);

    Task SaveAsync(Customer customer);
}

```

> The actual **Repository Implementations** are not part of the Business Logic Layer: they are considered **infrastructual components** since they talk to a specific data-store. This little _trick_ where infrastructural components are injected into layers where there should not be any _real_ dependency on the infrastructure is called **[Inversion of Control](https://en.wikipedia.org/wiki/Inversion_of_control)**. 

Besides the **Repositories**, MessageHandlers may also have other dependencies, such as loggers, or a reference to the **service-bus** to be able to publish some events. With all its dependencies in place, our simple **PlaceOrderHandler** could be implemented as follows: 


```csharp

public sealed class PlaceOrderHandler : IMessageHandler<PlaceOrderCommand>
{
    private readonly ICustomerRepository _customers;
    private readonly IOrderRepository _orders;
    private readonly IServiceBus _bus;

    publc PlaceOrderHandler(ICustomerRepository customers, IOrderRepository orders, IServiceBus bus)
    {
        _customers = customers ?? throw new ArgumentNullException(nameof(customers));
        _orders = orders ?? throw new ArgumentNullException(nameof(orders));
        _bus = bus ?? throw new ArgumentNullException(nameof(bus));
    }

    public async Task HandleAsync(PlaceOrderCommand message)
    {
        // 1. Load the Customer into memory.
        var customer = await _customers.GetByIdAsync(message.CustomerId);

        // 2. Place the order.
        var order = customer.PlaceOrder(message.OrderId, message.ShoppingCart);

        // 3. Save the changes.
        await _orders.SaveAsync(order);

        // 4. Publish the required event(s).
        await _bus.PublishAsync(new OrderPlacedEvent(customer.Id, order.Id));
    }
}

```

Each MessageHandler can contain **business logic**, but the Domain Model itself (i.e. its Entities) can **also** contain business logic. Its basically a matter of style, pattern or practice that determines where a specific piece of business logic is implemented. For exampe, in our **PlaceOrderHandler** above, the **Customer** entity contains a **PlaceOrder**-method that creates and returns a new **Order** based on the **OrderId** and **ShoppingCart** that are defined on the **PlaceOrderCommand**. This method may contain some logic (i.e. **business rules**) to check whether or not this customer is allowed to place this order. As a resukt, it could throw an exception if a business rule is violated (e.g. the customer is behind on his payments and should first pay off previous orders before he can place new ones).

In short, the Business Logic Layer and its components can be depicted as follows:

![Business Logic Layer](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer.png) 

### The Data Access Layer

The **Data Access Layer** is the layer directly enclosing the Business Logic Layer. The primary responsibility of the Data Access Layer is to **serve as an abstraction layer** to the service's **own private data stores**. This means that a Data Access Layer **should never** reach out directly to **other services** to get some data, for example.

Fundamentally, this layer performs two tasks to fulfill this responsibility:

1. **Loading and saving** (parts of) the **Domain Model** from and into the service's data-store (typically a database) through **Repositories**.
2. Provide access to plain service data through **Queries**.

#### Repositories

So as mentioned previously, the Data Access Layer contains the actual **Repository Implementations** of the **Repository Interfaces** that are defined in the **Business Logic Layer**. How these Repositories are implemented depends on which kind of data-store(s) you have chosen and which technology or framework you use to read and write the Entities from and back to the data-store.

One of the most common combinations today is to use a [relational database](https://en.wikipedia.org/wiki/Relational_database) together with some [ORM](https://en.wikipedia.org/wiki/Object-relational_mapping). In that case, the Repositories would have a reference to the ORM-framework and each Repository would manage one (main) Entity that has been mapped to one or more tables of the database. There are, however, many more database-types and storage-types possible, such as [Graph Databases](https://en.wikipedia.org/wiki/Graph_database), [Key/Value Stores](https://en.wikipedia.org/wiki/Key-value_database), [Document Databases](https://en.wikipedia.org/wiki/Document-oriented_database) or [Event-Stores](https://en.wikipedia.org/wiki/Event_store). You may even just use **plain files (blobs)** to serialize and deserialize your Domain Model, if desired. Moreover, each Repository/Entity could potentially be stored in a different (type of) database or data-store - you don't have to stick to one data-storage solution for your entire Domain Model (although it is quite common to do so, just because such a hybrid solution should be really well-suited for your service).

An important thing to keep in mind when implementing Repositories is that they should be focused on loading and saving Entities **only**. Preferably, Entities are **only ever loaded** by **id** (primary key) or some sort of **surrogate key**, but never queried based on several different parameters. In addition, Repositories should rarely if ever load more than one Entity into memory at a time. If you need to retrieve a list of Entities, for displaying a list of Entities in the UI, for example, you should use **Queries** for that instead.

Another important thing to note is that, although Repositories are infrastructural components that directly talk to a database or file, it is recommended that you **inject** all _its_ dependencies, such as a piece of configuration, a connection string, a logger or the reference to an ORM framework, into its constructor. The reason for this is that you can then centralize the configuration of all these components into one place and then just inject them everywhere you need them:

```csharp

public sealed class CustomerRepository : ICustomerRepository
{
    private readonly ISqlConnectionFactory _connectionFactory;

    public CustomerRepository(ISqlConnectionFactory connectionFactory)
    {
        _connectionFactory = connectionFactory ?? throw new ArgumentNullException(nameof(connectionFactory)); 
    }

    public async Task<Customer> GetByIdAsync(Guid customerId)
    {
        using (var connection = _connectionFactory.CreateConnection())
        {
            // Read Customer from database.
            ...
        }
    }

    public async Task SaveAsync(Customer customer)
    {
        using (var connection = _connectionFactory.CreateConnection())
        {
            // Save Customer to database.
            ...
        }
    }
}

``` 

#### Queries

**Queries** are the components or functions of a service that simply return a specific data-set, typically requested by a **client** or **other service**. Just like Repositories, Queries are infrastructural components that connect directly to the service's databases, files or other data-stores. However, in contrast to Repositories, Queries are not tied to a specific Entity. As a matter of fact, Queries should **bypass the Domain Model** entirely and not reference any code or components declared in the Business Logic Layer.

In the early days, a typical service would perform any operation, whether it was read or write, through a _central_ Domain Model. In the first few iterations of development, when the service or application was still simple, this would be no problem, and many features were just about adding, updating and showing lists of Entities. However, when things get more complex and features get more elaborate, the Queries get more complex as well, requiring all sorts of grouping, aggregation and projections over the data. In these cases, the Domain Model is no longer suited to express the results of Queries. So if you keep implementing your Queries through your Domain Model, what typically happens is that the clean Domain Model gets polluted with all sorts of extra properties, aggregation- and projection-functions and what not, just to support these more complex queries. If you wait long enough, the entire Domain Model _and_ your Queries become a massively complex, unmaintainable monster.

As such, it is much better to separate Queries from the Domain Model entirely. Whereas the Domain Model is meant as a **write model**, the Queries are designed as **read models**, each optimized for their own purpose.

> The observant reader may have noticed that this is approach is following the basic principle behind [CQRS](https://martinfowler.com/bliki/CQRS.html), the pattern [we discussed earlier](https://github.com/wimvangool/Kingo/wiki/SOA-2.0#CQRS-and-Event-Sourcing): to separate the code that handles **reads** (the **Queries**) from the code that handles **writes** (the **MessageHandlers** and the **Domain Model**).

Queries can be implemented in many ways, but in their basic form, they are just functions with an input (**Request**) and an output (**Response**), both specific to that Query. This is why I'd like to implement each Query as a class, containing one method to execute it. This also opens up the opportunity to inject some dependencies into the constructor of the query, should it need it, similar to how dependencies are injected into Repositories:

```csharp

public sealed class GetOrdersQuery : IQuery<GetOrdersRequest, GetOrdersResponse>
{
    private readonly ISqlConnectionFactory _connectionFactory;

    public GetOrdersQuery(ISqlConnectionFactory connectionFactory)
    {
        _connectionFactory = connectionFactory ?? throw new ArgumentNullException(nameof(connectionFactory)); 
    }

    public async Task<GetOrdersResponse> ExecuteAsync(GetOrdersRequest request)
    {
        using (var connection = _connectionFactory.CreateConnection())
        {
            // Read the orders from the database and return the result.
            ...
        }
    }
}

```

In the example above, the **GetOrdersRequest** and **GetOrdersResponse** are both **messages** that are defined the service's **contract** library. The **GetOrdersRequest** contains all the **parameters** of the query, and **GetOrdersResponse** contains all the requested order-data. Recall that the **GetOrdersResponse** should **not** contain **Order**-entities of the Domain Model, but maintains its own, separate model containing the order-data. This design allows the Domain Model (i.e. the Order entity) and the Query to evolve and optimize themselves separately:

```csharp

public sealed class GetOrdersResponse
{
    public GetOrdersResponse(IEnumerable<OrderData> orders)
    {
        Orders = orders.ToArray();
    }

    public IReadOnlyCollection<OrderData> Orders
    {
        get;
    }
}

```

In conclusion, the Data Access Layer can be depicted as follows:

![Data Access Layer](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Data-Access-Layer.png)

### The Endpoint Layer

The outermost layer of a service's back-end is the **Endpoint Layer**. The Endpoint Layer is like the shell of the back-end, encapsulating and protecting all the internal components of the Data Access Layer and the Business Logic Layer.

Technically, the main responsibility of the Endpoint Layer is to handle all communication with **clients**, **other services** and the **Service-Bus**, both in sending and receiving **messages**. The classes or methods that ultimately receive or send these messages are called **Endpoints**, hence the name of this layer.

The most commonly known _inbound_ Endpoints of a service include API-endpoints (i.e. methods of a Mvc or Restful ApiController) and Endpoints that subscribe to events of a service-bus. **Proxies** are a good example of _outbound_ Endpoints, typically used to send messages to another service's API. The connection to the **Service-Bus** to (physically) publish a service's Events can also be seen as an _outbound_ Endpoint.

#### The Message Pipeline

Next to sending and receiving messages, the Endpoint Layer also has some tasks related to the internal processing of these messages.

First of all, the Endpoint Layer is there to **protect** the service from malicious users or clients. Since its the outermost layer, it is the first line of defense and so it plays an important role in **securing** the service. It does this by always **authorizing** the sender or user that has sent us a message before it does anything else. If the authorization fails, an error is returned as the message is discarded.

Secondly, the Endpoint Layer always **validates** the message. If the message is not valid (e.g. it does not have all the required data or contains senseless values), an error is returned and the message is discarded as well.

> In [Part I](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior#The-Service-Contract), we explained that the **validation logic** of each message should be implemented in the **service contract**; it is the Endpoint Layer, however, that actually _executes_ this logic when it receives a message. This also implies that when a MessageHandler or Query is about to process a Command, Event or Request, it can assume the message is valid, because the Endpoint Layer has already validated it.

In the third step, the Endpoint Layer will either **create and invoke the appropriate MessageHandler** (if the message is a Command or Event), or it will **create and execute the appropriate Query** (if the message is a Request). When creating a **MessageHandler** or **Query**, the Endpoint Layer is responsible for **injecting all necessary dependencies** into these components.

> Note that **[Dependency Injection Frameworks](https://en.wikipedia.org/wiki/Dependency_injection)** have become really popular these days and are typically integrated into the Endpoint Layer to construct (i.e. __resolve__) all components it needs to process the messages it receives.

Finally, the Endpoint Layer will attempt to return the expected results to the sender and/or publish the Events that were published/returned by the Business Logic Layer. In case anything went wrong (that is, either a [**Functional** or **Technical Exception**](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior#Functional-versus-Technical-Errors) was thrown while processing the message), the Endpoint Layer is also responsible for correctly handling that Exception (e.g. by logging it) and making sure the appropriate error (code) is returned to the sender. 

This whole **process** can be modeled as a **pipeline** as shown in the diagram below:      

![Processor Pipeline](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Processor-Pipeline.png)

You should read this diagram as follows:

- A **Client**, other **Service** or the **Service-Bus** sends a message (Command, Events or Request) to a specific Endpoint.
- The message enters the **Exception Handling Stage**, which may log its entry and then forwards it to the next stage.
  * If the next stage returns a successful result, such as a set of Events (published by the Business Logic Layer) or Response (returned by a Query), it simply returns the result to the sender and/or publishes the events on the **Service-Bus**.
  * If the next stage returns a **Functional** (orange) or **Technical Error** (red), it logs the error and translates the internal error into the appropriate error-response for the sender. 
- The message enters the **Authorization Stage** where the sender is authorized.
  * If successful, the message is forwarded to the next stage.
  * If not successful, a **Functional Error** is returned.
- The message enters the **Validation Stage** where the message is validated.
  * If successful, the message is forwarded to the next stage.
  * If not successful, a **Functional Error** is returned.
- The message enters the **Processing Stage**, where either a **MessageHandler** or **Query** is invoked.
  * In case of a MessageHandler:
    + If the operation succeeds, the appropriate **Events** are published/returned.
    + If the operation does not succeed, the appropriate **Functional Error** is returned.
  * In case of a Query:
    + The **Response** of the Query is returned.

Note that a **Technical Error** can occur at any point at any time - so **any Stage** can return such an error and the **Exception Handling Stage** should account for them and handle them appropriately - but you're typically not going to deliberately return (i.e. throw) them in your application code.
 
Besides sending and receiving messages and creating and pushing messages through this **pipeline**, there are yet a few more tasks or concepts associated with the Endpoint Layer:

- When reaching out to **other services** (e.g. sending and receiving messages through Proxies), the Endpoint Layer makes sure that the message that is sent has the proper credentials or tokens (i.e. sufficient rights) to be authorized by the other service.
- The Endpoint Layer typically contains all sorts of **configuration code** and **configuration files**, some of which may depend on the **specific environment** (_Local Machine_, _Development_, _Test_, _Acceptance_ or _Production_). When deployed, the Endpoint Layer should detect on which environment it is running and then apply the appropriate configuration. 
- Endpoints are _typically_ deployed to and hosted on a server and receive messages from remote locations over a network, but it is just as valid to compile, package and deploy a service with a User Interface as a standalone application. In this scenario, the client may simply invoke the Endpoints through simple method calls.

The following diagram shows the Endpoint Layer in conjunction with the other layers and their main components:

![Endpoint Layer](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Endpoint-Layer.png)

This concludes Part II of this series about the **structure** and **implementation** of a service using the **Onion Architecture**. Let's move on to discuss how we can **[setup a Solution in Visual Studio](https://github.com/wimvangool/Kingo/wiki/Setting-up-Visual-Studio-Solution)** to implement this structure. 



 

