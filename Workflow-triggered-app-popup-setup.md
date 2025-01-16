This guide explains how to use the app push mechanism to trigger app popups based on incoming push notification data from Firebase. The mechanism involves evaluating notification data to determine whether to display the message or suppress it.

## Workflow Overview

1. Notifications are received from Firebase through the app push mechanism.
2. If there's omnisegment_data in the incoming data, than using `OmniSegment.handleNotification` method and do not display the message.

## Setup

To handle incoming push notifications and trigger app popups, integrate the following code into the userNotificationCenter(_:willPresent:withCompletionHandler:) method of your UNUserNotificationCenterDelegate implementation.

```swift
func userNotificationCenter(
    _ center: UNUserNotificationCenter,
    willPresent notification: UNNotification,
    withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void
) {
    // Access the notification payload
    let userInfo = notification.request.content.userInfo

    // Check if 'omnisegment_data' exists in userInfo
    if let omnisegmentData = userInfo["omnisegment_data"] {
        
        // Handle the notification using OmniSegment
        OmniSegment.handleNotification(userInfo: userInfo) 
        // Do not display the message
        completionHandler([])
    } else {
        // Default behavior when 'omnisegment_data' is not present
        completionHandler([.alert, .sound, .badge])
    }
}

```