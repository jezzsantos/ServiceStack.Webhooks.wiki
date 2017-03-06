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

<how we use it once we have built it>
 
# Developing your own Plugin

<how we build one>
