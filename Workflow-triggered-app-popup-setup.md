This guide explains how to use the app push mechanism to trigger app popups based on incoming push notification data from Firebase. The mechanism involves evaluating notification data to determine whether to display the message or suppress it.

## Workflow Overview

1. Notifications are received from Firebase through the app push mechanism.
2. If there's omnisegment_data in the incoming data, than using `OmniSegment.handleNotification` method and do not display the message.

## Setup

To handle incoming push notifications and trigger app popups, you would need to do some setup for you app


### 1. Enable remote notification

In order to receive the silent message from firebase, you will need to enable background remote notification for you app
<img width="716" alt="Screenshot 2025-05-01 at 10 48 10 AM" src="https://github.com/user-attachments/assets/c02bd9df-4744-4073-9fd1-4785a3d4da39" />


### 2. To customize the remote notification behavior, you will need to disable `FirebaseAppDelegateProxyEnabled`

Add below into you `Info.plist`

```
<key>FirebaseAppDelegateProxyEnabled</key>
<false />
```

### 3. What you would need to to after set `FirebaseAppDelegateProxyEnabled` to false

- Add APNs Token Forwarding:
```
func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
    Messaging.messaging().apnsToken = deviceToken
}
```
- Handle FCM Token Updates:
```
func messaging(_ messaging: Messaging, didReceiveRegistrationToken fcmToken: String?) {
    print("📲 FCM Token: \(fcmToken ?? "")")
    // Send to your server if needed
}
```
- Register for Push Notifications:
```
UNUserNotificationCenter.current().delegate = self
UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .badge, .sound]) { granted, _ in
    if granted {
        DispatchQueue.main.async {
            UIApplication.shared.registerForRemoteNotifications()
        }
    }
}
```

### 4. Add customize behavior for you notification


```swift
func application(_: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
    Messaging.messaging().apnsToken = deviceToken
}


// For normal notification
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


// For silent notification
func application(
    _: UIApplication,
    didReceiveRemoteNotification userInfo: [AnyHashable: Any],
    fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void
) {
    // Check if 'omnisegment_data' exists in userInfo
    if let omnisegmentData = userInfo["omnisegment_data"] {
        // Handle the notification using OmniSegment
        OmniSegment.handleNotification(userInfo: userInfo)
    }
    // Complete this silent notification handler
    completionHandler(.newData)
}


```