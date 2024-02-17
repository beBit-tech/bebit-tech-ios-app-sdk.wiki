

## Set User

After the user logs in, you need to provide the user's uid to the sdk, so that the sdk can use it when sending records.

```swift
OmniSegment.login("uid")
```

When the user logs out:

```swift
OmniSegment.logout()
```

## Set Current Page

When the user enters a new page, you need to provide the page key to the sdk, so that the sdk can use it to determine whether to display a popup.

```swift
OmniSegment.setCurrentPage("page_key")
```

## Set Firebase Cloud Messaging Token

> Note: Before using this feature, you need to integrate Firebase SDK into your project and enable GooFirebase services for your app.

You need to provide the user's Firebase Cloud Messaging Token to the sdk, so that the sdk can use it when sending records and push notifications.

```swift
import Firebase

let fcmToken = Messaging.messaging().fcmToken
OmniSegment.setFCMToken(fcmToken)
```

## Enable debug logs

To enable debug logs, add the following code to your application delegate (or scene delegate):

```swift
OmniSegment.enableDebugLogs()
```

## Integrate OmniSegment SDK with webview pages
Add the addOmniSegmentContentController to the WKWebViewConfiguration. This ensures that events within webview pages are tracked by the SDK.

```swift
func makeUIView(context: Context) -> WKWebView {
    let webViewConfiguration = WKWebViewConfiguration()
    webViewConfiguration.addOmniSegmentContentController()

    let webView = WKWebView(frame: .zero, configuration: webViewConfiguration)
    return webView
}

``` 
This step is essential for apps with webview pages, allowing for unified event tracking within the SDK.
