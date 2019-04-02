In [Part I](https://github.com/wimvangool/Kingo/wiki/MicroService-Development-Strategy-Part-I), we discussed the development and test strategy of software in a nutshell. On this page, Part II, we will be discussing a how to create a simple Technical Design for a specific Feature or User Story using the components and messaging pattern we discussed previously. On the next page, in [Part III](https://github.com/wimvangool/Kingo/wiki/MicroService-Development-Strategy-Part-III), we will use this design to explain how to implement and test this Feature in a series of small steps.

### Definition and Breakdown of a Feature

Before we start describing the implementation and test process, let's first define what a _feature_ actually describes in a MicroService - what does a feature represent in terms of code and configuration?

Assuming you are using an Agile Software Development Process, features or User Stories typically **describe an expected outcome** or **capability** of the system - something a user must be able to do or an automated task that must be implemented. In a typical web-shop system, for example, one feature may be described as follows:

> **As a** user,
> **I want** to be able to add new items into the shopping cart,
> **So that** these items can later be ordered if desired

This high-level description of a feature is usually broken down into more specific and more technical specifications. These specifications are then translated to a list of verifiable criteria that can be used to check whether or not the feature has been fully and correctly implemented or not. This list is commonly known as the **[Definition of Done](https://www.agilealliance.org/glossary/definition-of-done/)** (DoD). The **DoD** of this feature could be something along the following lines:

- After logging in, the user is able to navigate the website and place various items into the available shopping cart by clicking 'Add to Cart' for that item (see design).
- When the user clicks 'Add to Cart' multiple times for the same item, the item is shown only once in the cart, but its quantity is increased by one for each click (see design).
- When the user leaves the site, the items of the cart are remembered. If he or she logs in again later, the contents of the cart are shown/available again, even if the user uses a different device to log in.

As shown here, the DoD can refer to specific **designs** to help developers understand what to build or how to build it.  Designs are diagrams or drawings that help developers figure out how to build something or what the end result should look like. For obvious reasons, designs are especially common for User Interface development, but designs can also be made as architectural guidance or as technical design (e.g. using UML diagrams).

### Step 1: Sketch out a Technical Design

When **mapping a feature** onto the structure and components of a MicroService, a single feature basically represents a **vertical slice** in a MicroService, (possibly) involving all layers and components of the front-end(s) and back-end of a service:

![Feature Mapping](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Feature-Mapping-on-Service-Components.png)

This means that to implement a single feature, we may or may not have to add code or make changes to every component of a service. If we look at our shopping cart example, we see that we must make changes to both the front-end (adding the 'Add to Cart' buttons) and to the back-end (saving the contents of the shopping cart). In order to determine which changes we have to make to our service, it is recommended to first sketch out **a technical design** that describes **the communication patterns** (i.e. **messaging patterns**) between the front-end and back-end of the service or between the service you are modifying and other services. In other words: you typically start with designing the new **contract** of a service.

> In some cases, you may have to make changes to **several** MicroServices to fully implement a feature. In those cases, the process described here is the same, but you may (re)use the same technical design that incorporates all services involved in the change.

Sketching a technical design doesn't have to involve formal diagrams - you may use pen and paper, Visio or a simple UML sequence diagram. The goal here is _not_ to document the system, but to get **a clear view of what changes should be made**, what options you have and to pick the best solution to the problem. After the change is implemented, you may or may not keep the design as a reference, but since designs, especially low-level designs, have a tendency to become outdated and invalid very quickly, their value is often very limited within a few weeks after the feature has been delivered. Note that your design _should_ use the tools and messaging patterns [described earlier](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior), describing all communication with **Commands**, **Events** and **Queries** (**Request/Response)**.

##### Designing Command & Events

In our example, we can split the design into a **write operation**, adding products to the cart, and a **read operation**, reading the contents of the cart. For the write operation, we came up with the following design:

![AddProductToCartCommand](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Feature-Technical-Design-AddProductToCartCommand.png)

This design can be interpreted as follows:

1. The **AddProductToCartCommand** is sent by the front-end (or any other service) and received by the **OrderService**
2. The **OrderService** processes this command by reading the cart from the database, adding the specified product (invoking the associated logic) and then persists these changes back to the database.
3. The **OrderService** publishes the **ProductAddedToCartEvent** to resemble this change.

The design clearly shows the **expected input** (the command) and the **expected output**  (the event) of the operation. The **state-change** of the cart, represented by the _write()_ to the database, is known as a **side-effect** of this function.

In event-driven systems, **every state-change** in the system, such as products being added to a cart, **should always** be represented and published as a **set of events**. Not only allows this principle to build systems that are highly decoupled and responsive by being able to subscribe to any state-change (i.e. event) in the system, it also makes **testing services** a lot easier and a lot more elegant, because we can look at **any function**, whether it is read or write, as a strict **input-output** function, as we will see in the upcoming sections.

At this point, we aren't going to worry about the contents of the messages just yet - we are just trying to describe the messaging patterns and play with the design on this level until it meets our needs. The proposed design seems trivial, and it probably is, but in a real-world scenario, we might already have some commands or events that we may want to use, change or publish as part of this scenario, so it may take several design-iterations to end up at the best solution.

##### Generic versus Specific message design

When designing commands and events, it is typically a good idea to make them **very specific** and **concrete** for a single use-case. The advantage of designing for specific commands and events is that such messages are typically simple and straightforward in their payload (tailored for one specific use-case), carry explicit business-intention in their name and allow for the receiving service to implement simple and concise functions that process these messages, because these function can focus on a single use-case. This is why we chose to design an **AddProductToCartCommand**, meant specifically for the 'Add to Cart'-feature available in the website.

In contrast, we could also have chosen for a design using a  **ChangeCartCommand** and a **CartChangedEvent** and make that work for us. Some developers might say that this would be a better design, because such generic commands and events can then be **reused** for different scenarios (such as removing products from the cart or clearing it completely). And if you still want to discriminate between adding, removing or clearing a cart, why not introduce some extra parameters on the command that can be used to determine which use-case is actually being executed?

Unfortunately, if you go this route with your design, you may gain a little speed and save a bit of code in the short run, but you'll be paying for that later in terms of less readable code, loss of business intent and more complex processing logic, because the functions that handle your commands have to do much more work interpreting these generic messages. In addition, the payload of generic messages tend to become much more complex as new use-cases are added to the system.

So the common principle is: stick to use-case specific, lean messages while you can, and only resort to generic messages in very exceptional cases. For completeness, here's a list of all the benefits of specific (i.e. single use-case) compared to generic (i.e. multi use-case) messages: 

- Specific command and events carry much more **business intent** (i.e. express which feature they are related to) than generic messages.
- Specific commands and events have a much **simpler/smaller payload**, because they only carry data for one specific use-case instead of many.
- Specific commands and events **make the implementation services simpler**, because the the functions that will process the message can be narrowed down to that specific use-case.
- Specific commands and events are **much easier and more precise to test**, because there is less complexity in the implementation.
- Specific command and events **make the system much more fine-grained**, which makes it much easier to attach event-handlers/logic to specific events in the system.

##### CRUD-style vs Task-based systems

Closely related to the discussion about specific versus generic messages is the topic of [Task-based versus CRUD-based User Interfaces](https://cqrs.wordpress.com/documents/task-based-ui/). We will not go into detail about the differences between CRUD-based and Task-based User Interfaces here, but what's relevant to know is that since CRUD-based User Interfaces **fail to capture any user-intent** for the changes that users are making, they tend to steer developers into the direction of  having to deal with generic commands such as **Create-**, **Update-** and **Delete_Item_Command**. For all reasons mentioned above, this is not ideal, especially not in an event-driven system where capturing business-intent might be vital to the business to survive. As such, designing and building Task-based User Interfaces is a much better idea.

In fact, our shopping cart example is a perfect example of a Task-based solution: by placing an 'Add to Cart' button on the screen next to a product, we explicitly capture the intent of the user to **add that specific product to the shopping cart**. This allows us to map this action to a use-case specific **AddProductToCartCommand** and have that command trigger a use-case specific **ProductAddedToCartEvent**:

![Task-based UI](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Feature-Technical-Design-UI.png)

_Designing a system with use-case specific, intention-revealing commands and events starts with implementing Task-base User Interfaces_

##### Designing Queries (i.e. Request/Response messages)

In the paragraphs above we focused on the **write-operation** of the shopping cart, but the feature in our example also contains the requirement to retrieve the contents of the shopping cart. Reading data from a service can be modeled as a **Query**, which is composed of a **Request** and **Response** message pair. The Request-message contains the parameters of the query and the Response contains the results (i.e. the data).

The name of the query is just a descriptive name you would use for the operation, such as **GetCartOverview**. To name the Request- and Response-messages, you just append _-Request_ and _-Response_ to query-name name; hence we end up with a **GetCartOverviewRequest** and a **GetCartOverviewResponse** message:

![GetCartOverviewQuery](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Feature-Technical-Design-GetCartOverviewQuery.png)

Compared to Commands & Events, designing queries is relatively straightforward: a client or other service has an information need, which must be translated into a **Response** that carries all the data that is required for that use-case. Then we look at what parameters we need to execute the query and return all that data, which becomes our **Request**-message.

In some cases, when a query doesn't require any parameters, the **Request**-message can be omitted from the design. In other cases, you may want to extend or change an existing query by, for example, adding another parameter to an existing **Request**-message or altering the **Response**-message.

Note that you should be careful about reusing or extending existing queries. Even tough it is sometimes tempting to simply add another parameter or change the contents of the Response-messages slightly, you don't want to end up with queries that contain a lot of different parameters and may return very different Responses based on those parameters, because you're then basically moving towards a generic querying solution. Only do that if there is one use-case that actually requires this complexity, such as a dashboard providing a very flexible search and filter feature. In all other cases it is better to stick with the principle we mentioned above: prefer having many simple, specific queries than to have a few, highly parameterized and complex queries.

Now that we have completed our technical design, let's move on to [the implementation & testing procedure](https://github.com/wimvangool/Kingo/wiki/MicroService-Development-Strategy-Part-III).



 




 

 





    



 

