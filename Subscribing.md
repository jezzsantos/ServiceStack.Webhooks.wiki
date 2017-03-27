Subscribers to webhook events raised by your services will need to:

1. Creating an public internet endpoint to received the webhook event.
2. Create a webhook subscription to those events, configured with the URL of the public internet endpoint. (by calling `POST /webhooks/subscriptions`)
3. Handle the POSTed request in the public internet endpoint, and do whatever they like with the event and the specific event's data. 

To subscribe to a webhook, you would POST the following, to the subscription service:

```
POST /webhooks/subscriptions
{
    "name": "My Webhook",
    "events": ["hello", "goodbye"],
    "config": {
        "url": "http://myserver/api/incoming",
    }
}
```

where 'hello' and 'goodbye' were the names of the published events raised by that service.