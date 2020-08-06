## Shared Hardware Id


## What is shared hardware id?
From 2.7.0 Emarsys SDK provides a solution to share the hardware identifier between your applications, that has Emarsys SDK integrated.

#### Required steps at integration
For this to work, some additional steps are required.

##### 1. Add Keychain Sharing capability to the desired target in XCode
![Shared Keychain Capability Screenshot](sharedKeychainCapabilityScreenshot.png)

##### 2. Call `setSharedKeychainAccessGroup` on EMSConfig builder at setup
`setSharedKeychainAccessGroup` should be called with the chosen shared keyhchain access group, which was previously set up in XCode, prefixed by your teamId (you can look it up on apple developer site under _Certificates, Identifiers & Profiles -> Identifiers -> App Id prefix_ eg: "XXXXXXXXX.com.emarsys.Shared")


###### Objective-C
```objectivec
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    EMSConfig *config = [EMSConfig makeWithBuilder:^(EMSConfigBuilder *builder) {
        [builder setMobileEngageApplicationCode:<applicationCode: NSString>];
        [builder setContactFieldId:<contactFieldId: NSNumber>];
        [builder setMerchantId:<predictMerchantId: NSString>];
        [builder setSharedKeychainAccessGroup:<sharedKeychainAccessGroup: NSString>];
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
        builder.sharedKeychainAccessGroup(<sharedKeychainAccessGroup: String>)
    }
    Emarsys.setup(with: config)

    return true
}
```