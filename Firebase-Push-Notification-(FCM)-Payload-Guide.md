## 1. FCM Payload Structure Received by the App

When a Firebase Cloud Messaging (FCM) push notification is received by the app, the payload format looks like this:
```json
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

## 2. Handling image_url in the App to Display Image Notifications

Firebase SDK supports displaying images in push notifications. The app must specifically handle data.image_url to display an image in the notification.

Before testing, make sure you have already setup the image_url key/value in omnisegment app push template page.

iOS requires using UNNotificationServiceExtension to download and display images.

Modify NotificationService.swift to download image_url and display the image.

```swift
import UserNotifications
import UIKit

class NotificationService: UNNotificationServiceExtension {
    var contentHandler: ((UNNotificationContent) -> Void)?
    var bestAttemptContent: UNMutableNotificationContent?

    override func didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        self.contentHandler = contentHandler
        bestAttemptContent = (request.content.mutableCopy() as? UNMutableNotificationContent)
        
        if let bestAttemptContent = bestAttemptContent,
           let imageUrlString = bestAttemptContent.userInfo["image_url"] as? String,
           let imageUrl = URL(string: imageUrlString) {
            
            downloadImage(from: imageUrl) { attachment in
                if let attachment = attachment {
                    bestAttemptContent.attachments = [attachment]
                }
                contentHandler(bestAttemptContent)
            }
        } else {
            contentHandler(bestAttemptContent ?? request.content)
        }
    }

    private func downloadImage(from url: URL, completion: @escaping (UNNotificationAttachment?) -> Void) {
        URLSession.shared.dataTask(with: url) { data, response, error in
            guard let data = data, let tempFileURL = FileManager.default.temporaryDirectory.appendingPathComponent("image.jpg"),
                  (try? data.write(to: tempFileURL)) != nil,
                  let attachment = try? UNNotificationAttachment(identifier: "image", url: tempFileURL, options: nil) else {
                completion(nil)
                return
            }
            completion(attachment)
        }.resume()
    }
}
```