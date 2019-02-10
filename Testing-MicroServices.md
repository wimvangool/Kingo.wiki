Up to this day I've seen developers test their **business logic** like this:

- Implement a **domain model** (doesn't matter if its **[anemic]()** or not)
- Make sure the **entities** or **aggregates** of the domain model are retrieved and saved through repositories declared as interfaces
- Implement a **message handler** that manipulates the model and saves the changes back through the same repository and possibly also publishes some events to an injected services bus
- Write a bunch of tests that **mock** the repository, and which verify if the entity that was saved **was altered as expected**

When they move up one level in the Onion Architecture, they test write their integration tests (now also involving the database) something along the following lines:

- Generate some random test data
- Seed the database with this test data, typically by saving one or more entities to the database by directly invoking the `Save(entity)`-methods on the appropriate repositories.
- Retrieve an entity or invoke a stored procedure and verify whether or not the expected result was returned.
- Clear the database

So what's the common pattern here? All tests are **white box** tests that are heavily tied to the internal implementation of your service (your **domain model**, your **repositories**, etc.). This makes it really hard to properly refactor your service without also changing the tests that are your safety-net in the first place. Moreover, these tests typically verify if your code is correct by **looking at the internal state** (i.e. what was saved to or read from a repository) of your service, which is a really cumbersome way of testing, really...

So after some time, I got tired of this approach and looked at testing from another perspective: what if we could just look at services as **black-boxes** with a bunch of **hidden logic** and **private state**, and also test them that way? What if we could just throw a message at a service and just see what comes out and use _that_ to verify if the service is working as expected?

Well, as it turns out, if your service is part of an **event-driven** architecture, then for each internal state transition (i.e. a change in the database) it will publish an event! So all you have to do is setup and implement your service like a state-machine that consumes messages from one side and publishes events on the other side, and use that mechanism to base our tests on. Basically, the just don't care how the internal state is stored of how your domain model/business logic is implemented: all we care if that the **externally visible behavior** of the service is as expected:

[Image]

Alright, so the model depicted above is a very elegant way to test the **business logic** of your service - but what about queries? The answer is simple, really: just **re-use** the (happy flow) scenario's you already implemented to test your business logic to **implicity build the internal state** of your service (i.e. database), and then just execute a query (i.e. invoking a stored procedure) to see if it returns the data you expected.

[Image]

The benefits of this approach to testing are **marvelous**:

- First of all, your tests have truly become independent of your implementation, allowing you to refactor at will without ever having to change your tests, saving you time, money, frustration and a lot of bugs in the process.
- Secondly, you no longer have to write any tests that artificially setup or seed the state of your service explicitly, saving you precious time and a lot of unnecessary code.
- Moreover, since your tests initialize the internal state of your service **through your own logic**, the internal state **is guaranteed to be consistent**