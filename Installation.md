

## Step 1 - Install OmniSegment

### Swift Installation

#### Swift Package Manager

Add the following dependency to your Package.swift file:

##### swift

```swift
.package(url: "https://github.com/beBit-tech/bebit-tech-ios-app-sdk", from: "0.0.1")
```

#### CocoaPods

> [!IMPORTANT]
> CocoaPods Trunk stopped accepting new versions on 2026-12-02. `pod 'OmniSegmentKit', '<version>'` installs version 1.1.1 or earlier. `pod update` does not report an error and does not install a newer version.

To install a version later than 1.1.1, point the pod at the Git tag of the version. Add the following to your Podfile:

```ruby
target 'YourAppTargetName' do
  use_frameworks!

  pod 'OmniSegmentKit', :git => 'https://github.com/beBit-tech/bebit-tech-ios-app-sdk.git', :tag => '1.1.2-beta.0'
end
```

Then run `pod install`.

To upgrade, change the `:tag` value to the new version, then run `pod install`. The available versions are on the [Releases page](https://github.com/beBit-tech/bebit-tech-ios-app-sdk/releases).


### Objective-C Installation

Add the following to your Podfile:
###### Objective-C
```objc
target 'ObjcApp' do
  use_frameworks!
  
  pod 'OmniSegmentKit', :git => 'https://github.com/beBit-tech/bebit-tech-ios-app-sdk.git', :tag => '1.1.2-beta.0'
  
  target 'ObjcAppTests' do
    inherit! :search_paths
    # Pods for testing
  end
```

Create a bridging header file :
```objc
#ifndef ObjcApp_Bridging_Header_h
#define ObjcApp_Bridging_Header_h

// Add the SDK import
#import <OmniSegmentKit/OmniSegmentKit-Swift.h>

#endif /* ObjcApp_Bridging_Header_h */
```

#### Troubleshooting

> [!IMPORTANT]
If you encounter the error: `'OmniSegmentKit/OmniSegmentKit-Swift.h'` file not found, ensure the following build settings are configured correctly:

- `Set Always Embed Swift Standard Libraries` = Yes
- `Set Enable Modules (C and Objective-C)` = Yes


<!-- #### Option 2: CocoaPods

Add the following to your `Podfile`:

```ruby
pod '...'
``` -->

## Step 2 - Initialize OmniSegment

Call `OmniSegment.initialize` on the first line of `application(_:didFinishLaunchingWithOptions:)` in your application delegate.

###### Swift

```swift
import OmniSegmentKit

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    OmniSegment.initialize("YOUR_API_KEY", tid: "YOUR_iOS_TID")
    // Other launch code, including any trackEvent call, goes after this line.
    return true
}
```

###### Objective-C

```objc
#import <OmniSegmentKit/OmniSegmentKit-Swift.h>

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    [OmniSegment initialize:@"YOUR_API_KEY" withTid:@"YOUR_iOS_TID"];
    // Other launch code, including any trackEvent call, goes after this line.
    return YES;
}
```

> [!WARNING]
> Call `OmniSegment.initialize` before `OmniSegment.trackEvent`, `OmniSegment.login`, and `OmniSegment.logout`. `login` and `logout` each send an event.
>
> An event that the app sends before `OmniSegment.initialize` has an empty `tid` and an empty API key. The OmniSegment server rejects the event with HTTP 403. The SDK does not send the event again, so the event is lost.

Follow these rules to keep the call order correct:

- Call `OmniSegment.initialize` synchronously. Do not put the call inside `Task`, `DispatchQueue.async`, or a completion handler, such as the callback of a remote config request or a login request.
- If your app uses a `UISceneDelegate`, keep `OmniSegment.initialize` in the application delegate. `scene(_:willConnectTo:options:)` runs after `application(_:didFinishLaunchingWithOptions:)`, so an event that the application delegate sends is rejected.
- If your app uses the SwiftUI `App` lifecycle without an application delegate, call `OmniSegment.initialize` in the `init()` of your `App` struct.

###### Swift (SwiftUI)

```swift
import OmniSegmentKit
import SwiftUI

@main
struct YourApp: App {
    init() {
        OmniSegment.initialize("YOUR_API_KEY", tid: "YOUR_iOS_TID")
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

To check the call order, call `OmniSegment.enableDebugLogs()` before `OmniSegment.initialize`, then start the app from a terminated state. If the Xcode console prints `Send event to server failed, statusCode: 403`, an event was sent before `OmniSegment.initialize`.