Inject IMediator

```csharp
            // Inject Mediator
            services.AddScoped<IMediator, Mediator>();
```

Using

```csharp
    [ApiController]
    [Route("[controller]")]
    public class PaymentController : ControllerBase
    {
        protected IMediatorCQRS _mediator;

        public PaymentController(IMediatorCQRS mediator)
        {
            _mediator = mediator;
        }
    }
```