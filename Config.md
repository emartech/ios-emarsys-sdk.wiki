## What is Config?
Emarsys SDK now provides a solution for `applicationCode` and `merchantId` change in a convenient way, without restarting the SDK.

#### Use cases of `applicationCode` change

> `Note`
>
> When `changeApplicationCode` has been called, the SDK will log out the user and a `setContactWithContactFieldValue` must be called again with the correct `contactFieldValue`.

1. Turn on __Mobile Engage__ feature

   There was no `applicationCode` set in the SDK before and with `Config` it can be set from nil to a valid code.

> __`Note`__
>
> In that case when the SDK was setup with nil `applicationCode`, the developer is responsible to call `setPushToken:` with the valid deviceToken if it was received during when the SDK was in inactive state

2. Turn off __Mobile Engage__ feature

   Erase a previously set `applicationCode` and disable the feature by setting it to nil.

3. Use a different `applicationCode`

   Change a previously set `applicationCode` to a new one. If there was a pushToken set, the SDK saves it, calls `clearPushToken` before executing the `applicationCode` change and restores the original pushToken for the new `applicationCode`.
   
4. Use a different `contactFieldId`

   Change a previously set `contactFieldId`, to use a different contactField for authentication.
#### Use cases of `merchantId` change
1. Turn on __Predict__ feature

   There was no `merchantId` set in the SDK before and with `Config` it can be set from nil to a valid `merchantId`.

2. Turn off __Predict__ feature

   Erase a previously set `merchantId` and disable the feature by setting it to nil.

3. Use a different `merchantId`

   Change a previously set `merchantId` to a new one.


#### changeApplicationCode

#### 1.1 changeApplicationCode
> `Note`
>
> If any error occurs during the change process, the completionBlock will be called with an error and the __Mobile Engage__ feature will be turned off.
###### Objective-C
```objectivec
[Emarsys.config changeApplicationCode:<applicationCode: NSString>
                          completionBlock:^(NSError *error) {
                                if(error){
                                    NSLog(error);
                                }
                            }];
```
###### Swift
```swift
Emarsys.config.changeApplicationCode(applicationCode: applicationCodeValue.text) { error in
            if error != nil {
                print("\(error)")
            }
        }
```
Errors can be handled in the completionBlock.

#### 1.2 changeApplicationCode and contactFieldId
EmarsysSDK provides a way to change the `contactField` with the `applicationCode` as well.

> `Note`
>
> If any error occurs during the change process, the completionBlock will be called with an error and the __Mobile Engage__ feature will be turned off, and the contactFieldId will be restored to the previously set one

###### Objective-C
```objectivec
[Emarsys.config changeApplicationCode:<applicationCode: NSString>
        contactFieldId:<contactFieldId: NSNumber>
                          completionBlock:^(NSError *error) {
                                if(error){
                                    NSLog(error);
                                }
                            }];
```
###### Swift
```swift
Emarsys.config.changeApplicationCode(<applicationCode: String>, <contactFieldId: NSNumber>)  { error in
        if error != nil {
            print("\(error)")
        }
    }
```
#### changeMerchantId

###### Objective-C
```objectivec
[Emarsys.config changeMerchantId:<merchantId: NSString>];
```
###### Swift
```swift
Emarsys.config.changeMerchantId(<merchantId: String>)
```

#### applicationCode

Provides what is the actual `applicationCode` set in the SDK.
###### Objective-C
```objectivec
[Emarsys.config applicationCode];
```
###### Swift
```swift
Emarsys.config.applicationCode()
```
#### merchantId

Provides what is the actual `merchantId` set in the SDK.
###### Objective-C
```objectivec
[Emarsys.config merchantId];
```
###### Swift
```swift
Emarsys.config.merchantId()
```
#### contactFieldId
Provides what is the actual `contactFieldId` set in the SDK.
###### Objective-C
```objectivec
[Emarsys.config contactFieldId];
```
###### Swift
```swift
Emarsys.config.contactFieldId()
```
#### hardwareId
Provides what is the actual `hardwareId` used by the SDK.
###### Objective-C
```objectivec
[Emarsys.config hardwareId];
```
###### Swift
```swift
Emarsys.config.hardwareId()
```
#### languageCode
Provides what is the actual `language` of the application.
###### Objective-C
```objectivec
[Emarsys.config languageCode];
```
###### Swift
```swift
Emarsys.config.languageCode()
```
#### pushSettings
Provides what is the actual `notificationSettings` set for the application.
###### Objective-C
```objectivec
[Emarsys.config pushSettings];
```
###### Swift
```swift
Emarsys.config.pushSettings()
```
#### sdkVersion
Provides the actual `sdkVersion`
###### Objective-C
```objectivec
[Emarsys.config sdkVersion];
```
###### Swift
```swift
Emarsys.config.sdkVersion()
```