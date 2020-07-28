Event Handler

To build you EventHandler you need to extend IEventHandler passing the event class that you would like to handler, for example PaymentCreated that we Create in the Event wiki page.

PaymentCreatedEventHandler.cs
```csharp
 public class PaymentCreatedEventHandler : IEventHandler<PaymentCreated>
    {
        public Task  Handler(Maybe<PaymentCreated> @event)
        {
            return Task.FromResult(true);
        }
    }
```