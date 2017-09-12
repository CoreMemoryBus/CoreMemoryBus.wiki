Sometimes we need to both send a message and expect a response back at some future time. 
A ```RequestResponseHandler``` facilitates this need by listening to a message stream for
replies corresponding to specific requests and invoking an action when a reply is received.

As before, we'll need to import a few namespaces into our application (as shown).
```cs
using System;
using CoreMemoryBus;
using CoreMemoryBus.Messages;
using CoreMemoryBus.Messaging;
```
We're going to define a fictional Coffee Server that will return specific coffee types to specific users.
```cs
public enum CoffeeType 
{
    None,
    Americano,
    Cappucino,
    Esspresso,
    Hipster,
    Latte,
    Machiatto,
    Ristretto,
}
```

Lets define our Server API in the form of the messages that can be processed. 
An ```ICorrelatedMessage``` is a message containing an identifier (a correlationId) that allows 
us to define an association between the request message and a corresponding reply. 

In our trivial example, the Coffee Server is going to return a "coffee" according to the identity of the "Drinker".

```cs
public class CoffeeRequest : Message, ICorrelatedMessage
{
    public CoffeeRequest(Guid correlationId)
    {
        CorrelationId = correlationId;
    }
    
    public Guid CorrelationId { get; private set; }
    
    public string Drinker { get; set; }
}
```

We'll define a result class that our caller is going to catch - somehow. Note that it is also an
```ICorrelatedMessage```. In this case the correlationId will correspond to the ```CorrelationId``` of the request.
 
```cs
public class CoffeeResult : Message, ICorrelatedMessage
{
    public CoffeeResult(Guid correlationId)
    {
        CorrelationId = correlationId;
    }
    
    public Guid CorrelationId { get; private set; }

    public CoffeeType CoffeeType { get; set; }

    public override string ToString()
    {
        return CoffeeType.ToString();
    }
}
```

Our ```CoffeeServer``` has a very simple implementation, switching on the name of the ```Drinker```. 
Note how the class implements a message handler for a ```CoffeeRequest```. 
Once the drinker is identified it publishes a result to an ```IPublisher``` implementation. The implementation 
in this case will be a ```MemoryBus```.

**NOTE:** Observe how the ```CoffeeResult``` reply message is constructed with the same ```CorrelationId``` as the inbound 
message. It is with this mechanism that we can assure the correct message is created for the correct publisher.

```cs
public class CoffeeServer : IHandle<CoffeeRequest>
{
    private IPublisher Publisher { get; set; }
    
    public CoffeeServer(IPublisher publisher)
    {
        Publisher = publisher;
    }
    
    public void Handle(CoffeeRequest message)
    {
        switch (message.Drinker)
        {
            case "Alice": 
                ReturnCoffee(message, CoffeeType.Hipster); 
                break;
            case "Bob":
                ReturnCoffee(message, CoffeeType.Latte); 
                break;
            default:
                ReturnCoffee(message, CoffeeType.None); 
                break;
        }
    }
    
    private void ReturnCoffee(CoffeeRequest c, CoffeeType type)
    {
        var result = new CoffeeResult(c.CorrelationId){CoffeeType = type};
        
        Publisher.Publish(result);
    }
}
```
Note below, how the Coffee Server is instantiated with the MemoryBus dependency ...
```cs
var theMemoryBus = new MemoryBus();
var coffeeServer = new CoffeeServer(theMemoryBus);
```
... and how the ```MemoryBus``` in turn ```Subscribe```'s to the Coffee Server.

```cs
theMemoryBus.Subscribe(coffeeServer);
```

When we expect a reply to a given message, and we want to take some form of corresponding 
action we can publish our message via a ```RequestResponseHandler```. This implementation 
will observe the message stream on the bus for correlated responses to messages published 
via a ```RequestResponseHandler```. It is instantiated as below. 

**IMPORTANT:** Note the ```Subscribe``` invocation below - this ensures that the 
```RequestResponseHandler``` can listen to the message stream. In our example we're using a
```System.Guid``` as a correlationId via the generic parameter. In practice, the generic parameter
could be a string, integer or any comparable type.

```cs
var responder = new RequestResponseHandler<Guid>(theMemoryBus);
theMemoryBus.Subscribe(responder);
```

In our example we'll create a number of distinct requests. The ```RequestResponseHandler``` will 
ensure that the correct "coffee" is prepared for the correct request by separating the requests according to 
their ```CorrelationId```.

Note how we create the Guid in this example. 
* We are not concerned about the actual value of the correlationId. 
* We are concerned with the uniqueness of this value to ensure the uniqueness of the 
request. 

```cs
var request1 = new CoffeeRequest(Guid.NewGuid()) { Drinker = "Alice" };
var request2 = new CoffeeRequest(Guid.NewGuid()) { Drinker = "Bob" };
var request3 = new CoffeeRequest(Guid.NewGuid()) { Drinker = "Charles" };
```

Finally, we publish the ```CoffeeRequest``` via the ```RequestResponseHandler``` so it can 
listen for the response in the message stream.

We create a callback, implemented here as a lambda function which will assign the correct result to it's
corresponding placeholder and emit the result to the console. The Lambda parameter is explicitly defined
so that the compiler can infer the result type to pass to the ```RequestResponseHandler```.

```cs
CoffeeResult result1, result2, result3;

responder.Publish(request1, (CoffeeResult x) => {result1 = x; Console.WriteLine(x); });
responder.Publish(request2, (CoffeeResult x) => {result2 = x; Console.WriteLine(x); });
responder.Publish(request3, (CoffeeResult x) => {result3 = x; Console.WriteLine(x); });
```
