When adopting the **MessageProcessor** in your projects, we advise you to define at least the following projects in your Visual Studio solution:

  1. _YourProject_.Application.Tests (references 3 and 4)
  2. _YourProject_.Application.MessageHandlers (references 3 and 4)
  3. _YourProject_.Application.Commands
  4. _YourProject_.Domain

Project 1 should be a Unit Test project - you're free to choose your framework of choice, as long as it supports the basic plumbing for Setup, Run and Teardown phases. All the other projects should be basic class library projects. For all coding samples, we'll use MSTest.

The dependencies between these projects always go down like a layered architecture and are shown in braces. Notice that the test-project doesn't have a direct reference to 2. This is because the **MessageProcessor** will typically be used to scan this project at runtime to register the message handlers (more on this later). It is of course not forbidden to have a reference from 1 to 2 if required.

You then have two choices: you can either download, compile and reference the **MessageProcessor** sources manually, or you can install it via NuGet, which is the easiest approach if you're not planning on working the sources for yourself. Simply go to the NuGet Package Manager Console in Visual Studio and type **Install-Package MessageProcessor.TestEngine** while selecting project 1. This will install both the **MessageProcessor** core library as well as the TestEngine that goes with it. Secondly, type **Install-Package MessageProcessor.Unity** to install the library that contains the MessageProcessorFactory that was written for the Unity dependency injection framework.

You then should run **Install-Package MessageProcessor** on projects 2 and 4 to install the core library for these projects.

If all goes well, you're now ready for some coding!