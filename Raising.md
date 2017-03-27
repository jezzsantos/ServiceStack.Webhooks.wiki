To raise events from your own services:

1. `Install-Package ServiceStack.Webhooks`, and add the `WebhookFeature` to your AppHost (see [[Getting Started]])
2. Add the `IWebhooks` dependency to your service
3. Call: `IWebhooks.Publish<TDto>(string eventName, TDto data)`. 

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

The `TDo data` can be any POCO or none.