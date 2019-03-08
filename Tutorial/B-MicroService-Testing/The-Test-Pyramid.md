[<< Implementation & Structure of a MicroService](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure)

In [Part I](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior) of this series, we looked at the **Service Contract** of a MicroService and how it behaves in the service-landscape as a **message-driven state machine**. In [Part II](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure), we looked into the **internal structure** of a MicroService, where we saw that it is build up using the **[Onion Architecture](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure#The-Onion-Architecture)**.

In this episode, Part III, we will discuss some basic theory and definitions related to **testing** MicroServices, primarily through **automated tests**. In the final part, [Part IV](https://github.com/wimvangool/Kingo/wiki/MicroService-Testing-Strategy), we will go into our specific view on testing a MicroService assuming it's built and behaves as discussed in the previous series. 

### The Test Pyramid

Most developers with some experience on implementing (Micro)Services are familiar with the [Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html). The general idea of the Test Pyramid is that you group or categorize your tests into different _types_ of tests based on the **scope** of these tests - that is, **how many parts** of your service are involved when running these tests. The Test Pyramid is a graphical representation of these groups of tests, shaped like a pyramid, where each **level** of the pyramid indicates **how many** tests of that type you should write in relation to the other types of tests.

There is no canonical form of the Test Pyramid - its representation or the levels (i.e. types of tests) it contains may vary depending on which source you refer to, but the following diagram, found on the [site of Martin Fowler](https://martinfowler.com/bliki/TestPyramid.html), is quite a typical, simple example of it: 

![Test Pyramid Fowler](https://martinfowler.com/bliki/images/testPyramid/test-pyramid.png) 

I chose to show this representation of the Test Pyramid, because, besides the level of tests, it also depicts what the Test Pyramid is essentially about: it's about **balancing** out the advantages (good quality and design) with the disadvantages (time and money spend on writing, running and maintaining) of all these different kinds of tests.

### Unit Tests

The general consensus among software engineers is that you should always write **a lot** of **simple**, **fast-running** and **narrowly scoped** tests called **Unit Tests**. With 'narrowly scoped' we mean that these **units** you are testing should be kept small - somewhere in the order of individual methods and classes.

As depicted in the Test Pyramid, Unit Tests are meant to **run fast** and should be cheap (i.e. simple) to write and maintain as your code evolves. For this reason, Unit Tests typically only test the correctness of **application code** and do not touch or depend on infrastructural components such as **files**, **databases** or a **service-bus**.

Because Unit Tests should run fast (e.g. running several thousands within a few seconds should be attainable), they provide **quick feedback** to the developer that the changes he made didn't break anything and that the new features (i.e. units) they added work on a basic level.

Also, since Unit Tests should be kept simple and small, they provide a means to test the code extensively on a very low level, covering all or at least most of all possible execution paths of each method is touches.

For this reason, Unit Tests are very well-suited to test the **Business Logic** of a service. As we've discussed in [Part II](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure), when you use the Onion Architecture to implement your service, the [Business Logic Layer](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure#The-Business-Logic-Layer) is completely isolated from the infrastructural layers, creating a perfect opportunity to write a set of Unit Tests for it while *mocking* or *stubbing* the dependencies of this layer:

[Image] 

### Integration Tests

However, since the scope of Unit Tests is deliberately kept limited, they cannot, by definition, test the aspects/components of your service that you mock, stub or simply avoid with Unit Tests, such as the stored procedures of your database, the mappings of your ORM are working properly or your User Interface.


> Note that many frameworks and patterns for building User Interfaces today allow you to separate your *views*, i.e. the code that is meant to render actual graphical stuff on a screen, and other parts of your UI so that it is possible to write Unit Tests for *some* parts of your User Interface - but to test the User Interface in its entirety is beyond the scope of Unit Tests.

So to test these components of your service, you must also write some tests that **include** these components into the test, essentially **integrating** larger chunks of code and **infrastructural components** with each other and ensuring that they work together as designed.

These types of tests are typically referred to as **Integration Tests**. Note that the term **Integration Test** is still quite broad and abstract - it only tells you that *some* components are tested together - typically including one or more infrastructural components - but not *which* components or *how many* components are being tested together. As a matter of fact, the entire domain of (automated) tests could be strictly divided into tests that are **Unit Tests** and tests that are **Integration Tests**:

[Image]

> That is not to say that each piece of code, such as your Business Logic, should only be tested by either Unit Tests or Integration Tests - its just that the focus of these tests are different and that each test can be considered to be either a Unit Test or an Integration Test.

That being said, Integration Tests can be sub-divided into more specifically scoped tests. In the diagram of Fowler, for example, both the Service-level tests and UI-level tests are specific forms of **Integration Tests**. In the following paragraphs, we will discuss some common types of Integration Tests.

### Data Access Tests

After implementing and testing the Business Logic of your service, one of the first things you typically want to write Integration Tests for is your own **Data Access Layer**. [Recall from the previous chapter](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure#The-Data-Access-Layer) that the Data Access Layer is only meant to read and write data from and to the service's own data-store(s), so when testing the Data Access Layer, you _can_ and _should_ also include these data-store(s) in the scope of the tests:

[Image]

Data Access Tests have more overhead to setup and run than Unit Tests, because the data-stores have to be build, deployed and initialized before each test-suite execution, and quite possibly be cleared or cleaned up after each test, which are relatively expensive operations. Moreover, because you want each test to run in isolation, and each test is more often than not using the same data-store(s), Data Access Tests are less well suited to run in parallel and thus less efficient than Unit Tests.  

Also, because Unit Tests should have already verified your Business Logic, Data Access Tests are only meant to focus on testing your **Repositories** and **Queries**. In other words: Data Access Tests don't have to cover all the possible execution paths of your Business Logic Layer, but they _are_ allowed to **(re)use your Business Logic Layer** and/or **Business Logic Tests** to setup the state of the data-store(s) - something we will go into much deeper in [Part IV](https://github.com/wimvangool/Kingo/wiki/MicroService-Testing-Strategy). As such, we can see a pattern emerge on the testing side that looks very similar to the implementation side, where each new layer simply (re)uses or depends on the lower layer:

[Image]  

### End-to-End Tests

Moving up another layer in the Onion Architecture, we arrive at the **[Endpoint Layer](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure#The-Endpoint-Layer)**. The tests that cover the Endpoint Layer are called **End-to-End Tests** or **Service Tests** (as depicted in the Test Pyramid of Fowler):

[Image]

End-to-End Tests are meant to verify that each **Endpoint** is working correctly. By working correctly, we primarily mean that it can be invoked at all (and thus, all hosting and configuration of the Endpoint is working) and that it responds in a predictable fashion (i.e. returns the expected response or error).

Since End-to-End tests are even more expensive and slower to run than Data Access Tests - a natural consequence of moving up the Test Pyramid - it is important to write a limited set of tests that are only focused on the important aspects of the Endpoint Layer: **authorization**, **validation** and **exception handling**. You could, for example, cover every Endpoint with the following tests:

- A test where authorization should fail, and see if the appropriate error is returned.
- A test where validation should fail, and see if the appropriate error is returned.
- A test where a business rule is violated, and see if the appropriate error is returned.
- A test where no error is expected, and see if the expected response is returned.

Keep in mind that you should still **prevent** the service from invoking or depending on **other services** when running these tests: End-to-End Tests may cover the entire back-end of a service, but they should still **not rely** on external resources and it should be possible to run them 'offline' (e.g. on a local machine or as part of a build). For this reason, you should mock or stub any proxies or service-bus operations that attempt to reach out to components not part of the service itself.

On the other hand, mocking or stubbing the Data Access Layer and/or Business Logic Layer is not necessary. In fact, it is preferred that you _don't mock_ these layers when running End-to-End Tests, so that they implicitly verify that all components of your back-end are integrated and functioning properly. This does imply that for every End-to-End test, the data-stores should be initialized and cleaned up appropriately and that End-to-End tests should run sequentially to guarantee proper isolation, similar to how Data Access Tests are run. For this reason, End-to-End tests may (re)use the setup and tear-down logic already implemented for the Data Access Tests:

[Image]

### User Interface Tests

If we move up yet another layer in the Onion Architecture, we exit the domain of the back-end and enter the domain of the front-end. This is the outermost layer of the Onion Architecture, also known as the **Presentation Layer**. Tests that are written for the Presentation Layer are commonly known as **User Interface Tests** or simply as **UI Tests**.

As the name suggests, UI Tests are tests that actually start a _Graphical User Interface_ and then mimic the actions of an ordinary user, such as logging in, navigating through the pages or windows of the application, clicking buttons, entering text and scrolling through content.

To be able to simulate a user like this and integrate them into the build- or release-pipeline, developers must rely on a specialized **UI Testing framework** that has the capabilities to access the graphical elements and input devices (i.e. mouse and keyboard) and write tests to simulate the click on a button, entering text in a text-box or read the contents of a rendered paragraph.

> Examples of popular UI Testing frameworks on the .NET platform are **[CodedUI]()** and **[Selenium]()**, but there are many more to choose from.

UI Tests tend to be relatively costly to implement, because even the most basic work-flows in a User Interface tend to break down into a lot of instructions for the UI Testing framework to perform, and implementing those steps tends to be time-consuming. For example, just for a simple login scenario, one would have to implement something along the following lines:

- Start the User Interface
- Login with username and password:
  * Locate Login-button and click it
  * Wait for login-page to load
  * Locate username-textbox and enter username
  * Locate password-textbox and enter textbox
  * Locate login button and click it
  * Wait for login action to complete
- Assert that expected home-page for logged-in user is shown:
  * Locate control that is unique to this home-page and assert is it found and/or has the expected state
- Close the User Interface

Note that when running UI Tests, a lot of time is spent on initializing the User Interface and waiting for actions (i.e. loading a page) to complete, generally making them the slowest type of test to run. This not only impacts execution times during a build or release, but also impacts development time, because developers want to run and re-run their tests on a local machine quite often to verify if everything is (still) working as expected. Whereas a thousand unit tests may be executed within a matter of seconds, it is not unusual for one single UI Test to take up to 30 seconds to complete. 

Moreover, UI Tests tend to be **more fragile** than all other types of tests, because subtle changes in the UI can easily break existing UI tests. To make matters worse, complete redesigns of the UI may require all UI Tests to be refactored and/or re-implemented, even if the basic functionality of the application hasn't changed. 

These characteristics put UI Tests at the top of the Test Pyramid as the slowest and most expensive types of tests, and one should carefully consider to which extend the benefits of UI Tests outweigh their costs.

This is not to say that UI Tests should rarely if ever be implement, because having _some_ UI Tests can be of great value to a project.   





    