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
    "space": {
      "sys": {
        "type": "Link",
        "linkType": "Space",
        "id": "1234567890"
      }
    },
    "type": "Entry",
    "contentType": {
      "sys": {
        "type": "Link",
        "linkType": "ContentType",
        "id": "pushNotifications"
      }
    },
    "id": "",
    "revision": 1,
    "createdAt": "2017-06-08T18:25:57.258Z",
    "updatedAt": "2017-06-08T18:39:09.700Z"
  },
  "fields": {
    "title": {
      "en-US": "Test Notification from Postman"
    },
    "content": {
      "en-US": "This is a notification"
    }
  }
}
```