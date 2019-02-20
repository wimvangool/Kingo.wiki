[<< Implementation & Structure of a MicroService](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure)

In [Part I](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior) of this series, we looked at the **Service Contract** of a MicroService and how it behaves in the service-landscape as a **message-driven state machine**. In [Part II](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure), we looked into the **internal structure** of a MicroService, where we saw that it is build up using the **[Onion Architecture](https://github.com/wimvangool/Kingo/wiki/MicroService-Implementation-&-Structure#The-Onion-Architecture)**.

In this episode, Part III, we will discuss some basic theory and definitions related to **testing** MicroServices, primarily through **automated tests**. In the final part, [Part IV](https://github.com/wimvangool/Kingo/wiki/MicroService-Testing-Strategy), we will go into our specific view on testing a MicroService assuming it's built and behaves as discussed in the previous series. 

### The Test Pyramid

Most developers with some experience on implementing (Micro)Services are familiar with the [Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html). The general idea of the Test Pyramid is that you group or categorize your tests into different _types_ of tests based on the **scope** of these tests - that is, **how many parts** of your service are involved when running these tests. The Test Pyramid is a graphical representation of these groups of tests, shaped like a pyramid, where each **level** of the pyramid indicates **how many** tests of that type you should write in relation to the other types of tests.

There is no canonical form of the Test Pyramid - its representation or the levels (i.e. types of tests) it contains may vary depending on which source you refer to, but the following diagram, found on the [site of Martin Fowler](https://martinfowler.com/bliki/TestPyramid.html), is quite a typical, simple example of it: 

![Test Pyramid Fowler](https://martinfowler.com/bliki/images/testPyramid/test-pyramid.png) 

I chose to show this representation of the Test Pyramid, because, besides the level of tests, it also depicts what the Test Pyramid is essentially about: it's about **balancing** out the advantages (good quality and design) with the disadvantages (time and money spend on writing, running and maintaining) of all these different kinds of tests.

The general consensus among software engineers is that you should always write **a lot** of **simple**, **fast-running** and **narrowly scoped** tests called **Unit Tests**. With 'narrowly scoped' we mean that these **units** you are testing should be kept small - somewhere in the order of individual methods and classes.

As depicted in the Test Pyramid, Unit Tests are meant to **run fast** and should be cheap (i.e. simple) to write and maintain as your code evolves. For this reason, Unit Tests typically only test the correctness of **application code** and do not touch or depend on infrastructural components such as **files**, **databases** or a **service-bus**.

Because Unit Tests should run fast (e.g. running several thousands within a few seconds should be attainable), they provide **quick feedback** to the developer that the changes he made didn't break anything and that the new features (i.e. units) they added work on a basic level.

However, since the scope of Unit Tests is (deliberately kept) limited, they cannot test every aspect of your service, such as whether or not the stored procedures of your database or the mappings of your ORM are working properly. So to test these components of your service, you must also write some tests that **include** these components into the test, essentially **integrating** your **application code** with some or all of the **infrastructural components** and ensuring that they work together as designed.

These types of tests are typically referred to as **Integration Tests**. However, the name of these tests does not imply _which_ or _how much_ components should be integrated and be part of the scope of these tests. In fact, every level of tests above the **Unit Test** level could be considered an **Integration Test**, because the **higher the level of a test** in the Test Pyramid, the **more components are integrated and tested together**.

In the diagram of Fowler, both the Service-level and UI-level tests are forms of **Integration Tests**, for example. The Service-level 

 
    