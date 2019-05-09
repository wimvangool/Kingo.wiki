### Step 2: Implementing the Business Logic Layer

The first thing you do is focus on the **write-operations** of a feature. In our example, we defined one write-operation to implement:

![AddProductToCart Operation](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Feature-Technical-Design-AddProductToCartCommand.png)

Our design specifies two new messages: the **AddProductToCartCommand** and the **ProductAddedToCartEvent**, so we start our implementation by adding those to the **Contract** of the service (recall that the Contract of a service is a separate library that can be shared with other services). So at this point, we need to think about the **payload** of these messages: what data do they need to transfer?

##### Determining the payload of Commands and Events

Fortunately, the case for the **AddProductToCartCommand** is rather simple. First of all, we need to identify the **cart** to which the product must be added. Since the cart is bound to a specific user, it would probably suffice to send the **UserId** for this purpose. Secondly, we need to identify the **product** that is to be added to the cart, so we also need to send to **ProductId** with the command. The result looks like this:

![AddProductToCartCommand](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/AddProductToCartCommand.png)

> Note that when designing Commands, the goal is to keep them as simple as possible, so that the sender only has to send the minimum amount of data. This implies that it is best to only send the identifiers of the object(s) you target for a change and/or the data that needs to be inserted or updated. This is in contrast with most CRUD-designs where you simply send an entire object over the wire, even if just one of its properties has changed.

Now we have to do the same for the **ProductAddedToCartEvent**. Since this event just represents the fact that a product has been added to a cart, it makes sense to put the **UserId** and **ProductId** on the event as well and move on. However, we _could_ choose to put **extra data** on the event. It is preferred to only do this when you see a need for it (keeping events lean and simple is the best practice here), but there is no strict rule against adding more data to your events if that helps the overall design and performance of your system.

For example, suppose there is another service that will subscribe to your event and when processing your event it wants to know the **total price** of the entire cart after each change to the cart. Provided the price information is available in our OrderService, this other service may query the OrderService for the total price of a user's cart each time its gets an event that represents a change to the cart - like the **ProductAddedToCartEvent**. This, however, creates a direct run-time dependency between this service and our OrderService, which is something we wish to avoid in event-driven systems as much as possible. Moreover, in an active web-shop, users may add and remove products often, our OrderService will be queried for the total price very often, which may become a performance problem.

A solution to this problem is to add the **TotalPrice** to each event that represents a change to the ShoppingCart. This way, the services receiving this event can simply update their local copy of the cart's total price every time they receive this event, removing the need to query the OrderService for this information. Of course, the cost of this design is that the payload of our event is a bit larger, but advantage and performance gain of our new design more than outweighs the penalty of the addition of one extra field to our event, and so our final design is as follows:

![ProductAddedToCartEvent](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/ProductAddedToCartEvent.png)

> When determining the payload of events, their are basically **three strategies** you can choose from: the **minimum**, **medium** and **maximum payload strategies**.

> With the **minimum payload strategy**, you only add data to the event that is _absolutely required_ for that event. Absolutely required means that as a listener, you should be able to **rebuild the entire state** of an entity purely based on the events you published. In our example, this would entail the **UserId** and **ProductId** to identify the cart and the product that was added to the cart. Without these values, the receiver of the command would have no way to properly update _its_ version of the shopping cart.

> With the **medium payload strategy**, you enrich your events with some extra values that are, in most cases, very useful for many receivers of your event. If, for example, a property of some entity changed, you may want to add both the old and the new value or some other properties of that entity on the event (like the **TotalPrice** in our example).

> Finally, with the **maximum payload strategy**, you typically just add _all_ the information of the entity that has changed. In our case, we could have chosen to publish the entire contents of the shopping cart. This can be useful if you have some services in your system that just want to update their snapshot of your data without having to add much processing logic, such as when synchronizing your data with another platform or database.

##### Adding validation logic

