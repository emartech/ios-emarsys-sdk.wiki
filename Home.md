#### Contents
- [Integrate with EMSAppDelegate](#integrate-with-emsappdelegate)
- [1. First steps](#1-first-steps)
    - [1.1 Initialization](#11-initialization)
    - [1.2 setContact](#12-setcontact)
    - [1.3 clearContact](#13-clearcontact)
    - [1.4 trackCustomEvent](#14-trackcustomevent)
- [2. Push](#2-push)
    - [2.1 setPushToken](#21-setpushtoken)
    - [2.2 clearPushToken](#22-clearpushtoken)
    - [2.3 trackMessageOpen](#23-trackmessageopen)
    - [2.4 setSilentMessageEventHandler](#25-setsilentmessageeventhandler)
- [3. Inbox](#3-inbox)
    - [3.1 fetchNotifications](#31-fetchnotifications)
    - [3.2 resetBadgeCount](#32-resetbadgecount)
    - [3.3 trackNotificationOpen](#33-tracknotificationopen)
- [4. InApp](#4-inapp)
    - [4.1 pause](#41-pause)
    - [4.2 resume](#42-resume)
    - [4.3 setEventHandler](#43-seteventhandler)
- [5. Predict](#5-predict)
    - [5.1 Initialization](#51-initialization)
    - [5.2 trackCart](#52-trackcart)
    - [5.3 trackPurchase](#53-trackpurchase)
    - [5.4 trackItemView](#54-trackitemview)
    - [5.5 trackCategoryView](#55-trackcategoryview)
    - [5.6 trackSearchTerm](#56-tracksearchterm)
    - [5.7 trackTag](#57-tracktag)
    - [5.8 recommendProducts](#58-recommendproducts)
        - [5.8.1 recommendationLogic](#581-recommendationlogic)
        - [5.8.2 recommendationFilters](#582-recommendationfilters)
        - [5.8.3 limit](#583-limit)
        - [5.8.4 productsBlock](#584-productsblock)
    - [5.9 trackRecommendationClick](#59-trackrecommendationclick)
    - [5.10 variants](#510-variants)
- [6. DeepLink](#6-deeplink)
- [7. ApplicationCode and merchantId change](#7-ApplicationCode-and-merchantId-change)

### Integrate with EMSAppDelegate

> `Note`
>
> The use of this approach is optional, you can follow the steps below to integrate the SDK.
>
We created an easier solution to integrate Emarsys SDK by inheriting from our EMSAppDelegate. Find our instructions [here](https://github.com/emartech/ios-emarsys-sdk/wiki/Integrate-the-SDK-with-EMSAppDelegate "EMSAppDelegate guide")

### 1. First steps
> `Note`
>
> Please complete the [required steps](https://github.com/emartech/ios-emarsys-sdk/blob/master/README.md "Readme") before proceeding
>

A Sample Application using the Emarsys SDK is available [here](https://github.com/emartech/ios-emarsys-sdk/tree/master/Emarsys%20Sample). The Sample Application provides examples of how you can use the various features of the Emarsys SDK in a real application and what steps are needed e.g. to be able to receive push messages.

#### 1.1 Initialization
To configure the SDK, the following has to be done in the `AppDelegate` of the application:
> __`Note`__
>
> mobileEngageApplicationCode: is needed if you want to use Mobile Engage features
>
> predictMerchantId: is needed if you want to use Predict features
###### Objective-C
```objectivec
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    EMSConfig *config = [EMSConfig makeWithBuilder:^(EMSConfigBuilder *builder) {
        [builder setMobileEngageApplicationCode:<applicationCode: NSString>];
        [builder setContactFieldId:<contactFieldId: NSNumber>];
        [builder setMerchantId:<predictMerchantId: NSString>];
    }];
    [Emarsys setupWithConfig:config];

    return YES;
}
```
###### Swift
```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    let config = EMSConfig.make { builder in
        builder.setMobileEngageApplicationCode(<applicationCode: String>)
        builder.setContactFieldId(<contactFieldId: Number>)
        builder.setMerchantId(<predictMerchantId: String>)
    }
    Emarsys.setup(with: config)

    return true
}
```
#### 1.2 setContact
After application setup is finished, you can use `setContact` method to identify the user with `contactFieldValue`.
###### Objective-C
```objectivec
[Emarsys setContactWithContactFieldValue:<contactFieldValue: NSString>
                         completionBlock:^(NSError *error) {
                         }];
```
###### Swift
```swift
Emarsys.setContactWithContactFieldValue(<contactFieldValue: String>) { error in
}
```
#### 1.3 clearContact
When the user signs out, the `clearContact` method should be used:
> __`Note`__
>
> No need to call `clearContact` every time, even if the user isn't logged in. Just make sure it is called when the user logs out of the application.
###### Objective-C
```objectivec
[Emarsys clearContactWithCompletionBlock:^(NSError *error) {
}];
```
###### Swift
```swift
Emarsys.clearContact { error in
}
```
#### 1.4 trackCustomEvent
If you want to track custom events, the `trackCustomEvent` method should be used, where the `eventName` parameter is required, but the other attributes are optional.
###### Objective-C
```objectivec
[Emarsys trackCustomEventWithName:<eventName: String>
                  eventAttributes:<eventAttributes: NSDictionary<String, String>
                  completionBlock:^(NSError *error) {
                  }];
```
###### Swift
```swift
Emarsys.trackCustomEvent(withName: <eventName: String>, eventAttributes: <eventAttributes: NSDictionary<String, String>) { error in
}
```
### 2. Push
#### 2.1 setPushToken
The `pushToken` has to be set when it arrives:
###### Objective-C
```objectivec
- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {
    [Emarsys.push setPushToken:deviceToken
               completionBlock:^(NSError *error) {
               }];
}
```
###### Swift
```swift
func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
    Emarsys.push.setPushToken(deviceToken) { error in
    }
}
```
#### 2.2 clearPushToken
If you want to remove `pushToken` for the Contact, you can use `clearPushToken`.
###### Objective-C
```objectivec
[Emarsys.push clearPushTokenWithCompletionBlock:^(NSError *error) {
}];
```
###### Swift
```swift
Emarsys.push.clearPushToken { error in
}
```
#### 2.3 trackMessageOpen
If you want to track whether the push messages have been opened, the `trackMessageOpen` method should be used.
In the simplest case this call will be in the AppDelegate's `didReceiveRemoteNotification:fetchCompletionHandler:` method:
###### Objective-C
```objectivec
-(void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {
    [Emarsys.push trackMessageOpenWithUserInfo:userInfo
                               completionBlock:^(NSError *error) {
                               }];
}
```
###### Swift
```swift
func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable: Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
    Emarsys.push.trackMessageOpen(userInfo: userInfo) { error in
    }
}
```

#### 2.4 setSilentMessageEventHandler
In order to react to an event triggered from the silent message, you can register for it using the `setSilentMessageEventHandler` method.
The eventHandler is a callback for silent message event.
###### Objective-C
```objectivec
[Emarsys.push setSilentMessageEventHandler:<silentMessageEventHandler: id<EMSEventHandler>>];
```
###### Swift
```swift
Emarsys.push.silentMessageEventHandler = <silentMessageEventHandler: EMSEventHandler>
```

#### 2.5 handleMessageWithUserInfo
Silent messages arrives in `application:didReceivedRemoteNotification:fetchCompletionHandler:`, so in order to be able to handle them, call `handleMessageWithUserInfo:` method there, or inherit your appDelegate from our [EMSAppdelegate](https://github.com/emartech/ios-emarsys-sdk/wiki/Integrate-the-SDK-with-EMSAppDelegate "EMSAppDelegate") so we handle it for you.

```objectivec
- (void)         application:(UIApplication *)application
didReceiveRemoteNotification:(NSDictionary *)userInfo
      fetchCompletionHandler:(void (^)(UIBackgroundFetchResult result))completionHandler {
    [Emarsys.push handleMessageWithUserInfo:userInfo];
    completionHandler(UIBackgroundFetchResultNewData);
}
```

```swift
override func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any], fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
        Emarsys.push.handleMessage(userInfo: userInfo)
        completionHandler(.newData)
    }
```

### 3. Inbox
> __`Under Development`__
> Please be aware that the Inbox feature is under development and therefore should not be included in any SDK integration at present. If you are interested in using this feature, please contact István Szabó, PM of SDK @ Emarsys.

#### 3.1 fetchNotifications
In order to receive the inbox content, you can use the `fetchNotifications` method.
###### Objective-C
```objectivec
[Emarsys.inbox fetchNotificationsWithResultBlock:^(EMSNotificationInboxStatus *inboxStatus, NSError *error) {
    if (error) {
        NSLog(error);
    } else {
        NSLog(inboxStatus.notifications);
        NSLog(inboxStatus.badgeCount);
    }
}];
```
###### Swift
```swift
Emarsys.inbox.fetchNotifications { status, error in
    if let error = error {
        print(error as Any)
    } else if let status = status {
        print("Notifications: \(status.notifications) badgeCount: \(status.badgeCount)")
    }
}
```
#### 3.2 resetBadgeCount
When your user opened the application inbox, you might want to reset the unread count (badge). To do so, you can use the `resetBadgeCount` method.
###### Objective-C
```objectivec
[Emarsys.inbox resetBadgeCountWithCompletionBlock:^(NSError *error) {
}];
```
###### Swift
```swift
Emarsys.inbox.resetBadgeCount { error in
}
```
#### 3.3 trackNotificationOpen
To track the notification opens in inbox, use the following `trackNotificationOpen` method.
###### Objective-C
```objectivec
[Emarsys.inbox trackNotificationOpenWithNotification:<notification: EMSNotification>
                                     completionBlock:^(NSError *error) {
}];
```
###### Swift
```swift
Emarsys.inbox.trackNotificationOpen(with: <notification: EMSNotification>) { error in
}
```
### 4. InApp
#### 4.1 pause
When a critical activity starts and should not be interrupted by InApp, `pause` InApp messages.
###### Objective-C
```objectivec
[Emarsys.inApp pause];
```
###### Swift
```swift
Emarsys.inApp.pause()
```
#### 4.2 resume
In order to show inApp messages after being paused, use the `resume` method.
###### Objective-C
```objectivec
[Emarsys.inApp resume];
```
###### Swift
```swift
Emarsys.inApp.resume()
```
#### 4.3 setEventHandler
In order to react to an event triggered from the InApp message, you can register for it using the `setEventHandler` method.
The eventHandler is a callback for an InApp message event.
###### Objective-C
```objectivec
[Emarsys.inApp setEventHandler:<eventHandler: id<EMSEventHandler>>];
```
###### Swift
```swift
Emarsys.inApp.eventHandler = <eventHandler: EMSEventHandler>
```

### 5. Predict

### PILOT VERSION

This Predict feature is still in pilot phase, please only use if you have a pilot agreement contract in place! If you need help with piloting, please contact István Szabó, PM of SDK @ Emarsys.

We won't go into the details to introduce how Predict works, and what its capabilities are, but here we aim to explain the mapping between the Predict commands and our interface.
Please visit Predict's [documentation](https://dev.emarsys.com/v2/web-extend-command-reference "Predict documentation") for more details.
#### 5.1 Initialization
To use the Predict functionality, you have to setup your `merchantId` during the initialization of the SDK.
In order to track Predict events, you can use the methods available on our Predict interface.
#### 5.2 trackCart
When you want to track the cart items in the basket you can call the `trackCart` method with a list of CartItems. `CartItem` is an interface
that can be used in your application for your own CartItems and then simply use the same items with the SDK.
###### Objective-C
```objectivec
[Emarsys.predict trackCartWithCartItems:<cartItems: NSArray<EMSCartItem *> *>];
```
###### Swift
```swift
Emarsys.predict.trackCart(withCartItems: <cartItems: Array<EMSCartItem>>)
```
#### 5.3 trackPurchase
To report a purchase event you should call `trackPurchase` with the items purchased and with an `orderId`.
###### Objective-C
```objectivec
[Emarsys.predict trackPurchaseWithOrderId:<orderId: NSString>
                                    items:<cartItems: NSArray<EMSCartItem *> *>];
```
###### Swift
```swift
Emarsys.predict.trackPurchase(withOrderId: <orderId: String>, items: <cartItems: Array<EMSCartItem>>)
```
#### 5.4 trackItemView
If an item was viewed use the `trackItemView` method with an `itemId`.
###### Objective-C
```objectivec
[Emarsys.predict trackItemViewWithItemId:<itemId: NSString>];
```
###### Swift
```swift
Emarsys.predict.trackItemView(withItemId: <itemId: String>)
```
#### 5.5 trackCategoryView
When the user navigates between the categories you should call `trackCategoryView` in every navigation. Be aware to send `categoryPath`
in the required format. Please visit [Predict's documentation](https://dev.emarsys.com/v2/web-extend-command-reference "Predict documentation") for more information.
###### Objective-C
```objectivec
[Emarsys.predict trackCategoryViewWithCategoryPath:<categoryPath: NSString>];
```
###### Swift
```swift
Emarsys.predict.trackCategoryView(withCategoryPath:<categoryPath: String>)
```
#### 5.6 trackSearchTerm
To report search terms entered by the contact use `trackSearchTerm` method.
###### Objective-C
```objectivec
[Emarsys.predict trackSearchWithSearchTerm:<searchTerm: NSString>];
```
###### Swift
```swift
Emarsys.predict.trackSearch(withSearchTerm: <searchTerm: String>)
```
#### 5.7 trackTag
To track custom tags, use the `trackTag` method, where the `eventName` parameter is required, but the `attributes` is optional.
###### Objective-C
```objectivec
[Emarsys.predict trackTag:<tag: NSString>
           withAttributes:<attributes: NSDictionary<NSString, NSString>];
```
###### Swift
```swift
Emarsys.predict.trackTag(<tag: String>, withAttributes: <attributes: [String: String]?>)
```
#### 5.8 recommendProducts
With the Emarsys SDK you can ask for `product recommendations` based on different recommendation `logics`.
> __`Note`__
>
> `recommendProducts` __is also going to track__ the `value` attached to the `logic` on the backend, so no additional tracking needed when using recommendations!
##### 5.8.1 recommendationLogic
This is a required parameter of the `recommendProducts` method.
 The currently supported logics are:
* `SEARCH` - based on `searchTerm`
* `CART` - based on `cartItems`
* `RELATED` - based on `itemViewId`
* `CATEGORY` - based on `categoryPath`
* `ALSO_BOUGHT` - based on `itemViewId`
* `POPULAR` - based on `categoryPath`
* `PERSONAL` - based on current browsing and activity
* `HOME` - based on most recent browsing behaviour

> __`Note`__
>
> For more information of the recommender logics, please visit [the official documentation].(https://help.emarsys.com/hc/en-us/articles/115004662189-Web-Recommender-logics "The Official Documentation")

You can pass the values to the chosen recommendation logic, but if you leave it empty, the SDK handles it and uses the last tracked values.
##### 5.8.2 recommendationFilters
This is an optional parameter of the `recommendProducts` method.
You can filter `product recommendations` with the SDK by building `RecommendationFilters`.
There are two types of filters: `Exclude` or `Include`.
In every case there are four types of comparators you can use to compare your chosen field to expectationValue:
* `isValue` - checking if the `field` is matching the `value`
* `inValues` - any of the `values` has a match with the `field`
* `hasValue` - One of the `field` values is equal to `expectation value` (applicable only to [fields containing multiple values](https://help.emarsys.com/hc/en-us/articles/360010573974-csv-guidelines#field-with-multiple-values))
* `overlapsValues` - One or more of the `field` values are found in `expectation values` (applicable only to [fields containing multiple values](https://help.emarsys.com/hc/en-us/articles/360010573974-csv-guidelines#field-with-multiple-values))

For further information please check the [Predict documentation](https://dev.emarsys.com/v2/web-extend-command-reference/web-extend-exclude "Documentation of Exclude feature")
##### 5.8.3 limit
This is an optional parameter of the `recommendProducts` method.

You can limit the number of recommended `products` received by defining a limit.
This is an optional parameter, by default it's value is `5`.

##### 5.8.4 productsBlock
This is a required parameter of the `recommendProducts` method.

The SDK is going to retrieve recommended `products` via it's `productsBlock`
###### Objective-C
```objectivec
[Emarsys.predict recommendProductsWithLogic:[EMSLogic searchWithSearchTerm:@"shirt"]
                                                            filters:@[[EMSRecommendationFilter excludeFilterWithField:@"category"
                                                                                                              isValue:@"women"]]
                                                              limit:@10
                                                      productsBlock:^(NSArray<EMSProduct *> *products, NSError *error) {
                                                          if (products) {
                                                              for (EMSProduct *product in products) {
                                                                  NSLog([product description]);
                                                              }
                                                          } else {
                                                              NSLog(error.localizedDescription);
                                                          }
                                                      }];
```
###### Swift
```swift
Emarsys.predict.recommendProducts(with: EMSLogic.search(withSearchTerm: "shirt"), filters: [EMSRecommendationFilter.excludeFilter(withField: "category", isValue: "women")], limit: 10) { products, error in
            if let products = products {
                for product in products {
                    print("\(product)")
                }
            } else if let error = error {
                print("\(error.localizedDescription)")
            }
        }
```
#### 5.9 trackRecommendationClick
The Emarsys SDK doesn't track automatically __recommendationClicks__, so you have to call __manually__ `trackRecommendationClick` when an interaction happens with any of the recommended `products`.
###### Objective-C
```objectivec
[Emarsys.predict trackRecommendationClick:<product: EMSProduct>];
```
###### Swift
```swift
Emarsys.predict.trackRecommendationClick(<product: EMSProduct>)
```
#### 5.10 variants
Variants are used by the `HOME` and `PERSONAL` logic types. By adding a list of Strings used as suffixes to logic names, recommendations are grouped by the variants provided.
### 6. DeepLink
> `Note`
>
> Please check our DeepLink [page](https://github.com/emartech/ios-emarsys-sdk/wiki/DeepLink "DeepLink") for more information.

In order to track email link clicks that open the application directly with the Emarsys SDK, you need to call `trackDeepLink` in your AppDelegate's `application:continueUserActivity:restorationHandler:` method.
###### Objective-C
```objectivec
-  (BOOL)application:(UIApplication *)application
continueUserActivity:(NSUserActivity *)userActivity
  restorationHandler:(void (^)(NSArray *__nullable restorableObjects))restorationHandler {
    return [Emarsys trackDeepLinkWith:userActivity sourceHandler:^(NSString *source) {
        NSLog([NSString stringWithFormat:@"Source url: %@", source]);
    }];
}
```
###### Swift
```swift
func application(_ application: UIApplication, continue userActivity: NSUserActivity, restorationHandler: @escaping ([Any]?) -> Void) -> Bool {
    return Emarsys.trackDeepLink(with: userActivity, sourceHandler: { url in
        if let source = url {
            print(source)
        }
    })
}
```
The (BOOL) return value of Emarsys.trackDeepLink indicates whether the UserActivity contained a Mobile Engage email deep link and whether it was handled by the SDK.

The first parameter is the UserActivity that comes from the AppDelegate’s `application:continueUserActivity:restorationHandler:` method.

The second parameter is optional, it is a closure/block that provides the source Url that was extracted from the UserActivity.

For more information, read the [relevant iOS documentation.](https://developer.apple.com/library/archive/documentation/General/Conceptual/AppSearch/UniversalLinks.html#//apple_ref/doc/uid/TP40016308-CH12-SW1 "Support Universal Links")

### 7. ApplicationCode and merchantId change
Emarsys SDK provides a solution for applicationCode and merchantId change in a convenient way without restarting the SDK. Please check our Config [page](https://github.com/emartech/ios-emarsys-sdk/wiki/Config "Config") for more information.