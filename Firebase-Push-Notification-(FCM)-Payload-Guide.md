## 1. FCM Payload Structure Received by the App

When a Firebase Cloud Messaging (FCM) push notification is received by the app, the payload format looks like this:
```
{
    "to": "device_token",
    "notification": {
        "title": "New Notification",
        "body": "This is a push notification with an image",
        "sound": "default"
    },
    "data": {
        "customKey": "customValue",
        "image_url": "https://example.com/sample-image.jpg"
    }
}
```