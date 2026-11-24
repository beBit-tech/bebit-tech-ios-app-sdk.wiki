
### Prerequisites
- Import OmniSegment SDK in your SwiftUI project.
- Ensure that the OmniSegment is properly initialized and configured.

## App Open
### Syntax and Usage
###### Objective-C
```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
 
    [OmniSegment enableDebugLogs];

    [OmniSegment initialize:@"Your Key" withTid:@"Your TID"];

    [OmniSegment setAppName:@"test-app"];
    [OmniSegment setBundleId:@"test-BundleId"];
    [OmniSegment setBundleVersion:@"test-BundleVersion"];
    [OmniSegment setFCMToken:@"fcm-token-for-testing"];

    // SET UID if user already login
    [OmniSegment setUidWithUid:@"objcTest20250101"];

    NSString *deviceId = [[[UIDevice currentDevice] identifierForVendor] UUIDString];
    if (deviceId) {
        [OmniSegment setDeviceId:deviceId];
        NSLog(@"deviceId: %@", deviceId);
    } else {
        [OmniSegment setDeviceId:@"test-DeviceId"];
    }

    OSGEvent *event = [OSGEvent appOpen];
    event.location = @"home_page";
    event.locationTitle = @"home_page";
    [OmniSegment trackEvent:event];
    
}
```
###### swift
```swift
import UIKit
import OmniSegmentKit

class AppDelegate: NSObject, UIApplicationDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey : Any]? = nil) -> Bool {

        OmniSegment.initialize("xxxxxx-xxxx-xxxxx-xxxx-xxxxxx", tid: "OA-xxxxxx")
        OmniSegment.enableDebugLogs()
        OmniSegment.setAppName("test app name")
        OmniSegment.setBundleId("test bundle id")
        OmniSegment.setBundleVersion("test bundle version")
        OmniSegment.setDeviceId("test device id")
        OmniSegment.setFCMToken("test fcm token")
        OmniSegment.trackEvent(OSGEvent.appOpen())

        return true
    }
}

```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="893" alt="截圖 2024-02-19 晚上7 42 58" src="https://github.com/beBit-tech/bebit-tech-ios-app-sdk/assets/32828379/5c52fb4c-099a-4e46-b2a5-fc19522830e8">

## App Unsubscribe
### Syntax and Usage

###### Objective-C

```Objective-C
- (void)handleLogout {
    // Track appUnsubscribe event
    OSGEvent *event = [OSGEvent appUnsubscribe];
    event.location = @"sidebar";
    event.locationTitle = @"Sidebar";
    [OmniSegment trackEvent:event];
}
```

###### swift
```swift
private func attemptLogout() {
        DispatchQueue.main.asyncAfter(deadline: .now() + 1) {

            OmniSegment.logout()
            let appUnsubscribe = OSGEvent.appUnsubscribe()
            appUnsubscribe.location = "Home"
            appUnsubscribe.locationTitle = "SewaterApp"
            OmniSegment.trackEvent(appUnsubscribe)
        }
    }
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.


<img width="893" alt="截圖 2024-02-19 晚上7 45 05" src="https://github.com/beBit-tech/bebit-tech-ios-app-sdk/assets/32828379/62125b6a-015c-42b5-8853-db794de46aab">


## Complete Registration
### Syntax and Usage

###### Objective-C
```Objective-C
- (IBAction)registerButtonPressed:(id)sender {
    // Track completeRegistration event
    NSDictionary *label = @{
        @"email": @"user@example.com",
        @"regType": @"google"
    };
    OSGEvent *event = [OSGEvent completeRegistrationWithLabel:label];
    event.location = @"login_page";
    event.locationTitle = @"login_page";
    [OmniSegment trackEvent:event];
}
```

- Tracking when Email is optional:
```Objective-C
- (IBAction)registerButtonPressed:(id)sender {
    NSMutableDictionary *label = [NSMutableDictionary dictionary];
    if (email.length > 0) {
        label[@"email"] = email;
    }
    OSGEvent *event = [OSGEvent completeRegistrationWithLabel:label];
    event.location = @"RegistrationPage";
    event.locationTitle = @"Registration";
    [OmniSegment trackEvent:event];
}
```

###### swift
- Tracking with Email:
```swift
import SwiftUI
import OmniSegment

