On [the first page](https://github.com/wimvangool/Kingo/wiki/MicroService-Components-&-Integration) of this series, we talked about the main components of a service and discussed how services can integrate with and talk to each other. On [the second page](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior), we drilled into the service contract and focused on the behavior of a service as a message-processing unit in the service landscape. On this page, we will look at the **internal structure** of a MicroService, which is composed of several different **layers**. We will explain which layers are present in a MicroService, how they connect and which role each layer plays when processing different types of messages.

### The Onion Architecture

The primary architecture of a MicroService is the **Onion Architecture**, which is a specific kind of **layered architecture**. In layered architectures, a system or component in sliced up into a stack of different layers, where each layer has a very **specific responsibility** and provides very **specific features** to its upper layer(s). The most basic functions are provided by the lowest layer, and as you move up the stack, each layer provides functions and capabilities of a higher order than its lower layers, thereby using and depending upon the functions and features of the layer(s) below it.

To illustrate how the main service components map to the layers of a MicroService, recall from the first part of this series that a MicroService can basically be divided up into **front-end** and **back-end** components:

![Service Components - Clients](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Service-Components-Clients.png) 

If we remodel this diagram a bit, we can actually argue that a MicroService uses a simple **client-server** architecture, where the **client** is represented by the **front-end** components and the **server** is represented by the **back-end** components:

![Service Components - Client Server](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Service-Components-Client-Server.png)

Here, the **clients**-package maps to the so-called **Presentation Layer**, which is the layer where all user interface components go. The **server**-package, however, does not map to a single layer, but can be divided up into three different layers, which are the following (shown here from highest to lowest):

- The **[Endpoint Layer](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure#The-Endpoint-Layer)**, which is responsible for communication and integration with clients and other services, thereby exposing all features of the back-end. In other words, this is the layer that will receive all messages from clients (i.e. the Presentation Layer), other services and/or message brokers and is also responsible for sending out/publish messages to other services. The components that will send and receive these messages are called **endpoints**, hence the name of this layer.
- The **[Data Access Layer](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure#The-Data-Access-Layer)**, which provides access to the service's private data, typically stored in one or more databases, files and other types of persistent storage.
- The **[Business Logic Layer](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure#The-Business-Logic-Layer)**, which contains all (business) logic to perform mutations to the service's private data and is responsible for publishing the appropriate (business) events as a result.

Furthermore, the Business Logic Layer can itself be divided up into two separate layers:

- The **Application Layer**, which is responsible for coordinating the required mutations upon receiving specific **Commands** and **Events**.
- The **Domain Layer**, which contains the **data model** or **rich domain model** to which the mutations are performed.

Having identified all the layers of a MicroService, we can now model the architecture of a MicroService as follows:

![Service Components - Layers](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Service-Components-Layers.png)

Note that the contract of a service does not represent nor is any part of specific layer, because it has no processing logic.

Although layered architectures are traditionally visualized as a stack, which is sort of reflected in the image above, the architecture of a MicroService is typically visualized as a **hexagon**, where the lowest layer represents the **core** of the service and the outer layers surround it as rings of an onion, hence the name **Onion Architecture**:

![Onion Architecture](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Onion-Architecture.png)

In the following few paragraphs, we are going to explain the roles and responsibility of each layer a bit further by describing how different types of messages are processed by a MicroService.   

### Processing Commands

### Processing Events

### Processing Queries



 

