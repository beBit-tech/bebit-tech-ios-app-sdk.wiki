# App Banner integration

App Banner is a **Data Only** API. OmniSegment selects the eligible banner and returns its content as JSON. Your app is responsible for parsing the JSON and rendering the native UI.

> [!IMPORTANT]
> App Banner requires OmniSegmentKit 1.1.0 or later and iOS 13 or later.

## Before you start

Make sure that:

- OmniSegmentKit is installed and initialized.
- You have received the `pageKey` and `bannerKey` configured for the banner.
- Your app supports the agreed JSON content schema.

`pageKey` and `bannerKey` identify the banner to request. The SDK does not create a view or insert content into a WebView.

## Banner content

`delivery.contentJSON` is a JSON string containing only `PAYLOAD.data.options.content` from the selected banner. It does not contain the complete `/get-web-popup` response.

A card banner can look like this:

```json
{
  "type": "card",
  "card": {
    "device": "mobile",
    "image": {
      "enabled": false,
      "customRatio": {}
    },
    "image_src": null,
    "title": {
      "enabled": false,
      "text": "Banner title"
    },
    "description": {
      "enabled": true,
      "text": "Banner description",
      "color": "#262626",
      "fontSize": 14,
      "textAlign": "left"
    },
    "ctaButton": {
      "enabled": true,
      "text": "Learn more",
      "style": "text",
      "color": "#10A1B5",
      "fontSize": 14,
      "textAlign": "left"
    },
    "appearance": {
      "topMargin": 16,
      "bottomMargin": 16,
      "backgroundColor": "#f5f9fb",
      "borderRadiusTopLeft": 12,
      "borderRadiusTopRight": 12,
      "borderRadiusBottomLeft": 12,
      "borderRadiusBottomRight": 12
    },
    "closeButton": {
      "enabled": true,
      "size": 20,
      "color": "#C8C8C8"
    },
    "redirectUrl": "https://example.com"
  }
}
```

Use the top-level `type` to select the renderer. For each optional block, check `enabled` before rendering it and handle missing or `null` values safely. The available fields may vary with the banner configuration, so the app should ignore fields it does not use.

## Request and display a banner

Keep the returned request while the screen needs the result. Keep the delivery while the displayed banner can still be clicked or closed.

```swift
import OmniSegmentKit

final class HomeViewController: UIViewController {
    private var bannerRequest: OSGBannerRequest?
    private var bannerDelivery: OSGBannerContentDelivery?

    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)

        OmniSegment.setCurrentPage("home")
        loadBanner()
    }

    private func loadBanner() {
        bannerRequest = OmniSegment.requestBannerContent(
            pageKey: "home",
            bannerKey: "home_top"
        ) { [weak self] result in
            guard let self else { return }

            switch result.status {
            case .content:
                guard let delivery = result.delivery else { return }

                renderBanner(from: delivery.contentJSON) { [weak self] in
                    self?.bannerDelivery = delivery
                    delivery.reportDisplayed()
                }

            case .noContent:
                bannerDelivery = nil
                hideBanner()

            case .failed:
                bannerDelivery = nil
                hideBanner()
                handleBannerError(result.error?.code)

            @unknown default:
                bannerDelivery = nil
                hideBanner()
            }
        }
    }

    func bannerWasTapped() {
        bannerDelivery?.reportClicked()
    }

    func bannerWasClosed() {
        bannerDelivery?.reportClosed()
        bannerDelivery = nil
        hideBanner()
    }

    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        bannerRequest?.cancel()
        bannerRequest = nil
    }
}
```

Call `reportDisplayed()` only after the banner is actually visible. Call `reportClicked()` and `reportClosed()` when those actions occur. Each method is safe to call more than once for the same delivery.

## Result status

| Status | Meaning | Recommended handling |
| --- | --- | --- |
| `content` | Banner content is available in `delivery.contentJSON`. | Parse the JSON, render the banner, and report its lifecycle events. |
| `noContent` | No eligible banner is available. This is not an error. | Hide the banner or leave the area empty. |
| `failed` | The request could not be completed. | Hide the banner and inspect `result.error?.code`. |

## Error codes

| Code | Meaning |
| --- | --- |
| `invalidArgument` | `pageKey` or `bannerKey` is empty or contains only whitespace. |
| `notInitialized` | `OmniSegment.initialize` has not been called. |
| `network` | A network request failed. |
| `timedOut` | The request did not finish within the SDK deadline. |
| `invalidContent` | The returned content does not match the expected JSON contract. |
| `internal` | An internal SDK or App Banner service error occurred. |

## Cancellation

Call `cancel()` when the screen no longer needs a pending result. A cancelled request does not call its completion handler.

```swift
bannerRequest?.cancel()
bannerRequest = nil
```

Do not cancel the request immediately after creating it.

## Objective-C request example

```objc
self.bannerRequest = [OmniSegment
    requestBannerContentWithPageKey:@"home"
                          bannerKey:@"home_top"
                          completion:^(OSGBannerContentResult *result) {
    if (result.status == OSGBannerContentStatusContent) {
        OSGBannerContentDelivery *delivery = result.delivery;
        [self renderBannerFromJSON:delivery.contentJSON completion:^{
            self.bannerDelivery = delivery;
            [delivery reportDisplayed];
        }];
    } else if (result.status == OSGBannerContentStatusNoContent) {
        [self hideBanner];
    } else {
        [self handleBannerError:result.error.code];
    }
}];
```