private func attemptRegistration() {
        isShowingLoader = true
        DispatchQueue.main.asyncAfter(deadline: .now() + 1) {
            isShowingLoader = false
                    
            var event = OSGEvent.completeRegistration(label: ["email": email])
            event.location = "RegistrationPage"
            event.locationTitle = "SweaterApp Registration"
            OmniSegment.trackEvent(event)
        }
    }
```
- Tracking with Registration Type:
```swift
import SwiftUI
import OmniSegment

private func attemptRegistration() {
        isShowingLoader = true
        DispatchQueue.main.asyncAfter(deadline: .now() + 1) {
            isShowingLoader = false
                    
            var event = OSGEvent.completeRegistration(label: ["regType": regType])
            event.location = "RegistrationPage"
            event.locationTitle = "SweaterApp Registration"
            OmniSegment.trackEvent(event)
        }
    }
```
- Tracking when Email is optional:
```swift
import SwiftUI
import OmniSegment

private func attemptRegistration() {
        var label: [String: Any] = [:]
        if !email.isEmpty {
            label["email"] = email
        }

        let event = OSGEvent.completeRegistration(label: label)
        event.location = "RegistrationPage"
        event.locationTitle = "SweaterApp Registration"
        OmniSegment.trackEvent(event)
    }
```
### Explanation
- Every key in `label` is optional. Include a key only when you have a value for it.
- OmniSegment writes these keys to the customer profile: `email`, `regType`, `gender`, `birthdayYear`, `city`, `first_name`, `last_name`. `phone` is not accepted; import it with member data.
- If you have no values, pass an empty dictionary.
- Send this event once, when the registration completes.
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

![截圖 2023-12-27 上午11 48 49](https://github.com/beBit-tech/app-popup-ios-sdk/assets/32828379/5d2d809b-dc0c-460a-a60e-045a4617fc49)

## Add To Cart
### Syntax and Usage

###### Objective-C
```Objective-C
// MainViewController.h

#import <OmniSegmentKit/OmniSegmentKit-Swift.h>

```
```Objective-C
//  MainViewController.m

- (IBAction)btnDonePressed:(id)sender {

    OSGProduct *osgProduct = [[OSGProduct alloc] initWithId:[NSString stringWithFormat:@"%@", productToAdd[@"ID"]] 
                                                      name:productToAdd[@"ProductName"]];
    osgProduct.price = @([productToAdd[@"ProductPrice"] intValue]);
    osgProduct.brand = @"chiikawa";
    osgProduct.sku = @"chiikawawa";
    osgProduct.variant = @"{\"color\": \"white\"}";
    
    OSGEvent *event = [OSGEvent addToCart:@[osgProduct]];
    event.location = @"ProductDetail";
    event.locationTitle = @"ObjcApp";
    event.currencyCode = @"TWD";
    
    [OmniSegment trackEvent:event];
}
```

###### swift
```swift
Button {
    cartManager.addToCart(product: product)

    let productIdString = product.id.uuidString
    let osgProduct = OSGProduct(id: productIdString, name: product.name)
    osgProduct.price = product.price

    var event = OSGEvent.addToCart([osgProduct])
    event.location = "ProductList"
    event.locationTitle = "SweaterApp"
    OmniSegment.trackEvent(event)
} label: {
    Image(systemName: "plus")
        .padding(10)
        .foregroundColor(.white)
        .background(.black)
        .cornerRadius(50)
        .padding()
}

```
### Explanation
- OSGProduct: Represents the product being added. It is created with the product's ID and name, and the price is set.
- OmniSegment.trackEvent: Sends the addToCart event with the product details to OmniSegment.

### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

![截圖 2023-12-27 下午12 00 19](https://github.com/beBit-tech/app-popup-ios-sdk/assets/32828379/e87d7c79-94e3-414e-b3c8-a9aab7e89757)

## Remove from Cart
### Syntax and Usage

###### Objective-C
```Objective-C
//  CartViewController.h
#import <OmniSegmentKit/OmniSegmentKit-Swift.h>

