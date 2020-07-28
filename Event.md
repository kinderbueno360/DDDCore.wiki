Event

We need to create the Event to Dipatch in Entity or on Command Handler and Handler it in a Event Handler class.

PaymentCreated.cs

```csharp
public class PaymentCreated : Event
    {
        public PaymentCreated() : base(Guid.NewGuid(), Guid.NewGuid()) 
        { }
    }
```