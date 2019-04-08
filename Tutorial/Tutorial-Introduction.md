Arguably the best way to demonstrate how to use a framework to build something is by simply doing so and taking the reader through the thought-process and code-samples. As such, I wanted to show you how to build a MicroService using the Kingo framework by implementing a simple game. The game I chose to implement is **[MasterMind](https://en.wikipedia.org/wiki/Mastermind_(board_game))**.

![MasterMind Game](https://raw.githubusercontent.com/wiki/wimvangool/Kingo/Images/Mastermind.jpg)

_[Source: Wikipedia](https://en.wikipedia.org/wiki/Mastermind_(board_game))_

### Picking a good use case for this tutorial

I chose to implement a _game_ for this tutorial, because I wanted to pick something less boring than your average, over-simplified webshop product-ordering service. Moreover, in contrast to any arbitrary semi real world inventory system, games have a very clear, limited and specific set of rules. This allows me to just define the rules of the game and let you focus on the tutorial and code-samples at hand, instead of distracting you with oversimplified business rules I made up for this tutorial and may unconsciously fabricate in a way that plays to the strengths of the framework, while I _actually_ want it to work in _any_ real-world scenario - like the applications you are developing. 

Of course, I have to pick a game that is neither too simple nor too complex. A game that is too simple won't allow me to demonstrate how to build something that resembles a real Domain Model with some non-trivial complexity. A game that is too complex may cause you to spent too much mental capacity on the game and the business rules, whereas the goal of this tutorial is to learn how to use and apply the Kingo framework.  

All things considered, I feel that MasterMind is a nice fit for this tutorial. It is a non-trivial game with simple yet complex enough (business) rules that will allow for a fun and interesting tutorial. As you will see, I have managed to touch upon almost all features of the framework with this case study. Additionaly, since MasterMind is a codebreaking game, I thought it should appeal to the average software engineer. :) 

### Rules of the MasterMind Game

MasterMind is a **two-player codebreaking game** where one player becomes the **code_maker_** and the other becomes the **code_breaker_**. The codemaker devices a code, consisting of a set of colors in a specific order, and the codebreaker then has to guess that code in a limited amount of attempts or turns.

When the codebreaker starts guessing the code, he simply enters/specifies the code on his turn, and the codemaker provides feedback by showing _how many_ colors are correct both in color and position (represented by black pins in the board-game) and _how many_ colors are correct only in color _but not_ in position (represented by white pins the board-game). Note that the codemaker won't specify to _which_ pegs or pins this feedback refers. Using this feedback, the codebreaker must gradually deduce guess the entire code.

In the original board-game, the two players first decide how many games they are going to play, alternating the role of codebreaker and codemaker. This amount of games must be an even number to even out the odds of winning or losing each game. The codemaker earns one point for each guess of the codebreaker. He earns an extra point when the codebreaker doesn't manage to guess the code within the limited set of turns he has. The player who has earned the most points in the end ultimately wins. 

For a more detailed explanation of the game we, we refer [to Wikipedia](https://en.wikipedia.org/wiki/Mastermind_(board_game)).

### Functional Specification of the MasterMind Game Service

To keep things simple for this tutorial, we are going to turn the MasterMind game into a single-player game, where the player always takes on the role of the codebreaker. The computer will take on the role of the codemaker. When you start a new game, you will have to enter your name and can then just start guessing the code that the computer has generated. The goal is to guess the code in as little turns _and_ as fast as possible.

Since you will be playing against the computer and will always be the codebreaker, our MasterMind Game will not be about beating the computer but about obtaining **high scores**. Each time you correctly guess the code the computer has generated, the total number of guesses and the total time it took you to guess the code are stored in a **high score table**. The player who manages to guess the code with the least amount of guesses acquires the top spot in the table. When two players required an equal amount of guesses, the one who required the least amount of time wins over the other player. In the unlikely event that both the amount of guesses and time match completely, the comparison is decided in favor of the player who got the result first. 

Furthermore, the following rules apply:

- The code the computer will generate will consist of **five colors**, each represented as a **number**, to make entry of the code a bit easier
- There will be **ten** colors (numbers **0** to **9**) to choose from
- **Duplicates** (colors that appear more than once in the code) are **not allowed**
- The player (codebreaker) gets a total of **30** turns. If the code is still not guessed correctly after 30 turns, the game is ended and the player earns no spot in the high score table.
- The player may choose to forfeit (quit) the game at any point.

### Technical Specification of the MasterMind Game Service

The MasterMind Game will be built as a single MicroService, containing both the front-end and the back-end of the game. The back-end will be implemented as a server-side module which exposes its functions through a **Restful API**. The front-end will be a simple Console-based User Interface connected to this API.

The entire service will be built using **.NET Core**. In its initial version, we will use **Entity Framework Core** in combination with a **SQL Server** database to manage our domain and data. In later versions, where we are going to explore and implement an Event-Sourcing solution, we will drop Entity Framework in favor of a custom-built approach. In short, our initial design looks like this:

[Image]

> If you prefer to use .NET Framework instead of .NET Core, another ORM-framework or another type of (relational) database, just go ahead: you will still be able to step through and complete the entire tutorial. This tutorial is about learning the Kingo framework, and the framework was specifically designed not to favor any specific platform, technology, database or programming language. In fact, it was specifically designed to support _any_ kind of platform, technology, database or programming language, as long as it is compatible with the .NET ecosystem. Hence, we actually encourage you to experiment with different types of technologies and implement variations of the game, allowing you to explore and experience the flexibility of the framework in this area.  

### Final Remarks

As noted earlier [in the reading guide](https://github.com/wimvangool/Kingo/wiki/Introduction-and-Reading-Guide), the upcoming tutorial will often start each step with a bit of theory on MicroService Design, Implementation or Testing, after which this theory is put into practice by code-samples. I explicitly added the theory for you to understand _why_ we chose to design and implement the framework and/or the MicroService the way we did. This will also hopefully speed up the learning process and shorten the learning curve.

[Now let's get started on MicroService Architecture! >>](https://github.com/wimvangool/Kingo/wiki/MicroService-Contract-&-Behavior)    

   

  

  