```
```Objective-C
//  CartViewController.m
- (void)tableView:(UITableView *)tableView commitEditingStyle:(UITableViewCellEditingStyle)editingStyle forRowAtIndexPath:(NSIndexPath *)indexPath {
    if (editingStyle == UITableViewCellEditingStyleDelete) {
        NSDictionary *product = self.cartItems[indexPath.row];
        
        // handle product info
        NSNumber *productIdNumber = product[@"ID"];
        NSString *productId = [productIdNumber stringValue];
        
        NSLog(@"Product ID: %@", productId);
        
        OSGProduct *osgProduct = [[OSGProduct alloc] initWithId:productId 
                                                          name:product[@"ProductName"]];
        osgProduct.price = [product[@"ProductPrice"] intValue];
        osgProduct.category = product[@"Category"];
        osgProduct.brand = @"chiikawa";           
        osgProduct.sku = @"chiikawawa";           
        osgProduct.variant = @"{\"color\": \"white\"}";  
        
        // removeFromCart
        OSGEvent *event = [OSGEvent removeFromCart:@[osgProduct]];
        event.location = @"Cart";
        event.locationTitle = @"ObjcApp";
        event.currencyCode = @"TWD";
        [OmniSegment trackEvent:event];
        
    }
}
```
###### swift
```swift
Image(systemName: "trash")
    .foregroundColor(Color(hue: 1.0, saturation: 0.89, brightness: 0.835))
    .onTapGesture {
        cartManager.removeFromCart(product: product)
        
        let productIdString = product.id.uuidString
        let osgProduct = OSGProduct(id: productIdString, name: product.name)

        let event = OSGEvent.removeFromCart([osgProduct])
        event.location = "Cart"
        event.locationTitle = "SweaterApp"
        OmniSegment.trackEvent(event)
    }


```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

![截圖 2023-12-27 下午12 44 22](https://github.com/beBit-tech/app-popup-ios-sdk/assets/32828379/074a21a4-8413-486b-b867-b1c6a2806589)

## Product Clicks
### Syntax and Usage
###### Objective-C
```Objective-C
- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath {
    [tableView deselectRowAtIndexPath:indexPath animated:YES];

    // get product info
    NSDictionary *selectedProduct = self.products[indexPath.row];
    
    OSGProduct *osgProduct = [[OSGProduct alloc] initWithId:[NSString stringWithFormat:@"%@", selectedProduct[@"ID"]] 
                                                      name:selectedProduct[@"ProductName"]];
    osgProduct.price = [selectedProduct[@"ProductPrice"] intValue];
    osgProduct.category = selectedProduct[@"Category"];
    osgProduct.brand = @"chiikawa";           
    osgProduct.sku = @"chiikawawa";           
    osgProduct.variant = @"{\"color\": \"white\"}";  
    
    OSGEvent *event = [OSGEvent productClicked:@[osgProduct]];
    event.location = @"ProductList";
    event.locationTitle = @"ObjcApp";
    event.currencyCode = @"TWD";
    [OmniSegment trackEvent:event];


}
```
###### swift
```swift
import SwiftUI
import OmniSegment

struct ProductDetailView: View {
    var product: Product

    var body: some View {
        ScrollView {}
        .onAppear {
            let productIdString = product.id.uuidString
            let osgProduct = OSGProduct(id: productIdString, name: product.name)
            osgProduct.price = product.price

            let clickEvent = OSGEvent.productClicked([osgProduct])
            clickEvent.location = "Home"
            clickEvent.locationTitle = "SewaterApp"
            OmniSegment.trackEvent(clickEvent)
        }
        .navigationTitle(product.name)
        .navigationBarTitleDisplayMode(.inline)
    }
}


