ServiceStack.Webhooks supports the ability to fit within any architecture you may have your services deployed in.

![](https://raw.githubusercontent.com/jezzsantos/ServiceStack.Webhooks/master/docs/images/Webhooks.Architecture.PNG)

It's as simple as providing your own [IWebhookEventSink](https://github.com/jezzsantos/ServiceStack.Webhooks/blob/master/src/Webhooks.Interfaces/IWebhookEventSink.cs).
And plugging it into your `WebhookFeature`.

**WARNING:** The built-in [AppHostWebhookEventSink](https://github.com/jezzsantos/ServiceStack.Webhooks/blob/master/src/Webhooks/AppHostWebhookEventSink.cs) (the one that is used if you don't configure your own) is _extremely_ limited in what it does. It runs in-proc with your service request pipeline and attempts to raise events to _all_ subscribers on the _same_ thread as the thread that raises the event from your service! That means that your service API call is going to sit there while events are delivered to every subscriber (across the network). This is great for functional testing, but rubbish in production environments.

You **absolutely need** to swap it out for something that is far more scalable, reliable and performant.

And that means, you need to get a `ÌWebookEventSink` from somewhere else (See [[Plugins]] page for the ones we know about), or build one yourself.

We are hoping people will create their own and open source them for others, but if that's not you no problem. Create what you need, plug it in and go.

Lets see how:

# Installing your own Plugin

This part is easy, once you have your plugin in either a nuget package or referenced the same solution as your ''WebhookFeature'.

```
public override void Configure(Container container)
{
    // Register the ValidationFeature and AuthFeature first
    Plugins.Add(new ValidationFeature());
    Plugins.Add(new AuthFeature(...));

    // Register your own IWebhookSubscriptionStore and IWebhookEventSink
    container.Register<IWebhookSubscriptionStore>(new YourDbSubscriptionStore());
    container.Register<IWebhookEventSink>(new YourEventSink());

    Plugins.Add(new WebhookFeature
    {
        .. any customization for your environment
    });
}
```

# Developing your own Plugin

Before you cut any code, you will need a plan for your new plugin (`IWebhookEventSink`).
In general the sink plugin is going to need two parts.

The first part is generally going to need to use some (asynchronous) and reliable, messaging technology that wont fail, and that stores-and-forwards the event for the second part to pick up and deliver to all subscribers.

There are many ways to do this, but the common ones are using a ServiceBus or Queue as the first part, and having another process do the second part.

You can see an example of that pattern in the [](https://github.com/jezzsantos/ServiceStack.Webhooks.Azure) plugin. But there are others.

The choice is yours.

Please consider the following in your design:

* All events that are raised from your service, will be passed (synchronously) from your service code to the configured `ÌWebhookEventSink`. Therefore, you will want to avoid doing too much processing at this point, otherwise calls to your service will suffer that performance penalty every time.
* You will want whatever process that picks up the events and deliver them to subscribers (the Relay) to do that reliably, otherwise if events are lost subscribers don't get notified, and downstream tool-chains that rely on those webhooks won't be executed. Not a fabulous user experience for your subscribers.
* The component that you choose to 'relay' events to subscribers, is likely to implement some kind of timeout and some kind of retry mechanism, since you don't want to assume that subscribers enpoints are always online all the time, and that their subscription configuration is necessarily valid at the time of delivery. And just quietly, a reminder about these [fallicies](https://en.m.wikipedia.org/wiki/Fallacies_of_distributed_computing) 

Having said all that, there are a bunch of cloud based technologies that do all that worrying for you, all you have to do is learn how to use them, and use them as they are intended to be used.

Then once you have all that sorted, create your 'IWebhookEventSink', and plug it in as we have shown you above.