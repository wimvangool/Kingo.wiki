### Overview

### Messages - the only way to transfer data
At the boundaries of any typical application, and sometimes within an application, communication is done through _messaging_. When I press a button on a screen, the user interface sends a message to a piece of code that will handle that request, like saving a file or sending my credentials to a domain controller to log me in. When I use a website to make a diner reservation, a message is sent to the webserver that will validate and confirm my reservation. As a result, that server may sent a message in the form of an e-mail to me with a written confirmation so that I don't loose my reservation details when I close my browser afterwards. In other words, messages are everywhere and are key to inter-process communication.

Technically speaking, all messages are just plain data-packets with a **name** and a **payload**. In .NET, and particularly in **WCF**, messages are typically modeled as classes with public fields and/or properties, also known as _Data Transfer Objects_ or _DTO's_. Suppose, for example, we were to build that diner reservation system and wanted to implement the feature of making an online reservation. Central to this Use Case is the `MakeReservationCommand` class, which represents the request of a user wanting to make a reservation:

```csharp

public sealed class MakeReservationCommand
{
    public readonly string ReservationId;
    public readonly DateTimeOffset Time;
    public readonly int NumberOfPeople;

    public MakeReservationCommand(string reservationId, DateTimeOffset time, int numberOfPeople)
    {
        ReservationId = reservationId;
        Time = time;
        NumberOfPeople = numberOfPeople;
    }
}

```

The `MakeReservationCommand` class needs to define at least all information that is required to complete and confirm reservation for a customer. What that information is depends on the business context, of course. In this case it would be enough to know _when_ our guests will arrive (_Time_), _how many_ will stay for diner (_NumberOfPeople_) and under what name the reservation was made (_ReservationId_).

### Validating messages
Unlike 'regular' objects in the Object-Oriented world - you know, the ones that **hide** and **protect** their data to remain in a valid state all the time - messages typically do not validate their data when it's assigned or updated. Their primary goal is to get this data from **A** to **B** - or at least to provide a means to do so - and not to worry about what that data actually is. As such, chances are that sometimes 'bogus data' slips into a message, either purposely or unpurposely. For example, nobody stops me from sending the following message to the webserver once the API has been put into place:

```csharp

// Send a bogus message is perfectly possibly in most scenarios.
var command = new MakeReservationCommand(null, DateTimeOffset.MinValue, -3);

_reservationProxy.MakeReservation(command);

```