```
### Explanation
- OSGEvent.productClicked tracks the click event along with additional details like location and locationTitle.

### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

![截圖 2023-12-27 下午2 59 49](https://github.com/beBit-tech/app-popup-ios-sdk/assets/32828379/864d3608-0056-4d55-8b1a-e01b36418f1a)

## Add To Wishlist
### Syntax and Usage

###### Objective-C
```Objective-C
- (IBAction)btnMITaxPressed:(id)sender {
    
    OSGProduct *osgProduct = [[OSGProduct alloc] initWithId:@"MI-TAX-001" 
                                                      name:@"Michigan Tax Calculator"];
    osgProduct.brand = @"chiikawa";
    osgProduct.sku = @"chiikawawa";
    osgProduct.variant = @"{\"type\": \"chiikawawa\"}";
    
    OSGEvent *event = [OSGEvent addToWishlist:@[osgProduct]];
    event.location = @"app://product-detail";
    event.locationTitle = @"product-detail";
    event.currencyCode = @"TWD";
    [OmniSegment trackEvent:event];
}
```
###### swift
```swift
     Button {
                    
       let productIdString = product.id.uuidString
       let osgProduct = OSGProduct(id: productIdString, name: product.name)
       osgProduct.price = product.price

       var event = OSGEvent.addToWishlist([osgProduct])
       event.location = "ProductList"
       event.locationTitle = "SweaterApp"
       OmniSegment.trackEvent(event)
                    
                    
    } label: {
        Image(systemName: "heart.fill")
         .padding(8)
         .foregroundColor(.white)
         .background(.black)
         .cornerRadius(50)
         .padding()
    }
```

### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

![截圖 2023-12-27 下午3 45 12](https://github.com/beBit-tech/app-popup-ios-sdk/assets/32828379/c0a8dc98-c2b4-4e38-b526-8ea0aabeda99)

## Checkout
### Syntax and Usage

###### Objective-C
```Objective-C
- (void)processCheckout {
    // get product info
    NSMutableArray *osgProducts = [NSMutableArray array];
    for (NSDictionary *product in self.cartItems) {
        OSGProduct *osgProduct = [[OSGProduct alloc] initWithId:[NSString stringWithFormat:@"%@", product[@"ID"]] 
                                                          name:product[@"ProductName"]];
        osgProduct.price = [product[@"ProductPrice"] intValue];
        osgProduct.category = product[@"Category"];
        osgProduct.brand = @"chiikawa";
        osgProduct.sku = @"chiikawawa";
        osgProduct.variant = @"{\"color\": \"white\"}";
        [osgProducts addObject:osgProduct];
    }
    
    
    OSGEvent *event = [OSGEvent checkout:osgProducts];
    event.location = @"app://cart";
    event.locationTitle = @"cart-page";
    event.currencyCode = @"TWD";
    [OmniSegment trackEvent:event];
    

}
```
###### swift

```swift
import SwiftUI
import OmniSegment

struct CartView: View {
    @EnvironmentObject var cartManager: CartManager
    static var hasSentCheckoutEvent = false

    var body: some View {
            ScrollView {}
            .onAppear {
                OmniSegment.setCurrentPage("cart")
                
                if !Self.hasSentCheckoutEvent {
                    
                    let osgProducts = cartManager.products.map { product in
                    let osgProduct = OSGProduct(id: product.id.uuidString, name: product.name)
                        osgProduct.price = product.price
                        return osgProduct
                     }

                    let event = OSGEvent.checkout(osgProducts)
                    event.location = "CartView"
                    event.locationTitle = "SweaterApp Cart"
                    OmniSegment.trackEvent(event)
                                    
                    Self.hasSentCheckoutEvent = true
                 }
            }
        }
  }
