# Built-in Plugins

This project, and [ServiceStack.Webhooks](https://www.nuget.org/packages/ServiceStack.Webhooks) provides a few plugin that can be used right away without any other nuget packages, they are:

* [AppHostEventSink](https://github.com/jezzsantos/ServiceStack.Webhooks/blob/master/src/Webhooks/AppHostEventSink.cs) - the built-in and default `IEventSink` that delivers events to subscribers in-proc with the service that raised the event. Great for testing, crappy for production.
* [MemorySubscriptionStore](https://github.com/jezzsantos/ServiceStack.Webhooks/blob/master/src/Webhooks/MemorySubscriptionStore.cs) - the built-in and default `ISubscriptionStore` that saves subscriptions in the memory of your service. Great for testing, crappy for production.
* [CacheClientSubscriptionStore](https://github.com/jezzsantos/ServiceStack.Webhooks/blob/master/src/Webhooks/CacheClientSubscriptionStore.cs) - an `ISubscriptionStore` using the currently registered `ICacheClient`. If you already have your own `ICacheClient` registered in your AppHost and want to use that store as your subscription store, you can simply just register the `CacheClientSubscriptionStore` as your `ISubscriptionStore`:


# Community Provided Plugins

These are the known additional 'Plugins' to the `ServiceStack.Webhooks` framework (as of 10th March 2017):

## [ServiceStack.Webhooks.Azure](https://www.nuget.org/packages/ServiceStack.Webhooks.Azure/) 

This plugin includes an Azure table storage `ISubscriptionStore` for storing subscriptions, and includes an Azure Queue `IEventSink` and an Azure WorkerRole for delivering events to subscribers.


## [ServiceStack.Webhooks.OrmLite](https://www.nuget.org/packages/ServiceStack.Webhooks.OrmLite/) 

This plugin provides an `ISubscriptionStore` enabling the use of any OrmLite connected store.

To make use of [OrmLiteSubscriptionStore](https://github.com/jezzsantos/ServiceStack.Webhooks/blob/b325238584cc95e31f1c9c8633e77107bbcfd1cc/src/Webhooks.OrmLite/OrmLiteSubscriptionStore.cs) you first need to install the [OrmLite NuGet package of the RDBMS](https://github.com/ServiceStack/ServiceStack.OrmLite#download) you wish to use then register the Dialect Provider and connection string you wish to use, e.g:

```
container.Register<IDbConnectionFactory>(c => 
    new OrmLiteConnectionFactory(connectionString, SqlServer2012Dialect.Provider));
```

Which is used to register the OrmLiteSubscriptionStore:

```
container.Register<ISubscriptionStore>(c => 
    new OrmLiteSubscriptionStore(c.Resolve<IDbConnectionFactory>()));

//Create WebhookSubscription and SubscriptionDeliveryResult tables if they don't exist
container.Resolve<ISubscriptionStore>().InitSchema();
```

# Build Your Own Plugin

If you don't see what you are looking for here, see the [[Building Your Own Plugin]] page for how to get what you need.