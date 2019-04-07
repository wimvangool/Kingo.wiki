### Step 2: Implementing the Business Logic Layer

The first thing you do is focus on the **write-operations** of a feature. In our example, we defined one write-operation to implement:

![AddProductToCart Operation](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Feature-Technical-Design-AddProductToCartCommand.png)

Our design specifies two new messages: the **AddProductToCartCommand** and the **ProductAddedToCartEvent**, so we start our implementation by adding those to the **Contract** of the service (recall that the Contract of a service is a separate library that can be shared with other services). So at this point, we need to think about the **payload** of these messages: what data do they need to transfer?

##### Determining the payload of Commands and Events

Fortunately, the case for the **AddProductToCartCommand** is rather simple. First of all, we need to identify the **cart** to which the product must be added. Since the cart is bound to a specific user, it would probably suffice to send the **UserId** for this purpose. Secondly, we need to identify the **product** that is to be added to the cart, so we also need to send to **ProductId** with the command. The result looks like this:

![AddProductToCartCommand](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/AddProductToCartCommand.png)

> Note that when designing Commands, the goal is to keep them as simple as possible, so that the sender only has to send the minimum amount of data.

Now we have to do the same for the **ProductAddedToCartEvent**. Since this event just represents the fact that a product has been added to a cart, it makes sense to put the **UserId** and **ProductId** on the event as well and move on. However, we _could_ choose to put **extra data** on the event. It is preferred to only do this when you see a need for it, but there is no strict rule against adding more data to your events than is strictly necessary for that event to make sense.

For example, suppose there is another service that will subscribe to your event and when processing your event it wants to now **how many times** that product was added to the cart. Provided that that service doesn't keep a record of this information itself, we may want to add this information to the **ProductAddedToCartEvent** in the form of a **ProductCount** field, so let's do that here:

![ProductAddedToCartEvent](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/ProductAddedToCartEvent.png)

> When determining the payload of events, their are basically **three strategies** you can choose from: the **minimum**, **medium** and **maximum** payload strategies. With the minimum payload strategy, you only add data to the event that is _absolutely required_ for that event. Absolutely required means that as a listener, you should be able to **rebuild the entire state** of an entity purely based on the events you published. In our example, this would entail the **UserId** and **ProductId** to identify the cart and the product that was added to the cart. Without these values, the receiver of the command would have no way to properly update _its_ version of the shopping cart. With the medium payload strategy, you enrich your events with some extra values that are, in most cases, very useful for many receivers of your event. If, for example, a property of some entity changed, you may want to add both the old and the new value or some other properties of that entity on the event (like the **ProductCount** in our example). Finally, in the maximum payload strategy, you typically just add _all_ the information of the entity that has changed. In our case, we could have chosen to publish the entire contents of the shopping cart. This can be useful if you have some services in your system that just want to update their snapshot of your data without having to add much processing logic. Putting all that data onto the event may prevent other services from performing callbacks to your service, which can cause heavy load on your service each time an entity is changed and an event is published for that. That being said, I would typically advise to go with the minimum or medium payload by default, because it makes your design much simpler, and only make your events fatter if you have a real cause for it.

##### Adding validation logic

After adding the messages to the Contract, we need to look at what **validation logic** we need to implement on these messages. [As discussed previously](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior#The-Service-Contract), **validation** is about checking whether or not a message contains all the required data and whether or not the values of the data are valid given the constraints we put on them.

Validating messages is important, because it allows us to discard invalid messages before we start processing them. Having said that, validation is only required for messages that represent an **input**, such as **Commands** and **Request**-messages of a query. That means we don't have to put validation logic on **Events** or **Response** messages, since those messages represent an **output**. As such, we only have to implement validation logic for our **AddProductToCartCommand**.

Ideally, validation logic is implemented on the message so that input-messages become **self-validating** objects. The advantage of this strategy is that the code that validates the data of a message is packaged in the same class with data (which improves readability and maintainability), and **Endpoints** that will receive these messages can simply ask these message to self-validate to verify is that message is valid or not.

> For now, we won't go into detail about _how_ you can implement this validation logic. The Kingo Framework [is opioniated on this subject]() and you can use the several components of the framework to implement this logic, but for this discussion it suffices to say that Commands and Requests are self-validating messages.

In our example, we want our validation logic to verify whether or not both the **UserId** and the **ProductId** are set with proper values, because both are **required** for the command to be processed. Obviously, when implementing this logic, we also implement some **unit tests** to verify if our validation works as expected, so we end up with the following structure: 

![Contract Implementation](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Service-Component-and-Test-Contract-Implementation.png)

##### Thinking in scenarios

...


