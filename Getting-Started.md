Install from NuGet:
```
Install-Package ServiceStack.Webhooks
```

Simply add the `WebhookFeature` in your `AppHost.Configure()` method:

```
public override void Configure(Container container)
{
    // Add ValidationFeature and AuthFeature plugins first

    Plugins.Add(new WebhookFeature());
}
```

Note: You must add the `WebhookFeature` _after_ you use either of these plugins:
* `Plugins.Add(new ValidationFeature();` - this is necessary to validate incoming messages to the `SubscriptionService`
* `Plugins.Add(new AuthFeature());` - not necessary, unless you want to secure access to the `SubscriptionService`.

# Customizing the WebhookFeature

By default, the following components are installed by the `WebhookFeature` (primarily so you can quickly get started with using the feature):

* SubscriptionStore: `MemoryWebhookSubscriptionStore` to store all registered subscriptions
* Event Sink: `AppHostWebhookEventSink` to relay raised events directly from your service to subscribers.

**WARNING:** In production systems these default components will **need to be replaced**, by customizing your configuration of the `WebhookFeature`: 

```
public override void Configure(Container container)
{
    // Register your own subscription store
    container.Register<IWebhookSubscriptionStore>(new MyDbSubscriptionStore());
    // Register your own event sink
    container.Register<IWebhookEventSink>(new MyDbEventSink());

    Plugins.Add(new WebhookFeature();
}
```

* Configure a `IWebhookSubscriptionStore` with one that is more appropriate to more persistent storage, like an OrmLiteStore or RedisStore, or a stores subscriptions using a database of your choice. **WARNING:** If you don't do this, and you continue to use the built-in `MemoryWebhookSubscriptionStore` your subscriptions will be lost when your AppHost is restarted.
* (Optional) Consider configuring a `IWebhookEventSink` with one that introduces some buffering and asynchronicity between raising events and relaying (POSTing) them to registered subscribers, like an Trigger, Queue, Bus-based implementation of your choice. **WARNING:** If you don't do this, and you continue to use the built-in `AppHostWebhookEventSink` your subscribers will be notified in the same thread that you raised the event, which will significantly slow down your services. 

## Subscription Service

You can also customize several things about the 'Subscription Service'.

See [[Subscription Service]] for more details on that.