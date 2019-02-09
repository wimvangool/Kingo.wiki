[<< Back to Part I](https://github.com/wimvangool/Kingo/wiki/Evolution-of-SOA-and-MicroService-Design-(Part-I))

Given the problems of RPC-style communication, people began to realize that we needed to move towards **asynchronous communication** between services. Asyncronous communication, e.g. by using **events** to transfer data from one service to another, was not entirely new, but it was only used in special use cases, because asynchronous communication didn't play well with distributed transactions. You have to realize that the mindset of the time was to hang on to the [ACID-properties](https://en.wikipedia.org/wiki/ACID_(computer_science)) for data, even if that data was now spread out over multiple services and databases.

#### SOA 2.0: Asynchronous by default

Using asynchronous communication as the default communication-style between services (especially events), meant that services now became much more **run-time independent**, with the occiasional exception where synchronous communication was still required (e.g. requesting an access-token from an OAuth Service), but it also meant we had to drop the guarantees of absolute data consistency between services ([which guarantee we never truly got anyway](https://en.wikipedia.org/wiki/CAP_theorem)).

Consequently, we had to accept that a change in one service would gradually ripple through the system, instead of updating **N** services pretty much at once (or none at all) - something that is now commonly known as **[eventual consistency](https://en.wikipedia.org/wiki/Eventual_consistency)**.

At first, many people, primarily database administrators, who had been brought up in a world of atomicity and consistency, were worried we would end up with the same problems we were trying to solve in the first place: having multiple copies of data that were out-of-sync, resulting in lots of confusion and errors. Fortunately, these dark scenarios never really materialized, because people have been working with systems and sources that were eventual consistent for ages before computers even existed, and the requirement to retain full atomic consistency in a distributed system for it to function properly turned out to be _an artificial one_.

The move towards asynchronous, event-driven architectures _did_ force us to rethink some patterns we used to apply, especially regarding implementation of long-running processes (or **[saga's](https://microservices.io/patterns/data/saga.html)** as they were now called), but it was well worth the effort. Instead of having process services **coordinating** or **orchestrating** an entire process top-down, we now much more often used **[choreography](https://stackoverflow.com/questions/4127241/orchestration-vs-choreography)** to execute an entire process from begin to end.

[Image]

[The service types we defined in the first era](https://github.com/wimvangool/Kingo/wiki/Evolution-of-SOA-and-MicroService-Design-(Part-I)#service-types) remained for the most part, but their roles and design slightly changed over time. For example, since we no longer needed process services to implement long running processes, they were now used to _reconstruct_ the current state of a process by **monitoring** the events of a process. This way, the state or progress of a long running process can be displayed in a user interface and/or it can be used to manually or automatically _control_ these processes, if necessary.


...