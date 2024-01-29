
The OmniSegment for iOS library is compatible with iOS 13 and later versions.

## Step 1 - Install OmniSegment

#### Swift Package Manager

Add the following to your `Package.swift` file:

```swift
.package(url: "https://github.com/beBit-tech/bebit-tech-ios-app-sdk", from: "0.0.1")
```

<!-- #### Option 2: CocoaPods

Add the following to your `Podfile`:

```ruby
pod '...'
``` -->

## Step 2 - Initialize OmniSegment

To import the OmniSegment library and initialize it, add the following code to your application delegate:

###### Swift

```swift
import OmniSegment

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    OmniSegment.initialize("YOUR_API_KEY", tid: "YOUR_iOS_TID")
}
```

<!-- ##### Objective-C

```objc
@import OmniSegment;

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    [OmniSegment initialize:@"YOUR_API_KEY" tid:@"YOUR_iOS_TID"];
}
``` -->

If your app is using a UISceneDelegate, ensure that you include your OmniSegment initialization code in the `SceneDelegate`.

###### Swift

```swift
import OmniSegmentKit

func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
    OmniSegment.initialize("YOUR_API_KEY", tid: "YOUR_iOS_TID")
}
```

<!-- ##### Objective-C

```objc
@import OmniSegment;

- (void)scene:(UIScene *)scene willConnectToSession:(UISceneSession *)session options:(UISceneConnectionOptions *)connectionOptions {
    [OmniSegment initialize:@"YOUR_API_KEY" tid:@"YOUR_iOS_TID"];
}
``` -->