After adding the messages to the Contract, we need to look at what **validation logic** we need to implement on these messages. [As discussed previously](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior#The-Service-Contract), **validation** is about checking whether or not a message contains all the required data and whether or not the values of the data are valid given the constraints we put on them.

Validating messages is important, because it allows us to discard invalid messages before we start processing them (in the Business Logic Layer). Having said that, validation is _only required_ for messages that represent an **input**, such as **Commands** and **Request**-messages of a query. That means we don't have to put validation logic on **Events** or **Response** messages, since those messages represent an **output**. As such, for our case, it suffices to implement validation constraints on our **AddProductToCartCommand**.

Note that there is a difference between **validation constraints** and **validation logic**. Validation constraints **declare** the boundaries of the value a property can have, whereas the validation logic is the code that actually **verifies** whether or not a specific value is valid based on its constraint(s). 

Ideally, both the validation constraints and the validation logic are declared and implemented on the message so that input-messages become **self-validating** objects (NB: a self-validating object is an object that can be asked whether or not it is currently in a valid state). There are three main advantages to this design:

1. The constraints and the logic are packaged inside the same class or library, which enhances readability and maintainability of our code, but also gives of the opportunity to write **Unit Tests** for our validation logic.
2. The Endpoint Layer, which is responsible for invoking the validation logic for each message as it arrives, only has to ask each message whether or not it is valid and can therefore be kept clean and simple.
3. Other services and clients that may use your Contract library to send messages to your service can _pre-validate_ each message before it is send, without having to copy the validation logic of your service. Note that this only works if this client or service can actually use and include your library (i.e. uses the same language or platform), but in many sub-systems this is often the case.   

Going back to our example, we want our validation logic to verify whether or not both the **UserId** and the **ProductId** are of the **AddProductToCartCommand** set with proper values. Let's assume that both properties are globally unique identifiers (a **Guid**) - a common practice to identify objects across service boundaries -, then our validation constraints for both properties are:

- The value is **required**.
- The value must be a non-empty **Guid**.

> Remark that validation is only about verifying the contents of a message and doesn't go beyond that. This is why you cannot put a constraint on a message to verify whether or not the object that is referenced actually exists. Of course, referring to an object that longer exists will often qualify as an error and the message to be discarded when processed, but this check will be done in the Business Logic Layer or Data Access Layer (depending on the message type), not during the validation stage. 

How you actually implement and test these constraints and associated validation logic is beyond the scope of this chapter (although the interested reader may find it useful to know [how to do this with the Kingo Framework]()). What matters at this point is that our design leads to the following piece of the service architecture:

![Contract Tests](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Service-Component-and-Test-Contract.png)

##### How to test the Business Logic Layer

With the new contract and its validation logic in place, we can now focus on the **Business Logic Layer** - the layer that will actually process the **AddProductToCartCommand**. Being a good developer, we want to apply the principles of a **Test-Driven Design**, where we first implement each (behavioral) test and then implement one piece of our business logic that will make that test pass. We will repeat this process until we have fully implemented our business logic.

To test our Business Logic Layer, we leverage the strengths of the Onion Architecture to 'strip off' all outer layers and replace them with a **Business Logic Test Layer**:

![Busines Logic Test Layer](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Onion-Architecture-Business-Logic-Test-Layer.png)

By doing so, we guarantee that our tests only depend on the Business Logic Layer and its business logic and is void of any dependencies to infrastructure, configuration and the like. Consequently, just as with ordinary unit tests, the goal of the **Business Logic Test Layer** is that all its tests are all isolated, fast-running in-memory tests.

But wait: aren't these business logic tests just ordinary unit tests? The answer is: No, Business Logic Tests aren't Unit Tests, they are _Integration Tests_. [Recall from our introduction on the software development process](https://github.com/wimvangool/Kingo/wiki/MicroService-Development-Process#Software-Development-Process-in-a-Nutshell) that a system can be divided into four levels, ranging from system level to class and method level. By our definition, Unit Tests are applied on the lowest level, testing individual classes and methods. Since the tests you write to test your validation logic are on this level (testing individual messages), these tests are real Unit Tests. Business Logic Tests, on the other hand, act on a higher level - that of entire layers and components, testing all internals components in integrated fashion, which classifies them as Integration Tests.

So why is this important, you may ask? Well, its important because Integration Tests are designed to be much less tightly coupled to the code and/or internal structure of the layer(s) and component(s) they test. As a result they are much better suited as regression tests when refactoring your code and also implemented in a different fashion.    

Let's dive back into our example to explain what we mean by this. Provided we hand the Business Logic Layer an instance of the **AddProductToCartCommand**, its job is to add the specified product to the specified cart and publish the **ProductAddedCartEvent**. There are, of course, also several things that could go wrong while processing this command:

- There is no shopping cart associated to the specified **UserId** (i.e. unknown user).
- There is no product associated to the specified **ProductId** (i.e. unknown product).
- Adding the specified product to the specified cart is not allowed for some reason (i.e. a business rule violation occurs).

In any such circumstance, the Business Logic Layer will return an error instead of the **ProductAddedToCartEvent** and no changes are made. As such, when we model our layer as a **state-machine**, we can see a clear pattern where the Business Logic Layer takes a Command or an Event as input, and produces _either_ a set of Events, _or_ produces an error:

![Business Logic Layer State Machine](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-StateMachine.png)

The observed output depends on three things:

- The input-message (and its data).
- The internal state of the Business Logic Layer (typically represented by a Domain Model).
- The business rules.

Simply put, the entire Business Logic Layer can be viewed as one big object where...

- ...its **public methods** are represented by its **MessageHandlers**,
- ...its **state** is represented by its internal **Domain Model** (accessible through **Repositories**) and
- ...its **logic** is represented by the business rules (which may be implemented inside the Message Handlers, as part of the Domain Model or both).

Now let's suppose we are going to write our first test for the Business Logic Layer where we will check if the expected error is produced if the **AddProductToCartCommand** refers to a user that doesn't exist:  

![Shopping Cart Not Found](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-Scenario-ShoppingCartNotFound.png)

In order to test this scenario, most developers would go and setup a mock for the **IShoppingCartRepository** where it would throw some kind of error when attempting to retrieve a **ShoppingCart** with the specified **UserId**. The test would then create its own instance of the **AddProductToCartCommandHandler**, inject the mocked repository instances, and invoke the appropriate method on this handler to handle the **AddProductToCartCommand**:

```csharp

[TestMethod]
[ExpectedException(typeof(AggregateNotFoundException))]
public async Task AddProductToCart_Throws_IfShoppingCartDoesNotExist()
{
    var command = new AddProductToCartCommand
    {
        UserId = Guid.NewGuid(),
        ProductId = Guid.NewGuid()
    };

    var userRepository = new Mock<IUserRepository>();
    userRepository.Setup(repository => repository.GetByIdAsync(command.UserId)).Throws(new AggregateNotFoundException());

    var productRepository = new Mock<IProductRepository>();
    productRepository.Setup(repository => repository.GetByIdAsync(command.ProductId)).ReturnsAsync(new Product
    {
        Id = command.ProductId
    });

    var handler = new AddProductToCartCommandHandler(userRepository.Object, productRepository.Object);

    await handler.HandleAsync(command); 
}

```

Although this approach would work, there are several big disadvantages to this way of testing. First of all, it intimately ties the test to the internal implementation of the Business Logic Layer. If, for some reason, we want to remodel/refactor our Domain Model and/or MessageHandlers, but keep the current behavior of the service intact, we have no choice but to also refactor our tests. This nullifies the capability of our tests to serve as a regression test set. This is why you always aim to decouple your tests from the internal implementation of the thing you test: to give you the flexibility of refactoring while making sure you aren't changing (i.e. breaking) its function/behavior.

Secondly, our tests will be sprinkled with lots of boilerplate code to create and setup each mocked instance for every specific case. This will make our test code a lot less readable and maintainable than desired.

The solution to this problem is to define _and_ implement our tests only in terms of **input** and **output**, and completely ignore (i.e. not depend on) the internal components of the Business Logic Layer. The way you do this is as follows. Instead of creating mocks for your repositories and manually having to set them up in order to simulate a particular state, you should have your Business Logic Layer setup its internal state _implicitly_ by simply adding, updating or removing data **through its public interface** (i.e. the existing MessageHandlers) before you invoke the function you actually want to test. In other words: to setup the internal state of your Business Logic Layer, just feed it some (other) messages before you feed it the message of interest and verify its output.

Think about it this way: suppose you are going to test the `Pop()`-method of a `Stack`-class, and you want to test whether or not it returns the top-most item of the stack, how do you initially the stack such that it contains at least one item? Of course, you aren't going to use reflection to magically replace the internal array the stack might be using to store its items: you are going to use its existing `Push(object)`-method! Hereafter, you will invoke the `Pop()`-method to see if it returns the object you added to the stack. How the stack is implemented is and should not be a concern to your tests - as long as it works and behaves to you as expected:

```csharp

[TestMethod]
public void Pop_RemovesAndReturnsItemOnTopOfTheStack_IfStackContainsOneItem()
{
    var value = new object();
    var stack = new Stack<object>();
    stack.Push(value);

    Assert.AreSame(value, stack.Pop());
    Assert.AreEqual(0, stack.Count);
}


```

If we were to model our `Stack` object as a state-machine consuming and producing messages, this test may look as follows:

![Item Popped](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-Scenario-ItemPopped.png)

In our example, we want to verify if the expected error is produced when we try to add an existing product to a shopping cart that does not exist. This means we must first add this product to our domain before we process the **AddProductToCartCommand**. So, as explained, we aren't going to mock the **IProductRepository** for this, but use an existing operation in our Business Logic Layer to add this product. We haven't discussed the way products are added to the OrderService, but let us assume there is some administrative function that allows us to add products to our domain using the **AddProductCommand**, specifying its **ProductId** and **Price**:

![AddProductCommand](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/AddProductCommand.png)

Using this command in our test, we can now initialize our domain with a specific Product, and then process the **AddProductToCartCommand**. The resulting test looks as follows:

![Shopping Cart Not Found 2](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-Scenario-ShoppingCartNotFound-2.png)

In pseudo-code, your test may look something like this:

```csharp

[TestMethod]
[ExpectedException(typeof(AggregateNotFoundException))]
public async Task AddProductToCart_Throws_IfShoppingCartDoesNotExist()
{
    var addProductCommand = new AddProductCommand
    {
        ProductId = Guid.NewGuid(),
        Price = RandomPrice()
    };

    var addProductToCartCommand = new AddProductToCartCommand
    {
        UserId = Guid.NewGuid(),
        ProductId = addProductCommand.ProductId
    };

    await BusinessLogicLayer.HandleAsync(addProductCommand);
    await BusinessLogicLayer.HandleAsync(addProductToCartCommand);
}


```

Note how we don't need any knowledge of MessageHandlers or Repositories in our test, focusing purely on the functional aspects of our Business Logic Layer. There is, however, one single thing you have to care of in this way of testing: you do have to provide _some implementation_ of the Repositories that your Business Logic Layer uses to store its domain objects. Remember that the Business Logic Layer only defines the interfaces of the Repositories that it uses and expects an outer layer to inject an actual implementation.

Luckily, we don't have to resort back to mocks and their corresponding setup: we can just implement in-memory implementations of these repositories and use them for every test (i.e. create or register their instance once in a global `Setup()`-method), so that the boilerplate code you have to write is very limited and not repeated in every test method. Since we initialize our Domain Model using existing functionality, our Business Logic Layer will ensure that newly added products will somehow be added to the injected `IProductRepository`, taking care of all that is necessary to create and initialize a valid Product-instance. Then, as the **AddProductToCartCommand** is processed, the same Product can be retrieved and used in that operation. For this reason, simply storing our data in-memory will be enough for each test to function properly.

And there is another big advantage to this way of testing. Since we only use the available functionality (i.e. MessageHandlers) to setup the internal state of our Domain Model, we guarantee that the internal state is a **valid state**, because every state-change is verified by our own business logic. When using mocks, however, we may be incidentally setting up a state which may never be reached in normal circumstances, corrupting the value of our test.

For example, when we add a new product to our Domain Model using the **AddProductCommand**, the Business Logic Layer will be checking whether or not we are allowed to add this product and initialize the new product using correct default values. If, at a later stage, the internal logic on adding products is updated, this might affect our test, but we would know immediately because we will be invoking this new logic automatically. When using mocks, we'll have to manually verify wheher or not our tests and setups still make sense after every change. This, of course, is time-consuming and rarely done in practice, so we may end up with tests that might be passing but are actually broken because the use cases they test are no longer valid use cases.

Proceeding with our example, we must also test the case where the shopping cart exists, but the product does not exist. As with products, we did not yet mention how shopping carts are added to our domain. For this case, we assume a shopping cart is created as soon as a user registers himself in the **AuthenticationService**, effectively creating a new account. The **AuthenticationService** will then publish a **UserRegisteredEvent** carrying its **UserId** and **UserName**. Our OrderService will handle this event by creating a new shopping cart for this user. This means that we need to process a random **UserRegisteredEvent** to the Business Logic Layer before we can send it the **AddProductToCartCommand**. We then expect the same type of error as a result, because no products were added to our domain:

![Product Not Found](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-Scenario-ProductNotFound.png)

The third case we like to test is the case where both the shopping cart and the product exist in our domain, but the user is not allowed to add this product to its cart because the product **is not yet (or no longer) available**. (Note that a well-designed user interface would prevent users from adding products to a cart that aren't available anymore, but in a well-designed back-end we still need to apply this business rule to protect the integrity of our domain.) Let's assume that newly added products (an administrative task) are not available by default, and have to be marked available explicitly to show up in our web shop. Thus, all we have to do for this test case is to add both the shopping cart and a new product to our domain and then try to add this (yet unavailable) product to our shopping cart:

![Product Not Available](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-Scenario-ProductNotAvailable.png)

We have now covered all cases where we expect an error as the outcome of the operation. For the fourth case, we want to successfully add a product to our cart and see if the expected **ProductAddedToCartEvent** is published. To do this, we have to add a new product and then mark it as available. We are going to use the **MarkProductAvailableCommand** for that, assuming this command can be send by some administrative front-end. Naturally, this command will carry the **ProductId** of the product that must be marked available. Hereafter, we add a new shopping cart to our domain using the **UserRegisteredEvent** and we can execute our **AddProductToCartCommand**:

![Product Added to Cart](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-Scenario-ProductAddedToCart.png)

Note that the expected **ProductAddedToCartEvent** not only contains the **UserId** and **ProductId**, but also the **TotalPrice** of the items that are now placed into the cart. Since this is the first product to be added to the cart, we expect the **TotalPrice** to match the **Price** of the product (which was specified in the **AddProductCommand**).

For the fifth and final case, we are going to add the same product twice and then add another product once to see if the cart accepts these products and if the calculated **TotalPrice** of all products is correct. To setup this test case, we first need to add these two products, mark them available and also add the shopping cart to our domain. At this point, we also need to execute the **AddProductToCartCommand** twice as part of the setup, and then execute it another time to verify if the produced **ProductAddedToCartEvent** matches our expectations:

![Product Added to Cart 2](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-Scenario-ProductAddedToCart-2.png)

As you can see, it is really easy to add more and more test cases this way, each one a bit more complex and elaborate than the other, just by building one test case on top of another one. What happens inside the Business Logic Layer to produce these outputs remains a black box to us, which is exactly what we want, because now we are able to completely refactor our code without having to change a single test. The only thing we have to care of is that the Business Logic Layer can somehow store its internal state using its Repositories, for which we can simply inject in-memory implementations in a global setup.

##### Thinking in Scenarios

When you look at how the test-cases from the previous example are structured, you find the following pattern occurs in each test-case:

- **Given** a specific **state**, expressed as **a set messages**,
- **When** a **specific message** is processed,
- **Then** a new **set of Events** _or_ a **specific error** is produced.

Each test-case specified like this is called a **(Test) Scenario**. When we expect a set of Events as output, we refer to the test-case as a **Happy Flow Scenario**. If an error is expected, we call it an **Alternate Flow Scenario**.

In the paragraph above we already demonstrated that this message-oriented way of testing makes it very easy to slowly increase the level of complexity of your test-cases by specifying more and more messages as part of the **Given**-expression, such that your domain is initialized exactly the way you need to test a specific use-case.

The beauty of this pattern is that it allows you to express every **Given**-expression in terms of other Scenarios, creating an opportunity to compose new Scenarios from existing, more basic ones in your testing library. Let us assume, for example, that earlier in the development of our OrderService, we created a Test Scenario for adding a new Product to our domain. We can model this Scenario as follows:

![AddProductScenario](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-AddProductScenario.png)

Let's call this Scenario the **AddProductScenario**. Note that this Scenario takes a **productId** and **price** as input for the Product to be added. Using this data, it will create a new **AddProductCommand**, execute it against the Business Logic Layer, which should then produce a **ProductAddedEvent** with the same values. Also note that this Scenario does not require any setup of our domain, so the **Given**-expression can be left empty.

As discussed earlier, products need to be marked available with the **MarkProductAvailableCommand** before they can be added to a Shopping Cart. To test this feature, the domain must first be initialized with a random product, and we can now re-use (i.e. _replay_) the **AddProductScenario** to do this:

![AddAvailableProductScenario](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-AddAvailableProductScenario.png)

Combining the **AddProductScenario** (**Given**) with a new **MarkProductAvailableCommand** (**When**), we now have implemented a Scenario that adds new, available products to our domain. Let's call this the **AddAvailableProductScenario**. As you can see, the **AddAvailableProductScenario** also takes a **productId** and **price** as input. In the **Given**-phase, it uses these values to execute the **AddProductScenario**. It then uses the same **productId** to create and execute the **MarkProductAvailableCommand**. It then expects a **ProductMarkedAvailableEvent** to be published, carrying the same **productId**. 

Another base scenario we would have implemented early in the process is the **AddShoppingCartScenario**. This scenario takes a **userId** and **name** to create and process a new **UserRegisteredEvent** and produces a **ShoppingCartCreatedEvent** as a result.

![AddShoppingCartScenario](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-AddShoppingCartScenario.png)

Combining the latter two Scenarios, we can easily setup our domain with a new and empty Shopping Cart and with a new and available Product, ready to be added to this Shopping Cart:

![AddProductToShoppingCartScenario](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-AddProductToShoppingCartScenario.png)

Finally, we can use the same technique to re-implement our last Test Scenario, where we are adding a total of three products to a cart:

![AddThreeProductsToShoppingCartScenario](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-AddThreeProductsToShoppingCartScenario.png)

Note how we re-use the **AddAvailableProductScenario** twice to add two new and different products to our domain. In addition, we also add one item of each product to our cart before we test the outcome of adding the third item to the Shopping Cart, expecting a **TotalPrice** of two times the price of **productId\_x** (**price\_x**) plus one time the price of **productId\_y** (**price\_y**).

##### Dealing with Test Data

When running scenarios, you typically need to supply some **test data**. For example, in all previously discussed scenarios we needed to supply some **arguments** such a **productId**, **price** or **userId** in order for those scenarios to create and execute their Commands and Events.

As scenarios are composed of other scenarios and become more complex, we often see that the required amount of input also grows. The **AddThreeProductsToShoppingCartScenario**, for instance, requires a total of six parameters. For even more complex scenarios, the required amount of parameters may be double or triple that amount. It practice, this can become somewhat of an annoyance when implementing and running these scenarios.

We can deal with this problem by having each scenario **generate** or **derive** its own input data instead of having to supply this test data explicitly when creating or running a new instance of that scenario. For example, when running the basic **AddProductScenario**, we can have this scenario generate its own random values for **productId** and **price**:

![AddProductScenario-2](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-AddProductScenario-2.png)

Note that when implementing a scenario, you may want to leave the option to supply specific values for some parameters, but the default case should be to just generate values for its own parameters as much as possible.

When composing a scenario from other scenarios, the new scenario may want to somehow access the values of the parameters that were generated. Fortunately, most if not all generated values of a child-scenario will be available on the Event(s) it produces, so the parent-scenario can use the output of its child-scenarios to access those values.

For example, the **AddAvailableProductScenario**, which executes the **AddProductScenario** and needs to known which **productId** was used, can use the **ProductAddedEvent** to access the **productId** that was generated and can create its own **MarkProductAvailableCommand** from it:

![AddAvailableProductScenario-2](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Business-Logic-Layer-AddAvailableProductScenario-2.png)

Having your base-scenarios generate their own test-data like this, the more complex, composite scenarios will not require that many explicitly specified parameters to be supplied, if any at all, which makes coding and composing scenarios much more convenient.

Moreover, generating test-data instead of specifying fixed values for your test-cases has the added benefit that with each test-run, your code is tested with other values, implicitly covering more executing paths. The only reason to work with fixed values is when you want to explicitly test boundary values and edge cases. Do note, however, that when working with generated values, you want to log the generated values somewhere in case a test-case fails, so that you know which values triggered this failure.   

##### Wrap-up

In conclusion, you need to take the following steps when implementing and testing the Business Logic Layer:

1. Start by adding all Commands and Events associated with the operation you are going to implement to your Contract.
2. Determine the payload of these messages. It is preferred to keep your Commands and Events lean and specific.
3. Determine what validation constraints apply to your Commands. Then implement and test the associated validation logic for these constraints. (Events need not to be validated since they represent the output of operations.) These can all be put in your Contract library.
4. Determine which Scenarios you must test to cover every possible use-case. Make sure you account for every **Happy Flow Scenario** but also for every **Alternate Flow Scenario**.
5. Implement your Test Scenarios before you implement your Business Logic Layer (i.e. apply the Test First Principle).
6. If possible, re-use existing base-scenarios to setup the state of your domain.
7. Prefer to generate every (input) value of your test-cases. Only use fixed values to test edge-cases and special cases. Make sure you log these generated values when a test fails (e.g. put them into the error-message).

Last but not least, having focused so much on scenario-based testing, you may start to think you should not write any ordinary Unit Tests for (components of) your Business Logic Layer. Nothing could be farther from the truth, however. In fact, you are still encouraged to write Unit Tests, but only for specific components - not as the main way to test your business logic. Good examples of components for which you may want to write Unit Tests are generic methods and classes or Value Objects in your domain.

This means you can run your Scenario-tests (which are, as you know, _Integration Tests_) and your Unit Tests side-by-side, each type of test focusing on another area of the Business Logic Layer. Schematically this looks as follows:

![Business Logic Layer Tests](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Service-Component-and-Test-Business-Logic-Layer.png) 





 



 

 


