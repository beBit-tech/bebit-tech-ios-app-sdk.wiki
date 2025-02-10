## Handling image_url in the App to Display Image Notifications

Firebase SDK supports displaying images in push notifications. The app must specifically handle data.image_url to display an image in the notification.

Before testing, make sure you have already setup the image_url key/value in omnisegment app push template page.

iOS requires using UNNotificationServiceExtension to download and display images.

You need to follow up this [Official Ducument](https://firebase.google.com/docs/cloud-messaging/ios/send-image) to add notification service extension.

Modify NotificationService.swift to download image_url and display the image.

```swift
import UIKit
import UserNotifications

class NotificationService: UNNotificationServiceExtension {
    var contentHandler: ((UNNotificationContent) -> Void)?
    var bestAttemptContent: UNMutableNotificationContent?

    override func didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        self.contentHandler = contentHandler
        bestAttemptContent = (request.content.mutableCopy() as? UNMutableNotificationContent)

        // Extract image URL from notification payload
        if let bestAttemptContent = bestAttemptContent,
           let userInfo = request.content.userInfo as? [String: Any],
           let fcmOptions = userInfo["fcm_options"] as? [String: Any],
           // Image url will in fcmOptions
           let imageUrlString = fcmOptions["image"] as? String,
           let imageUrl = URL(string: imageUrlString)
        {
            print("🌍 Downloading image from: \(imageUrlString)")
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
        let tempFileURL = FileManager.default.temporaryDirectory.appendingPathComponent("image.jpg")

        URLSession.shared.dataTask(with: url) { data, _, _ in
            guard let data = data else {
                completion(nil)
                return
            }

            do {
                try data.write(to: tempFileURL)
                let attachment = try UNNotificationAttachment(identifier: "image", url: tempFileURL, options: nil)
                completion(attachment)
            } catch {
                print("Error creating attachment: \(error.localizedDescription)")
                completion(nil)
            }
        }.resume()
    }
}

```