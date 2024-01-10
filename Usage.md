# Usage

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

## Enable debug logs

To enable debug logs, add the following code to your application delegate (or scene delegate):

```swift
OmniSegment.enableDebugLogs()
```