## Test
`GET /api`
Endpoint used to receive a test response.

```
{
    "name": "contentful-pns-demo",
    "status": "authenticated",
    "version": "1.0.0"
}
```

## Notifications
`POST /api/notify`
Endpoint used to send a Pushwoosh notification to all registered devices. This endpoint is intended to be used by a Contentful webhook, triggered when certain content is published.

```
# Send the following payload to simulate a webhook from Contentful

{
  "sys": {
    "contentType": {
      "sys": {
        "id": "pushNotifications"
      }
    }
  },
  "fields": {
    "title": {
      "en-US": "Test Notification"
    },
    "notificationPayload": {
      "en-US": "This is a notification"
    }
  }
}
```