To use the Command you need to create the Command class that extends the ICommand, after you need to Create the Command Handler.

ProcessCardPaymentCommand.cs
```csharp
    public class ProcessCardPaymentCommand : ICommand
    {
        public string CardNumber { get; private set; }

        public string CVV { get; private set; }

        public string ExpirationDate { get; private set; }

        public decimal Amount { get; private set; }

        public string Currency { get; private set; }

        public string BeneficiaryAlias { get; private set; }

        public static Result<ProcessCardPaymentCommand> Create(string cardNumber, string cvv, string expirationDate, decimal amount, string currency, string beneficiaryAlias)
        {
            return Result.Success(new ProcessCardPaymentCommand(cardNumber, cvv, expirationDate, amount, currency, beneficiaryAlias));
        }

        private ProcessCardPaymentCommand(string cardNumber, string cvv, string expirationDate, decimal amount, string currency, string beneficiaryAlias)
        {
            CardNumber = cardNumber;
            CVV = cvv;
            ExpirationDate = expirationDate;
            Amount = amount;
            Currency = currency;
            BeneficiaryAlias = beneficiaryAlias;
        }

        public bool IsValid()
        {
            return true;
        }
    }
```

Bellow we have a Command Handler class

```csharp
     public class ProcessCardPaymentCommandHandler : ICommandHandler<ProcessCardPaymentCommand>
    {
        public const string ProcessCardPaymentCommandShouldNotBeEmpty = "ProcessCardPaymentCommand should not be empty";

        protected IMediatorCQRS _mediator;

        public ProcessCardPaymentCommandHandler(IMediatorCQRS mediator)
        {
            _mediator = mediator;
        }

        public Result Execute(Maybe<ProcessCardPaymentCommand> command)
        {
            return command
                    .ToResult(ProcessCardPaymentCommandShouldNotBeEmpty)
                    .OnSuccess(_command => Payment.CreateNewCardPayment
                                                        (
                                                            new Card(new CardNumber(_command.CardNumber), new ExpiryDate(_command.ExpirationDate), new CVV(_command.CVV)),
                                                            Money.FromDecimal(_command.Amount, _command.Currency, new CurrencyLookup()),
                                                            _command.BeneficiaryAlias
                                                        ).OnSuccess(results=> 
                                                            {
                                                                foreach (Event _event in results.GetEvents())
                                                                {
                                                                    _mediator.Raise(_event);
                                                                }
                                                            })
                    )
                    .OnBoth(result => result);


        }

    }
```