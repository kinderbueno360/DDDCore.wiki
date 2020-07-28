# DomainDrivenDesign.Core

You should use Mediator to Raise events and use them in your EventHandler class.
For it, you need first inject the class Mediadiator and your EventHandler class.
In this sample, the IMediator is injected in ProcessCardPaymentCommandHandler and used to Raise the event how you can see.

Inject IMediator

```csharp
      // Inject Mediator
      services.AddScoped<IMediator, Mediator>();

      // Inject Event handlers
      services.AddScoped<IEventHandler<PaymentCreated>, PaymentCreatedEventHandler>();
```

ProcessCardPaymentCommandHandler.cs 

```csharp
   public class ProcessCardPaymentCommandHandler : ICommandHandler<ProcessCardPaymentCommand>
    {
        public const string ProcessCardPaymentCommandShouldNotBeEmpty = "ProcessCardPaymentCommand should not be empty";

        protected IMediator _mediator;

        public ProcessCardPaymentCommandHandler(IMediator mediator)
        {
            _mediator = mediator;
        }

        public Result Execute(Maybe<ProcessCardPaymentCommand> command)
        {
            var payment = command
                    .ToResult(ProcessCardPaymentCommandShouldNotBeEmpty)
                    .OnSuccess(_command => Payment.CreateNewCardPayment
                                                        (
                                                            new Card(new CardNumber(_command.CardNumber), new ExpiryDate(_command.ExpirationDate), new CVV(_command.CVV)),
                                                            Money.FromDecimal(_command.Amount, _command.Currency, new CurrencyLookup()),
                                                            _command.BeneficiaryAlias
                                                        )
                    );

           foreach (Event _event in results.GetEvents())
           {
               _mediator.Raise(_event);
           }
        }

    }
```

## More information

If you want to understand how to create EventHandler like PaymentCreatedEventHandler or the event PaymentCreated to use in Mediator Raise, please go to the Event and EventHandler documentation page to see this information there.

[Event Documentation Page](https://github.com/kinderbueno360/DDDCore/wiki/Event)

[EventHandler Documentation Page](https://github.com/kinderbueno360/DDDCore/wiki/Event-Handler)