We'll need to import a few namespaces into our application (as shown).
```cs
using CoreMemoryBus;
using CoreMemoryBus.Messaging;
using CoreMemoryBus.Messages;
```
In a message centric application we need a medium to transmit our messages. This is typically called a "message bus".
Publishers publish messages onto the bus. Subscribers respond to messages of interest from the bus.

In this toolset the message bus resides exclusively in-memory (hence the name [```MemoryBus```](https://github.com/CoreMemoryBus/CoreMemoryBus/blob/master/CoreMemoryBus/Messaging/MemoryBus.cs)). Other forms of message bus are network centric.
```cs
var theBus = new MemoryBus();
```
Messages are now the API instead of function calls. 

Lets define one (as below).
```cs
public class Greeting : Message 
{
    public string Text { get; set; }
}
```
It's just an ordinary class. The [```Message```](https://github.com/CoreMemoryBus/CoreMemoryBus/blob/master/CoreMemoryBus.Messages/Message.cs) base class is a "tag" base class with no implementation that allows the [```MemoryBus```](https://github.com/CoreMemoryBus/CoreMemoryBus/blob/master/CoreMemoryBus/Messaging/MemoryBus.cs) to identify this class as something that it can process.

We need a handler to respond to our message type. 

```cs
public class GreetingHandler : IHandle<Greeting>
{
    public void Handle(Greeting msg)
    {
        Console.WriteLine(msg.Text);
    }
}
```
Note the ```IHandle<>``` interface - the message bus introspects for implementations of this interface to route messages to the ```void Handle(...) ``` implementation. 

The "Handler" class is an ordinary class that can have other data, dependencies and implementations (including implementations of ```IHandle<>```).

We need to make the message bus aware of an instance of ```GreetingHandler``` which will handle the message...
```cs
var newHandler = new GreetingHandler();
theBus.Subscribe(newHandler);
```

...then we can publish a message to the bus. The message will be routed to the handler and the respective handler function will fire.
```cs
theBus.Publish(new Greeting {Text = "Hello world"});
```
We'll see the familiar "Hello world" text appear at the console.

_Why would we do all this? It seems pretty complicated for "Hello World"._

Short answer: Decoupling.

With a Message Bus we can decouple the publisher of a message from the receiver. In fact there could be multiple receivers, but the publisher will still be oblivious to this.

_But I can do this already with .net events._ 

Yes - kind of... To hook up a .net event you still need a reference to the relevant event and potentially at least an interface to an object that hosts it. With a message bus (by contrast), the only thing that publishers and handlers require is knowledge of the message and a reference to the message bus.