```

### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

![截圖 2023-12-27 下午4 26 15](https://github.com/beBit-tech/app-popup-ios-sdk/assets/32828379/57ec7f90-f3fb-4663-93de-a43cc24b2234)

## Product Impressions
### Syntax and Usage
###### Objective-C
```Objective-C
- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];
    [self reloadData];
    
    NSMutableArray *osgProducts = [NSMutableArray array];
    for (NSDictionary *product in self.products) {
        OSGProduct *osgProduct = [[OSGProduct alloc] initWithId:[NSString stringWithFormat:@"%@", product[@"ID"]] 
                                                          name:product[@"ProductName"]];
        osgProduct.price = [product[@"ProductPrice"] intValue];
        osgProduct.category = product[@"Category"];
        osgProduct.brand = @"chiikawa";
        osgProduct.sku = @"chiikawawa";
        osgProduct.variant = @"{\"color\": \"white\"}";
        [osgProducts addObject:osgProduct];
    }
    
    OSGEvent *event = [OSGEvent productImpression:osgProducts];
    event.location = @"app://product-list";
    event.locationTitle = @"product-list-page";
    event.currencyCode = @"TWD";
    [OmniSegment trackEvent:event];
}
```
###### swift
```swift
NavigationView {
      ScrollView {}
        .onAppear {
            OmniSegment.setCurrentPage("shop")
                        
            let osgProducts = productList.enumerated().map { (index, product) in
            let osgProduct = OSGProduct(id: product.id.uuidString, name: product.name)
            osgProduct.price = product.price
            return osgProduct
          }

             let event = OSGEvent.productImpression(osgProducts)
             event.location = "ProductListPage"
             event.locationTitle = "SweaterApp Product List"
             OmniSegment.trackEvent(event)

          }
```

### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

![截圖 2023-12-27 下午6 15 11](https://github.com/beBit-tech/app-popup-ios-sdk/assets/32828379/eb24cef7-7a81-419e-b544-9a6c191f19de)

#### For pages without products, create a product impression event using an empty OSGProduct list to track page views, ensuring complete user engagement analytics.

### Syntax and Usage

```swift
// Create an empty list of OSGProduct objects
List<OSGProduct> osgProducts = new ArrayList<>();

// Create a product impression event with the empty product list
OSGEvent event = OSGEvent.productImpression(osgProducts);

event.locationTitle = "Pokémon";
event.location = "app://productList";

OmniSegment.trackEvent(event);
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

![截圖 2024-02-02 下午12 18 38](https://github.com/beBit-tech/bebit-tech-ios-app-sdk/assets/32828379/1dc7e70a-ff6d-47b7-b675-2a1d16a05bc3)


## Product detail Impressions
### Syntax and Usage
###### Objective-C
```Objective-C
- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];
    [self registerForKeyboardNotifications];
    [self loadExistingProductData];
    
    OSGProduct *osgProduct = [[OSGProduct alloc] initWithId:[NSString stringWithFormat:@"%@", 
                                                            [self.contentDict valueForKey:@"ID"]] 
                                                      name:[self.contentDict valueForKey:@"ProductName"]];
    osgProduct.price = [[self.contentDict valueForKey:@"ProductPrice"] intValue];
    osgProduct.brand = @"chiikawa";
    osgProduct.sku = @"chiikawawa";
    osgProduct.variant = @"{\"color\": \"white\"}";
    
    OSGEvent *event = [OSGEvent productImpression:@[osgProduct]];
    event.location = @"app://product-detail";
    event.locationTitle = @"product-detail";
    event.currencyCode = @"TWD";
    [OmniSegment trackEvent:event];
}

```
###### swift
```swift
import SwiftUI
import OmniSegment

struct ProductDetailView: View {
    var product: Product
 
    var body: some View {
        ScrollView {}
        .onAppear {
            let productIdString = product.id.uuidString
            let osgProduct = OSGProduct(id: productIdString, name: product.name)
            osgProduct.price = product.price

            let viewDetailEvent = OSGEvent.productImpression([osgProduct])
            viewDetailEvent.location = "Detail"
            viewDetailEvent.locationTitle = "SewaterApp"
            OmniSegment.trackEvent(viewDetailEvent)
        }
        .navigationTitle(product.name)
        .navigationBarTitleDisplayMode(.inline)
    }
}

```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.


<img width="898" alt="截圖 2023-12-27 下午6 47 58" src="https://github.com/beBit-tech/app-popup-ios-sdk/assets/32828379/f7c1ee1d-4bb6-4cca-84f5-b2a288a8623a">

## Purchases
### Syntax and Usage
###### Objective-C
```Objective-C
- (void)processPurchase {
    // get product info
    NSMutableArray *osgProducts = [NSMutableArray array];
    int totalRevenue = 0;
    
    for (NSDictionary *product in self.cartItems) {
        OSGProduct *osgProduct = [[OSGProduct alloc] initWithId:[NSString stringWithFormat:@"%@", product[@"ID"]] 
                                                          name:product[@"ProductName"]];
        osgProduct.price = [product[@"ProductPrice"] intValue];
        osgProduct.category = product[@"Category"];
        osgProduct.brand = @"chiikawa";
        osgProduct.sku = @"chiikawawa";
        osgProduct.variant = @"{\"color\": \"white\"}";
        [osgProducts addObject:osgProduct];
        
        totalRevenue += [product[@"ProductPrice"] intValue];
    }
    
    NSString *transactionId = [NSString stringWithFormat:@"ORDER%ld", (long)[[NSDate date] timeIntervalSince1970]];
    
    OSGEvent *event = [OSGEvent purchaseWithTransactionId:transactionId revenue:@(totalRevenue) products:osgProducts];
    event.location = @"app://cart";
    event.locationTitle = @"cart-page";
    event.currencyCode = @"TWD";
    
    [OmniSegment trackEvent:event];
}
```
###### swift
```swift
Button(action: {
       let osgProducts = cartManager.products.map { product in
       let osgProduct = OSGProduct(id: product.id.uuidString, name: product.name)
       osgProduct.price = product.price
       return osgProduct
   }

       let transactionId = UUID().uuidString
       let revenue = cartManager.total

       var purchaseEvent = OSGEvent.purchase(transactionId, revenue: revenue, products: osgProducts)
       purchaseEvent.location = "CartView"
       purchaseEvent.locationTitle = "SweaterApp Cart"
                                    
       OmniSegment.trackEvent(purchaseEvent)
    }) {
       Text("Purchase")
          .font(.headline)
          .foregroundColor(.white)
          .padding()
          .frame(minWidth: 0, maxWidth: .infinity)
          .background(Color.green)
          .cornerRadius(10)
          .shadow(radius: 5)
     }


```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="897" alt="截圖 2023-12-27 下午7 03 41" src="https://github.com/beBit-tech/app-popup-ios-sdk/assets/32828379/3208cb98-d173-4ed6-a18b-1a0ed7f4883c">

## Refund
### Syntax and Usage

###### Objective-C
```Objective-C
- (void)processRefund {
    NSMutableArray *osgProducts = [NSMutableArray array];
    int totalRevenue = 0;
    
    for (NSDictionary *product in self.cartItems) {
        OSGProduct *osgProduct = [[OSGProduct alloc] initWithId:[NSString stringWithFormat:@"%@", product[@"ID"]] 
                                                          name:product[@"ProductName"]];
        osgProduct.price = [product[@"ProductPrice"] intValue];
        osgProduct.category = product[@"Category"];
        osgProduct.brand = @"chiikawa";
        osgProduct.sku = @"chiikawawa";
        osgProduct.variant = @"{\"color\": \"white\"}";
        [osgProducts addObject:osgProduct];
        
        totalRevenue += [product[@"ProductPrice"] intValue];
    }
    
    NSString *transactionId = [NSString stringWithFormat:@"REFUND%ld", (long)[[NSDate date] timeIntervalSince1970]];
    
    OSGEvent *event = [OSGEvent refundWithTransactionId:transactionId revenue:@(totalRevenue) products:osgProducts];
    event.location = @"app://cart";
    event.locationTitle = @"cart-page";
    event.currencyCode = @"TWD";
    
    [OmniSegment trackEvent:event];
}
```
###### swift
```swift
Button(action: {
       let osgProducts = cartManager.products.map { product in
       let osgProduct = OSGProduct(id: product.id.uuidString, name: product.name)
           osgProduct.price = product.price
           return osgProduct
          }

        let transactionId = UUID().uuidString
        let revenue = cartManager.total

        let refundEvent = OSGEvent.refund(transactionId, revenue: revenue, products: osgProducts)
        refundEvent.location = "CartView"
        refundEvent.locationTitle = "SweaterApp Cart"
                            
        OmniSegment.trackEvent(refundEvent)
       }) {
          Text("Refund")
             .font(.headline)
             .foregroundColor(.white)
             .padding()
             .frame(minWidth: 0, maxWidth: .infinity)
             .background(Color.red)
             .cornerRadius(10)
             .shadow(radius: 5)
          }
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="895" alt="截圖 2024-01-02 下午5 03 30" src="https://github.com/beBit-tech/app-popup-ios-sdk/assets/32828379/fe063126-7266-4067-b63b-3e9926b1e474">

## Submit a search
### Syntax and Usage

###### Objective-C
```Objective-C
- (void)searchBarSearchButtonClicked:(UISearchBar *)searchBar {
    [searchBar resignFirstResponder];
    
    // Create search event
    NSDictionary *searchLabel = @{@"search_string": searchBar.text};
    OSGEvent *event = [OSGEvent searchWithLabel:searchLabel];
    event.location = @"app://sidebar";
    event.locationTitle = @"sidebar";
    [OmniSegment trackEvent:event];

}
```

###### swift
```swift
TextField("Search...", text: $searchQuery, onCommit: {

     let event = OSGEvent.search(label: ["search_string": searchQuery])
     event.location = "ProductListPage"
     event.locationTitle = "SweaterApp Product List"
     OmniSegment.trackEvent(event)
   })
     .padding(8)
     .background(Color.white)
     .cornerRadius(10)
     .overlay(
         RoundedRectangle(cornerRadius: 10)
          .stroke(Color.gray, lineWidth: 1)
      )
       .padding(.horizontal, 10)
```

### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.


<img width="894" alt="截圖 2024-01-02 下午5 13 31" src="https://github.com/beBit-tech/app-popup-ios-sdk/assets/32828379/816dfd40-a69d-41ca-abd1-724199467b99">

## Custom Event

Please ensure the custom event predefined in OmniSegment as per the guidelines on [Custom Event documentation](https://github.com/omnitag/omnitag/wiki/%E8%87%AA%E5%AE%9A%E7%BE%A9%E4%BA%8B%E4%BB%B6-Custom-Event)

### Syntax and Usage
###### Objective-C
```Objective-C
- (void)cartButtonTapped {
    // ISO 8601
    NSDateFormatter *dateFormatter = [[NSDateFormatter alloc] init];
    [dateFormatter setDateFormat:@"yyyy-MM-dd'T'HH:mm:ss.SSSZZZZZ"];
    [dateFormatter setLocale:[NSLocale localeWithLocaleIdentifier:@"en_US_POSIX"]];
    [dateFormatter setTimeZone:[NSTimeZone localTimeZone]];
    NSString *currentDate = [dateFormatter stringFromDate:[NSDate date]];
    
    NSDictionary *eventData = @{
        @"ClickDate": currentDate,
        @"EmailEvent": @"renee.wei@bebit-tech.com",
        @"CampaignName": @"bebit"
    };
    
    NSError *error;
    NSData *jsonData = [NSJSONSerialization dataWithJSONObject:eventData 
                                                      options:0 
                                                        error:&error];
    NSString *jsonString = [[NSString alloc] initWithData:jsonData encoding:NSUTF8StringEncoding];
    
    OSGEvent *event = [OSGEvent customWithAction:@"EmailEvent" value:jsonString];
    event.location = @"app://product-list";
    event.locationTitle = @"product-list-page";
    [OmniSegment trackEvent:event];


}
```
###### swift
```swift
ToolbarItem(placement: .navigationBarTrailing) {
    Button(action: {
                        
      let cutomEvent = OSGEvent.custom(action: "SubscriptionEmail", value: "renee.wei@bebit-tech.com")
      cutomEvent.location = "CartView"
      cutomEvent.locationTitle = "SweaterApp Cart"
                        
      OmniSegment.trackEvent(cutomEvent)
    }) {
       Image(systemName: "bell")
         .imageScale(.large)
     }
   }
```
### Browsing history
- You can find the incoming data in OmniSegment under the customer page, in the corresponding user details, and browsing history.

<img width="892" alt="截圖 2024-01-02 下午5 27 52" src="https://github.com/beBit-tech/app-popup-ios-sdk/assets/32828379/e894c23c-132d-4c3e-8094-3146eb2301e1">
