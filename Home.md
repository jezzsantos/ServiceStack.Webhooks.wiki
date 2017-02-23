# Documentation

## How Do Webhooks Work?

In general, Webhooks are a common asynchronous means today for listening to key 'events' raised by online systems, typically over HTTPS. The idea is simple, register a callback URL to call when an event is raised, and the system will POST you something to that URL when the event is raised. You register the callback URL with the system, and you typically select the event type (which implies a specific DTO of the event). And then you sit back and wait to be called.

Webhooks are a good example of pub/sub architectures, where the consumers of the events are decoupled from the producer of the events.

## How Will Webhooks be Implemented?

In this project, we are basing the subscription model of webhooks on that defined by [GitHub Webhooks](https://developer.github.com/v3/orgs/hooks/#create-a-hook).

In this project, we are going to provide an API that stores subscriptions in a built-in 'Webhooks' service that will be hosted your service (the one that registers the `WebhookFeature` plugin.

In this project, the `IWebhook.Notify<TDto>(string name, TDto data)` singleton, will publish the event to central store (i.e. DB, queue, etc), and a `IWebhookRelay.NotifySubscribers()` will relay all stored events to all registered subscribers. 

There are several points of extensibility in this architecture:

* How and where to store subscriptions (i.e DB, Memory, File, etc) in `IWebhookSubscriptionStore`
* How and where to store published events (i.e. DB, queue, cloud function) in `IWebhookEventStore`
* How to relay events to subscribers (i.e. Cloud function, in-process function, worker role, scheduled process etc.) in `IWebhookRelay`

In this project, there can be several nuget packages that need to deliver each of these components depending on the architecture of your service. 

* The nuget package 'Servicestack.Webhooks' will provide the `WebhookFeature` and subscription service, and `IWebhook` implementation. It may also provide an in-process `InProcWebhookRelay` for relaying events from the service that raised them (stored in Memory/DB).
* The nuget package 'Servicestack.Webhooks.Interfaces' (included in all other packages) will provide all the definitions of all the services and key DTO's involved in all layers of the architecture.
* The nuget package 'Servicestack.Webhooks.Azure' (for example) would provide `IWebhookEventStore` as an Azure queue, and a `QueueWebhookRelay` For relaying queued events to subscribers 