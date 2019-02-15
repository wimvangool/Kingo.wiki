[So now that we have a little context on Service-Oriented Architecture](https://github.com/wimvangool/Kingo/wiki/SOA-2.5), let's take a look at the **internal structure** of a MicroService. As discussed earlier, a MicroService is a single, logical unit that consists of a **public contract** or **interface** and a **private** or **hidden implementation** of that contract. **Hidden** in this sense means that no other service or client in the service-landscape should ever be _directly_ dependent on it, implying that, as long as the contract is stable, the implementation of a service can be updated, refactored or completely replaced by another implementation (i.e. other platform or programming language), without needing to make modifications to other services or components.

In addition, the service (i.e. its visible part, the **contract**) is **versioned**, so that services can **integrate** with a specific version of another service. _How_ to version a service is beyond the scope of this chapter (we discuss that [here]()), but for now it's useful to know that applying NuGet's **[semantic versioning](https://docs.microsoft.com/en-us/nuget/reference/package-versioning)** model works quite well for service-contracts. This versioning strategy suggests that every service should have a version-number of **Major.Minor.Revision** (e.g. 1.2.7) and an optional post-fix that can be used to indicate that the contract is a **pre-release version** (e.g. 3.5.0-beta).

> These are the architectural guidelines that make each service **compile-time independent** from one another.

As such every MicroService can be modeled as depicted below:

[Image]

### Service Contracts

The contract of a service is a library that contains all **messages** that can either be **sent** or **received** by that service. There are basically **four** types of messages that can be defined inside a contract:

- **Commands**, which represent a **request** to perform a specific operation (i.e. execute business logic/mutate data).
- **Events**, which represent that 'something happened' or 'something changed' in a service.
- **Request** and **Response**-pairs of **Queries**, where the **Request**-messages represent a **request** to get some data from a service and contain the **parameters** of a query, whereas the **Response**-messages represent the **result** of the query, carrying the requested data.

> Not every query requires parameters to be executed, so some queries may only have a **Response**-message associated
> with them.

#### Commands

**Commands** are messages that represent a **request** to a service to perform a specific (business) operation. These operations usually involve **mutation** of data and saving/committing those changes back to the database (or wherever that data is stored). The code that performs those changes to the data is called the **business logic** of a service. (Along the same lines, the **rules** that serve to check whether or not the mutations are allowed are typically called the **business rules**).

If the operation succeeds, then the changes are not only persisted back to the data-store of that service, but they are also **published a set of events**. Each event typically reflects the change or mutation of a specific piece of data (e.g. **OrderPlacedEvent**), but it can also represent other events of interest to the business (e.g. **FirstEverOrderPlaced**).

If we look at a service as a **black box**, then we can depict it as follows:

[Image]

Of course, Commands can also **fail**. If for some reason the command could not be processed, the service will **return an error**. Reasons for returning an error are when someone is **not authorized** to execute the command, when the command self is **invalid** (e.g. required fields are missing) or certain **business rules were violated** while processing the command. In all such cases, no mutations are performed and no events are published. This can be depected as follows:

[Image]

Because of the nature or intention of commands, the **naming convention for commands** is **Verb-Noun** (much like PowerShell Commands), appended with the _-Command_ postfix. Typical examples are:

- PlaceOrderCommand
- RegisterUserCommand
- StartChatCommand
- etc...

#### Events

**Events** are messages that represent a specific **change**, **fact** or other phenomenon of interest in the system. Events are most commonly used to represent the outcome of a business operation, reflecting the changes made in the system. Like we've seen in the previous use case, operations can be triggered by a **Command**, but they can also be triggered by (other) **Events**.




