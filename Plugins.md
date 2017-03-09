These are the known 'Plugins' to the `ServiceStack.Webhooks` framework (as of 10th March 2017):
* [ServiceStack.Webhooks.Azure](https://www.nuget.org/packages/ServiceStack.Webhooks.Azure/) includes an Azure table storage `ISubscriptionStore` for storing subscriptions, and includes an Azure Queue `IEventSink` and an Azure WorkerRole for delivering events to subscribers.
* [ServiceStack.Webhooks.OrmLite](https://www.nuget.org/packages/ServiceStack.Webhooks.OrmLite/) that provides an `ISubscriptionStore` enabling the use of any OrmLite connected store.



If you don't see what you are looking for here, see the [[Building Your Own Plugin]] page for how to get what you need.