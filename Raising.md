To raise events from your own services:

1. `Install-Package ServiceStack.Webhooks`
2. Add the `WebhookFeature` to your AppHost (see [[Getting Started]])
3. Add the `IWebhooks` dependency to any of your services
4. Call: `IWebhooks.Publish<TDto>(string eventName, TDto data)`. 

It is as simple as this:

```
internal class HelloService : Service
{
    public IWebhooks Webhooks { get; set; }

    public HelloResponse Any(Hello request)
    {
        Webhooks.Publish("hello", new HelloEvent{ Text = "I said hello" });
    }
}
```

The `data` that you publish with the `eventName` can be any POCO/DTO or none.