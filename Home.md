#### Contents
- [Integrate with EMSAppDelegate](#integrate-with-emsappdelegate)
- [Integrate without EMSAppDelegate](#integrate-without-emsappdelegate)
- [1. First steps](#1-first-steps)
    - [1.1 Initialization](#11-initialization)
    - [1.2 setContact](#12-setcontact)
    - [1.3 setAuthenticatedContact](#13-setauthenticatedcontact)
    - [1.4 clearContact](#14-clearcontact)
    - [1.5 trackCustomEvent](#14-trackcustomevent)
- [2. Push](#2-push)
    - [2.1 setPushToken](#21-setpushtoken)
    - [2.2 pushToken](#22-pushtoken)
    - [2.3 clearPushToken](#23-clearpushtoken)
    - [2.4 trackMessageOpen](#24-trackmessageopen)
    - [2.5 setSilentMessageEventHandler](#25-setsilentmessageeventhandler)
    - [2.6 handleMessageWithUserInfo](#26-handlemessagewithuserinfo)
    - [2.7 notificationInformationDelegate](#27-use-emsnotificationinformationdelegate)
- [3. InApp](#3-in-app)
    - [3.1 Overlay In-App](#31-overlay-inapp)
        - [3.1.1 pause](#311-pause)
        - [3.1.2 resume](#312-resume)
        - [3.1.3 setEventHandler](#313-seteventhandler)
    - [3.2 Inline In-App](#32-inline-in-app)
        - [3.2.1 Implementation](#321-implementation)
        - [3.2.2 loadInAppWithViewId](#322-loadInAppWithViewId)
        - [3.2.3 eventHandler](#323-eventHandler)
        - [3.2.4 completionBlock](#324-completionBlock)
        - [3.2.5 closeBlock](#325-closeBlock)
- [4. Predict](#4-predict)
    - [4.1 Initialization](#41-initialization)
    - [4.2 trackCart](#42-trackcart)
    - [4.3 trackPurchase](#43-trackpurchase)
    - [4.4 trackItemView](#44-trackitemview)
    - [4.5 trackCategoryView](#45-trackcategoryview)
    - [4.6 trackSearchTerm](#46-tracksearchterm)
    - [4.7 trackTag](#47-tracktag)
    - [4.8 recommendProducts](#48-recommendproducts)
        - [4.8.1 recommendationLogic](#481-recommendationlogic)
        - [4.8.2 recommendationFilters](#482-recommendationfilters)
        - [4.8.3 limit](#483-limit)
        - [4.8.4 productsBlock](#484-productsblock)
        - [4.8.5 availabilityZones](#485-availabilityZones)
    - [4.9 trackRecommendationClick](#49-trackrecommendationclick)
    - [4.10 variants](#410-variants)
- [5. DeepLink](#5-deeplink)
- [6. ApplicationCode and merchantId change](#6-ApplicationCode-and-merchantId-change)
- [7. Inbox](#7-inbox)
    - [7.1 Device Centric Inbox](#71-device-centric-inbox)
        - [7.1.1 fetchNotifications](#711-fetchnotifications)
        - [7.1.2 resetBadgeCount](#712-resetbadgecount)
        - [7.1.3 trackNotificationOpen](#713-tracknotificationopen)
    - [7.2 MessageInbox](#72-messageinbox)
        - [7.2.1 fetchMessages](#721-fetchmessages)
        - [7.2.2 addTag](#722-addtag)
        - [7.2.3 removeTag](#723-removeTag)
- [8. Geofence](#8-geofence)
    - [8.1 enable](#81-enable)
    - [8.2 disable](#82-disable)
    - [8.3 isEnabled](#83-isenabled)
    - [8.4 setEventHandler](#84-seteventhandler)
    - [8.5 requestAlwaysAuthorization](#85-requestalwaysauthorization)
    - [8.6 initialEnterTriggerEnabled](#86-initialentertriggerenabled)
- [9. On Event Action](#9-on-event-action)
    - [9.1 setEventHandler](#91-seteventhandler)



### Integrate with EMSAppDelegate

> `Note`
>
> The use of this approach is optional, you can follow the steps below to integrate the SDK.
>
We created an easier solution to integrate Emarsys SDK by inheriting from our EMSAppDelegate. Find our instructions [here](https://github.com/emartech/ios-emarsys-sdk/wiki/Integrate-the-SDK-with-EMSAppDelegate "EMSAppDelegate guide")

### Integrate without EMSAppDelegate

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
>
> If you want to share hardware id between applications you use Emarsys SDK in, further steps are requiered. This feature is only available from 2.7.0. For more information please read [here](https://github.com/emartech/ios-emarsys-sdk/wiki/Shared-Hardware-Id "Shared Hardware Id")
>
> The console logging is only working on DEBUG mode

Our default console logging is only showing logs when you call an unallowed method. You are able to modify the allowed loglevels for console logging, by setting it during the setup.

###### Objective-C
```objectivec
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    EMSConfig *config = [EMSConfig makeWithBuilder:^(EMSConfigBuilder *builder) {
        [builder setMobileEngageApplicationCode:<applicationCode: NSString>];
        [builder setContactFieldId:<contactFieldId: NSNumber>];
        [builder setMerchantId:<predictMerchantId: NSString>];
        [builder enableConsoleLogLevels:@[<EMSLogLevel.trace, EMSLogLevel.debug, EMSLogLevel.info, EMSLogLevel.warn, EMSLogLevel.error, EMSLogLevel.basic>]];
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
        builder.enableConsoleLogLevels([<EMSLogLevel.trace, EMSLogLevel.debug, EMSLogLevel.info, EMSLogLevel.warn, EMSLogLevel.error, EMSLogLevel.basic>])
    }
    Emarsys.setup(with: config)

    return true
}
```
#### 1.2 setContact
After application setup is finished, you can use `setContact` method to identify the user with `contactFieldValue`.

Without contact identification all tracked events will be linked to an anonymous contact in Mobile Engage and will rely on visitor cookies in case of Predict.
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

#### 1.3 setAuthenticatedContact

> __`Note`__
>  
> At the current time Predict does not support authenticating users with Open ID Connect, identifying a contact with `setAuthenticatedContact` will disable the usage of Predict features!

After the application setup is finished, you can use `setAuthenticatedContact` method to identify the user with an `openIdToken`. 

More information about Open ID Connect can be found [here](https://github.com/emartech/android-emarsys-sdk/wiki/Open-Id-Authentication).

Without contact identification all tracked events will be linked to an anonymous contact in Mobile Engage and will rely on visitor cookies in case of Predict. Please note that `openIdToken` parameter is required, but the [CompletionListener](#32-completionlistener) is optional.

###### Objective-C
```objectivec
[Emarsys setAuthenticatedContactWithIdToken:<idToken: NSString>
                         completionBlock:^(NSError *error) {
                         }];
```
###### Swift
```swift
Emarsys.setAuthenticatedContactWithIdToken(<idToken: String>) { error in
}
```
#### 1.4 clearContact
When the user signs out, the `clearContact` method should be used:
> __`Note`__
>
> You only need to call clearContact when you explicitly want to sign out the contact from Emarsys even if the user isn’t logged in into your application.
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
#### 1.5 trackCustomEvent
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
#### 2.2 pushToken
The `pushToken` value can be retreived by this method
###### Objective-C
```objectivec
[Emarsys.push pushToken];
```
###### Swift
```swift
Emarsys.push.pushToken
```
#### 2.3 clearPushToken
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
#### 2.4 trackMessageOpen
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

#### 2.5 setSilentMessageEventHandler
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

#### 2.6 handleMessageWithUserInfo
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

#### 2.7. Use `EMSNotificationInformationDelegate`
In case you need information about the received message, you can set your `EMSNotificationInformationDelegate` implementation as a delegate to our `Emarsys.push` and we will call the method of the delegate with a `NotificationInformation` object.

###### Objective-C
```objectivec
Emarsys.push.silentNotificationInformationDelegate = <Your EMSNotificationInformationDelegate implementation>;
```
###### Swift
```swift
Emarsys.push.silentNotificationInformationDelegate = <Your EMSNotificationInformationDelegate implementation>
```

### 3. In-App
#### 3.1 Overlay In-App
A full screen In-App dialog, that hovers in front of the application. Only one can be displayed at a time.
##### 3.1.1 pause
When a critical activity starts and should not be interrupted by In-App, `pause` In-App messages.
###### Objective-C
```objectivec
[Emarsys.inApp pause];
```
###### Swift
```swift
Emarsys.inApp.pause()
```
##### 3.1.2 resume
In order to show In-App messages after being paused, use the `resume` method.
###### Objective-C
```objectivec
[Emarsys.inApp resume];
```
###### Swift
```swift
Emarsys.inApp.resume()
```
##### 3.1.3 setEventHandler
In order to react to an event triggered from the In-App message, you can register for it using the `setEventHandler` method.
The eventHandler is a callback for an In-App message event.
###### Objective-C
```objectivec
[Emarsys.inApp setEventHandler:<eventHandler: id<EMSEventHandler>>];
```
###### Swift
```swift
Emarsys.inApp.eventHandler = <eventHandler: EMSEventHandler>
```
#### 3.2 Inline In-App
In-App message, that takes place in the application's view hierarchy. Multiple inline In-App components are allowed in one screen.
 
> `Note` The Inline In-App feature is still in pilot phase, please only use it if you have a pilot service order in place! If you need help with piloting, please contact your Client Success Manager @ Emarsys.

##### 3.2.1 Implementation
There are three ways to implement the inline In-App. 
  - First way is the Interface Builder, this way eventHandler, completionBlock and closeBlock cannot be set.
  - Secondly is fully from code, this way it must be set up with it's init method.
  - The last one is the mixed setup, for this the view must be created through interface builder, then the blocks must be set through code. 
##### 3.2.1 loadInAppWithViewId
In order to load the inline In-App, the `loadInAppWithViewId` must be called with the corresponding viewId. When the view is created from the UI builder and this value has been set, this call is unnecessary.
###### Objective-C
```objectivec
EMSInlineInAppView *inappView = [[EMSInlineInAppView alloc] initWithFrame:<frame: CGRect>];
[self.inappView loadInAppWithViewId:@"view-id"];
```
###### Swift
```swift
let inlineInApp = EMSInlineInAppView(<frame: CGRect>)
inlineInApp.loadInApp(withViewId: "view-id")        
```
##### 3.2.2 eventHandler
In order to react to an event triggered from the In-App message, you can register for it using the `setEventHandler` method.
The eventHandler is a callback for an In-App message event.

###### Objective-C
```objectivec
inlineInApp.eventHandler = ^(NSString *eventName, NSDictionary<NSString *, NSObject *> *payload) {
    ...
};
```
###### Swift
```swift
inlineInApp.eventHandler = { name, payload in
    ...
}   
```
##### 3.2.3 completionBlock
The completionBlock is triggered when the inline In-App message is loaded.

###### Objective-C
```objectivec
inlineInApp.completionBlock = ^(NSError *error) {
    ...
};
```
###### Swift
```swift
inlineInApp.completionBlock = { error in
    ...
}   
```
##### 3.2.4 closeBlock
The closeBlock is triggered when the close button has been clicked in the inline In-App message.

###### Objective-C
```objectivec
inlineInApp.closeBlock = ^{
    ...
};
```
###### Swift
```swift
inlineInApp.closeBlock = {
    ...
}   
```
### 4. Predict

We won't go into the details to introduce how Predict works, and what its capabilities are, but here we aim to explain the mapping between the Predict commands and our interface.
Please visit Predict's [documentation](https://dev.emarsys.com/v2/web-extend-command-reference "Predict documentation") for more details.
#### 4.1 Initialization
To use the Predict functionality, you have to setup your `merchantId` during the initialization of the SDK.
In order to track Predict events, you can use the methods available on our Predict interface.
#### 4.2 trackCart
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
#### 4.3 trackPurchase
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
#### 4.4 trackItemView
If an item was viewed use the `trackItemView` method with an `itemId`.
###### Objective-C
```objectivec
[Emarsys.predict trackItemViewWithItemId:<itemId: NSString>];
```
###### Swift
```swift
Emarsys.predict.trackItemView(withItemId: <itemId: String>)
```
#### 4.5 trackCategoryView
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
#### 4.6 trackSearchTerm
To report search terms entered by the contact use `trackSearchTerm` method.
###### Objective-C
```objectivec
[Emarsys.predict trackSearchWithSearchTerm:<searchTerm: NSString>];
```
###### Swift
```swift
Emarsys.predict.trackSearch(withSearchTerm: <searchTerm: String>)
```
#### 4.7 trackTag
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
#### 4.8 recommendProducts
With the Emarsys SDK you can ask for `product recommendations` based on different recommendation `logics`.
> __`Note`__
>
> `recommendProducts` __is also going to track__ the `value` attached to the `logic` on the backend, so no additional tracking needed when using recommendations!
##### 4.8.1 recommendationLogic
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
##### 4.8.2 recommendationFilters
This is an optional parameter of the `recommendProducts` method.
You can filter `product recommendations` with the SDK by building `RecommendationFilters`.
There are two types of filters: `Exclude` or `Include`.
In every case there are four types of comparators you can use to compare your chosen field to expectationValue:
* `isValue` - checking if the `field` is matching the `value`
* `inValues` - any of the `values` has a match with the `field`
* `hasValue` - One of the `field` values is equal to `expectation value` (applicable only to [fields containing multiple values](https://help.emarsys.com/hc/en-us/articles/360010573974-csv-guidelines#field-with-multiple-values))
* `overlapsValues` - One or more of the `field` values are found in `expectation values` (applicable only to [fields containing multiple values](https://help.emarsys.com/hc/en-us/articles/360010573974-csv-guidelines#field-with-multiple-values))

For further information please check the [Predict documentation](https://dev.emarsys.com/v2/web-extend-command-reference/web-extend-exclude "Documentation of Exclude feature")
##### 4.8.3 limit
This is an optional parameter of the `recommendProducts` method.

You can limit the number of recommended `products` received by defining a limit.
This is an optional parameter, by default it's value is `5`.

##### 4.8.4 productsBlock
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

##### 4.8.5 availabilityZones

This is an optional parameter of the `recommendProducts` method.

You can presonalize the recommendation further by setting the `availabilityZones` parameter of the recommendation, to only recommend the locally available products.

For more information please check the [Emarsys Predict documentation](https://help.emarsys.com/hc/en-us/articles/115004667229-End-user-guides-Web-Recommender-for-localized-websites#using-availability-zones "Emarsys Predict documentation")

#### 4.9 trackRecommendationClick
The Emarsys SDK doesn't track automatically __recommendationClicks__, so you have to call __manually__ `trackRecommendationClick` when an interaction happens with any of the recommended `products`.
###### Objective-C
```objectivec
[Emarsys.predict trackRecommendationClick:<product: EMSProduct>];
```
###### Swift
```swift
Emarsys.predict.trackRecommendationClick(<product: EMSProduct>)
```
#### 4.10 variants
Variants are used by the `HOME` and `PERSONAL` logic types. By adding a list of Strings used as suffixes to logic names, recommendations are grouped by the variants provided.
### 5. DeepLink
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

### 6. ApplicationCode and merchantId change
Emarsys SDK provides a solution for applicationCode and merchantId change in a convenient way without restarting the SDK. Please check our Config [page](https://github.com/emartech/ios-emarsys-sdk/wiki/Config "Config") for more information.

### 7. Inbox

### 7.1 Device Centric Inbox
> __`To Be Deprecated`__
> Please be aware that the Device Centric Inbox feature is planned to be deprecated soon therefore it should not be included in any SDK integration.

#### 7.1.1 fetchNotifications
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
#### 7.1.2 resetBadgeCount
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
#### 7.1.3 trackNotificationOpen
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

### 7.2. MessageInbox

User centric inbox solution. Emarsys SDK provides a `Message` named model class to make `MessageInbox` information easily accessable.

```objectivec
@property(nonatomic, strong) NSString *id;
@property(nonatomic, strong) NSString *campaignId;
@property(nonatomic, strong, nullable) NSString *collapseId;
@property(nonatomic, strong) NSString *title;
@property(nonatomic, strong) NSString *body;
@property(nonatomic, strong, nullable) NSString *imageUrl;
@property(nonatomic, strong) NSNumber *receivedAt;
@property(nonatomic, strong, nullable) NSNumber *updatedAt;
@property(nonatomic, strong, nullable) NSNumber *expiresAt;
@property(nonatomic, strong, nullable) NSArray<NSString *> *tags;
@property(nonatomic, strong, nullable) NSDictionary<NSString *, NSString *> *properties;
@property(nonatomic, strong, nullable) NSArray<id<EMSActionModelProtocol>> *actions;
```

The following action types are supported:

* App event action
```objectivec
@interface EMSAppEventActionModel : NSObject <EMSActionModelProtocol>

@property(nonatomic, readonly) NSString *id;
@property(nonatomic, readonly) NSString *title;
@property(nonatomic, readonly) NSString *type;
@property(nonatomic, readonly) NSString *name;
@property(nonatomic, readonly, nullable) NSDictionary<NSString *, id> *payload;

@end
```

* Custom event action
```objectivec
@interface EMSCustomEventActionModel : NSObject <EMSActionModelProtocol>

@property(nonatomic, readonly) NSString *id;
@property(nonatomic, readonly) NSString *title;
@property(nonatomic, readonly) NSString *type;
@property(nonatomic, readonly) NSString *name;
@property(nonatomic, readonly, nullable) NSDictionary<NSString *, id> *payload;

@end
```
* Open External URL action

```objectivec
@interface EMSOpenExternalUrlActionModel : NSObject <EMSActionModelProtocol>

@property(nonatomic, readonly) NSString *id;
@property(nonatomic, readonly) NSString *title;
@property(nonatomic, readonly) NSString *type;
@property(nonatomic, readonly) NSURL *url;

@end
```

The description of the supported actions are available [here](https://github.com/emartech/ios-emarsys-sdk/wiki/Actions "Actions guide").

#### 7.2.1 fetchMessages
In order to receive the messageInbox content, you can use the `fetchMessages` method.
###### Objective-C
```objectivec
[Emarsys.messageInbox fetchMessagesWithResultBlock:^(EMSInboxResult *inboxResult, NSError *error) {
    if (error) {
        NSLog(error);
    } else {
        NSLog(inboxResult.messages);
    }
}];
```
###### Swift
```swift
Emarsys.messageInbox.fetchMessages { inboxResult, error in
    if let error = error {
        print(error as Any)
    } else if let inboxResult = inboxResult {
        print("Messages: \(inboxResult.messages)")
    }
}
```

#### 7.2.2 addTag
To label a message with a tag, you can use `addTag` method. (for example: "READ", "SEEN" etc)
###### Objective-C
```objectivec
[Emarsys.messageInbox addTag:<tag: String>
                      forMessage:<messageId: String>
                 completionBlock:^(NSError *error) {
                        if (error) {
                            NSLog(error);
                        }
                 }];
```
###### Swift
```swift
Emarsys.messageInbox.addTag(<tag: String>, forMessage:<messageId: String>) { error in
    if let error = error {
        print("Error: \(error.localizedDescription)")
    }
}
```

#### 7.2.3 removeTag
To remove a label from a message, you can use `removeTag` method.
###### Objective-C
```objectivec
[Emarsys.messageInbox removeTag:<tag: String>
                      fromMessage:<messageId: String>
                 completionBlock:^(NSError *error) {
                        if (error) {
                            NSLog(error);
                        }
                 }];
```
###### Swift
```swift
Emarsys.messageInbox.remove(<tag: String>, fromMessage: <messageId: String>) { error in
    if let error = error {
        print("Error: \(error.localizedDescription)")
    }
}
```
### 8. Geofence

### PILOT VERSION
 
> `Note` The Geofence feature is still in pilot phase, please only use it if you have a pilot service order in place! If you need help with piloting, please contact István Szabó, PM of SDK @ Emarsys.

Geofence makes it available to trigger certain actions based on the users location. When the user enters a predefined region 
(represented by latitude, longitude and radius) EmarsysSDK fires a customEvent which can trigger an action for example a push notification. 
This requires permission for background locations from the user.

> `Note`
>
> Based on our experiences so far, the accuracy of geofencing is inconsistent and can be different based on device types and the environment of usage.
> We recommend to use at least 50m of radius, to ensure that the triggers happen.
> Based on the Apple documentation only 20 geofences/app can be used, so please be aware that our current geofencing solution is only works well when there is no other geofencing solution used in the application.


### Requirements
For the location permissions the applications Info.plist must be extended with the following keys:
```xml
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>AlwaysUsage is a must have for region monitoring (or some description of your choice)</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>AlwaysUsage is a must have for region monitoring (or some description of your choice)</string>
```
Make sure that your app is requesting the required permissions from the user. To make it easier, you can call our `requestAlwaysAuthorization` method.

#### 8.1 enable
The `enable` method is responsible for the activation of this feature

###### Objective-C
```objectivec
[Emarsys.geofence enableWithcompletionBlock:^(NSError *error) {
                        if (error) {
                            NSLog(error);
                        }
                 }];
```
###### Swift
```swift
Emarsys.geofence.enable { error in
    if let error = error {
        print("Error: \(error.localizedDescription)")
    }
}
```

#### 8.2 disable
The `disable` method is responsible for disabling this feature

###### Objective-C
```objectivec
[Emarsys.geofence disable];
```
###### Swift
```swift
Emarsys.geofence.disable()
```

#### 8.3 isEnabled
The `isEnabled` method returns if the geofencing is currently enabled or not

###### Objective-C
```objectivec
[Emarsys.geofence isEnabled];
```
###### Swift
```swift
Emarsys.geofence.isEnabled()
```

#### 8.4 setEventHandler
In order to react to an event triggered by a geofence, you can register for it using the `setEventHandler` method.
The eventHandler is a callback for a Geofence event.
###### Objective-C
```objectivec
[Emarsys.geofence setEventHandler:<eventHandler: id<EMSEventHandler>>];
```
###### Swift
```swift
Emarsys.geofence.eventHandler = <eventHandler: EMSEventHandler>
```


#### 8.5 requestAlwaysAuthorization
The `requestAlwaysAuthorization` method is responsible for asking the required permissions from the user.
Calling this method is not necessary, if your app already asked the user for the permissions.

###### Objective-C
```objectivec
[Emarsys.geofence requestAlwaysAuthorization];
```
###### Swift
```swift
Emarsys.geofence.requestAlwaysAuthorization()
```

#### 8.6 initialEnterTriggerEnabled
When `initialEnterTriggerEnabled` is `true`, Emarsys SDK will trigger all the affected geofences with `Enter` type triggers at the moment when the geofence is enabled and if the device is already inside that geofence

###### Objective-C
```objectivec
Emarsys.geofence.initialEnterTriggerEnabled = YES;
```
###### Swift
```swift
Emarsys.geofence.initialEnterTriggerEnabled = true
```

### 9. On Event Action

Emarsys SDK supports a new way of creating actions in the applications by [tracking a customEvent](https://github.com/emartech/ios-emarsys-sdk/wiki#14-trackcustomevent "Track custom event"), this trigger happens in a `silent way`, no in-app or push is needed. All of the action types known from rich push messages are supported.

For this to work an eventHandler should be set up in the SDK.

#### 9.1 setEventHandler

###### Objective-C
```objectivec
[Emarsys.onEventAction setEventHandler:id<EMSEventHandler>];
```
###### Swift
```swift
Emarsys.onEventAction.eventHandler = <eventHandler: EMSEventHandler>
```

