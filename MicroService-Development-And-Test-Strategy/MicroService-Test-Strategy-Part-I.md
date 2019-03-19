Designing, implementing, deploying and maintaining high quality software systems is incredibly difficult. For this reason, it is absolutely **essential** to **thoroughly test** your software before you release it to production - and every developers knows this. For this reason, many test-practices have become popular or even standard in the development process: **Unit Testing**, **[Test-Driven Design (TDD)]()**, **[Behavior-Driven Design (BDD)]()**, **[Integration Testing]()**, **[UI Testing]()**, etc. However, even though most developers really want to adopt and apply these practices, it seems that there is no clear guideline or agreement on _how_ or _where_ to apply specific tests or test-practices.

In this two-part series, I would like to present a specific approach to MicroService Testing, based on the [behavioral](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior) and [structural](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure) aspects of a MicroService as discussed previously. The reason for this is that I not only want to describe and standardize the way we build and implement MicroServices with the Kingo framework, but also want to standardize the way we test them. After all, testing and implementation are, in my opinion, completely interwoven with each other. This is exactly the reason why the Kingo framework doesn't only contain libraries for implementing MicroServices, but also for testing them, closely integrating the two approaches. 

On this page, Part I, we will first take a step back and shortly discuss the software development process in a nutshell, reviewing the general practice of designing, implementing and testing software systems. After this introduction, in [Part II](https://github.com/wimvangool/Kingo/wiki/MicroService-Test-Strategy-Part-II), we will look at how to apply his development and test process to a single MicroService.

### Software Development Process in a Nutshell

When you manufacture complex products, tests are typically done at different phases of production. First, the smallest parts are designed and tested in isolation. Then, some parts are assembled into half-products and tested together. Finally, all half-products are assembled together into the final product and different types of tests are performed on the product as a whole. Some of these tests, especially of the individual parts and half-products, may be **automated** by machines that, for example, test the size, flexibility or robustness of a component. Other tests may involve people **manually** assessing the quality of a product. This is often required to assess properties that are hard to measure, like emotional traits - How does it look? How does it feel? Is the product easy to understand and use?  

Software testing works in a similar way. When designing a software system or application, the whole system is always broken into smaller components. In case the global architecture is a **Service Oriented Architecture**, these smaller components are the **MicroServices**, where each MicroService is assigned a very specific role in the system with a specific set of features.

As we've seen in the previous series, MicroServices can on their turn be broken down into different **internal layers and components**, where each layer and/or component has its specific responsibility within the service. On the lowest scale, these layers and components are implemented by **individual classes and functions** - provided you use a high-level programming language such as C# or Java. As such, you can break down Service Oriented software systems into these levels of integration or scale:

[Image]

Just as with manufacturing other types of products, **requirements and design** starts on the highest, architectural scale. At this point, the global vision and objectives of the system are defined. When these are determined, the system is slowly broken up into smaller parts and more precise specifications, moving down to the detailed design of individual (Micro)Services.

When implementation and testing of the system is started, the direction in inverted, first completing the implementation of the smaller components - the internal structure and behavior of each MicroService - and then slowly assembling, integrating and testing them together as entire MicroServices. Finally, when a few MicroServices are deployed and form a system, the system can be tested as a whole.
   
If you've been around long enough, you probably still remember the **V-model** that was used back in the day when the **[Waterfall model](https://en.wikipedia.org/wiki/Waterfall_model)** of software development was still being applied in software project. This model was often used to visualize this process of design from global to increasingly detailed on the left, as opposed to the process of implementation, testing and delivery on the right:

![V-model](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/V-Model.jpg)

_[Source: softwaretestingstudio.com](http://www.softwaretestingstudio.com/wp-content/uploads/2017/04/V-Model-for-Software-Development-Life-Cycle.jpg)_

The Waterfall model process was basically copied from existing, physical product manufacturing processes, where _the entire system_ would be specified and designed up-front. Only after the complete design down to the most detailed level was completed, implementation was finally started, assuming that programmers and testers only had to follow the specifications to fully implement and deliver a working system.

Of course, we now all know software development doesn't really work that way. The most essential problem of the Waterfall model was that there was no short feedback loop to the designers and the business to _validate_ in time that their design described a system of value to the end-users, was technically achievable and that its benefits would outweigh its costs.

This is why the software industry - and many other industries for that matter - have replaced the Waterfall model with **Agile** development, where the product (i.e. software system) is only partially designed up-front and then implemented, tested and deployed in small iterations. However, that _doesn't mean_ the V-model has gone overboard. In fact, it's as relevant as ever; it's just that the process it describes - going from global design towards detailed design and then from implementing and testing individual functions and features towards integrating and testing the whole system - is now followed for each feature and/or iteration. For example, if you are using **[SCRUM](https://en.wikipedia.org/wiki/Scrum_(software_development))**, you may recognize the following steps of the process:

1. Define **Epics** and **Product Backlog Items** _(Global Requirements & Specifications)_
2. **Refine** these Epic and PBI's _(High Level Design)_
3. Break these PBI's down into **Tasks**, sketch some diagrams, think about how to implement it _(Detailed Design)_
4. Pick up a **Task**, start coding and testing with **Unit Tests** _(Coding & Unit Testing)_
5. While completing all Tasks and the entire PBI, add or execute some **Integration Tests** _(Integration Testing)_
6. Build and deploy all your changes to a **Development** or **Test Environment**, where you perform some **System Level Tests** _(System Level Testing)_
7. Deploy the entire system (or at least all things that were changed) to an **Acceptance Environment** where a **Product Owner** and possibly some other **Stakeholders** will perform **User Acceptance Tests** to verify if the team delivered the expected product. _(User Acceptance Testing)_
8. Release the new version to **Production** and go back to **1**. 

### The Test Pyramid

When we zoom in on the right side of the V-model, we see that each phase in the implementation process is accompanied by a **different set or type of tests**. On the smallest scale, we use **Unit Tests** to assert that the functions and classes we implement are correct and error-free. These Unit Tests are meant to **cover every specific execution path** so that the risk for bugs and defects on this level is as low as possible. Because we aim for high code coverage and many functions are typically need to be tested, we often need to write **a lot** of Unit Tests. However, Unit Tests mainly focus on testing code, which ought to make them very **fast and cheap** to run. Should a class or function have an indirect dependency on, for example, the database or the service-bus, then developers often use a **mock** or **stub** to undo this dependency during run-time and to focus the test on the code itself, preventing to having to setup and initialize this infrastructure to execute the Unit Tests.  

If we go up one level higher in the hierarchy, we get to the level of **Integration Tests**. Integration Tests are tests that test large chunks of a MicroService (i.e. individual layers) or the entire service as a whole. In contrast to Unit Tests, Integration Tests _can_ and often _will_ involve the database and other infrastructural components of a service to test whether or not everything is working correctly - as long as these components are still conceptually part of the service. On this level, invocations and communication with other services are still mocked or stubbed.

Because Integration Tests often require developers to (automatically) setup and initialize the infrastructure to test, and using/connecting to this infrastructure (e.g. executing **stored procedures**) is orders or magnitude slower than invoking local functions, Integration Tests are typically **a lot slower and more expensive** to run than simple Unit Tests. However, Integration Tests are not required to achieve the same level of code coverage that Unit Tests do. The basic idea is that Integration Tests can rely on the Unit Tests for correctness of the small parts and focus their attention on the connective tissue between them. In addition, there are much less 'large chunks' than 'small chunks' to test, so you'll often implement **less** Integration Tests than Unit Tests.

When we get to the level of **System Tests** and **User Acceptance Tests**, testing becomes even more slow and expensive. System Level tests are the first type of tests that focus on the integration of different services working together, so they require all services to be **deployed to a specific environment**. In other words, whereas Unit Tests and Integration Tests are executed continuously during the development process, either on a **local development machine** or as part of the **build**, System Level and User Acceptance Tests are executed on a fully operational system. This makes them use much more resources, slower and thus much more expensive to run. As a matter of fact, many tests on this level are **manual tests**, requiring people to click through an application, enter data and report on what they've found (either good or bad), which is obviously more time-consuming and expensive to do than running a bunch of automated tests.

Again, because both Integration Tests and Unit Tests are implemented to ensure that each service is functionally sound and complete, System Tests should focus more on verifying that all services are deployed and working together correctly - Do they exchange messages correctly? Does the entire Ordering Process work from A to Z?

User Acceptance Tests are often used to verify is the system is easy to understand and meets the needs of these users - i.e., the goals the system was designed for. These tests are, of course, essential to the success and adoption of the system, but are also the slowest and most expensive to perform. 

By now you may have noticed that there is a clear pattern here: we start implementation and testing on the lowest scale where we write and execute many but fast and cheap Unit Tests. As we work our way up the scale of integration, tests become slower and more expensive, but with each step we also require less of them, because each layer of tests can rely and build upon the fruits of the tests on the lower scale, focusing on a more specific trait of the system:

![Test Pyramid](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Test-Pyramid.png)

_[Source: martinfowler.com](https://martinfowler.com/bliki/images/testPyramid)_

This pattern can be visualized by the so-called Test Pyramid as depicted above. The broad base of this pyramid reflects the lowest scale, where the Unit Tests are implemented. The pyramid elegantly visualizes how much tests are typically implemented on each level or scale, but also how each new layer of tests builds upon its lower layers.

Note that the Integration Tests are depicted as the Service level in the figure and that the System Level and User Acceptance Tests are represented by the UI tests.

### Performance Tests

Something we did not yet discuss are **performance tests**. Performance tests are automated tests that put a system under load and then measure if it (still) responds within desired time windows and/or doesn't eat up to much memory or other resources.

Strictly speaking, performance tests can be performed or implemented on any level or scale of the system. For example, you could write some Integration Tests that will check the performance of a specific stored procedure of the database. You could even implement performance tests as Unit Tests to measure the performance of an elaborate parsing method.

Nonetheless, most performance tests are performed on the system as a whole (i.e. as System Level Tests). The reason for this is simple: when you want to measure the performance of a system, you should run them on an environment that is as close to the 'real' production environment as possible, integrating all components and services (perhaps with the exception of _external_ services that are, for example, managed and hosted by another company). In many cases the **Acceptance Environment** is used for this, because it often already kind-of-resembles the production environment in terms of configuration and resources. In other cases, a special, temporary environment is constructed for the sole purpose of running performance tests.

An in-depth discussion about load and performance testing is beyond the scope of this series, but for completeness, we didn't want them left unmentioned.

Let us now take a look at how this development process applies to [implementing and testing MicroServices](https://github.com/wimvangool/Kingo/wiki/MicroService-Test-Strategy-Part-II). 

 