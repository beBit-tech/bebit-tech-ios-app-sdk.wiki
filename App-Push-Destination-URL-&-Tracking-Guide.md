## Purpose

To effectively track user behavior related to app push notifications, specific actions are required upon receiving app push data.

## For Version 1.0.10 or Higher
For version 1.0.10 and above, you can simply use the handleNotification method to track the click of the app push.

### Usage

Parameters

1. userInfo: the data of the push notification
2. isUserClicked: Wether to track this push notification

```swift
OmniSegment.handleNotification(userInfo: userInfo, isUserClicked: true)
```

### Example

```swift
    private func handleNotification(_ userInfo: [AnyHashable: Any]) {
        OmniSegment.handleNotification(userInfo: userInfo, isUserClicked: true)
    }
```

## For Versions Below 1.0.10

For those versions below 1.0.10, for more detailed instructions, refer to the [App Push Destination URL & Tracking Guide](https://github.com/beBit-tech/omnisegment-api-docs/wiki/App-Push-Destination-URL-&-Tracking-Guide#app-push-tracking-guide).