```cs
using System;
using CoreMemoryBus;
using CoreMemoryBus.Messages;
using CoreMemoryBus.Messaging;
```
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
            case "Frank": 
                ReturnCoffee(message, CoffeeType.Hipster); 
                break;
            case "Ah Hong":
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
```cs
var theMemoryBus = new MemoryBus();
var coffeeServer = new CoffeeServer(theMemoryBus);
theMemoryBus.Subscribe(coffeeServer);
```
```cs
theMemoryBus.Subscribe(coffeeServer);
```
```cs
var responder = new RequestResponseHandler(theMemoryBus);
theMemoryBus.Subscribe(responder);
```
```cs
var request1 = new CoffeeRequest(Guid.NewGuid()) { Drinker = "Frank" };
var request2 = new CoffeeRequest(Guid.NewGuid()) { Drinker = "Ah Hong" };
var request3 = new CoffeeRequest(Guid.NewGuid()) { Drinker = "Martin" };
```
```cs
CoffeeResult result1, result2, result3;

responder.Publish(request1, (CoffeeResult x) => {result1 = x; Console.WriteLine(x); });
responder.Publish(request2, (CoffeeResult x) => {result2 = x; Console.WriteLine(x); });
responder.Publish(request3, (CoffeeResult x) => {result3 = x; Console.WriteLine(x); });
```
