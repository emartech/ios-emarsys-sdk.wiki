#### Contents
- [Why Emarsys SDK over Mobile Engage SDK?](#why-emarsys-sdk-over-mobile-engage-sdk "Why use EmarsysSDK")
    - [The workflow for linking/unlinking a contact to a device was too complex](#the-workflow-for-linkingunlinking-a-contact-to-a-device-was-too-complex "Contact workflow")
    - [The API was stateful and limited our scalability](#the-api-was-stateful-and-limited-our-scalability "Scalability")
    - [Swift first approach](#swift-first-approach "Swift first")
    - [Repetition of arguments](#repetition-of-arguments "Repetition of arguments")
    - [Unification of github projects](#unification-of-github-projects "Unification")
- [Migrate from Mobile Engage SDK](#migrate-from-mobile-engage-sdk)
- [Project Configuration](#project-configuration)
- [Classes](#classes)
    - [Protocol renamed](#protocol-renamed)
    - [AppDelegate window property](#appdelegate-window-property)
- [Methods](#methods)
    - [appLogin()](#applogin)
    - [appLogin(contactFieldId, contactFieldvalue)](#applogincontactfieldid-contactfieldvalue)
    - [appLogout](#applogout)
    - [setPushToken](#setpushtoken)
    - [setPushToken(null)](#setpushtokennull)
    - [trackMessageOpen(info)](#trackmessageopeninfo)
    - [statusDelegate](#statusdelegate)
    
### Why Emarsys SDK over Mobile Engage SDK?

We learned a lot from running Mobile Engage SDK in the past 2 years and managed to apply these learnings and feedbacks in our new SDK. 
We would like to make sure we understand end-to-end the experience of your app users and give you some insights through the data platform.

##### The workflow for linking/unlinking a contact to a device was too complex
* We removed anonymous contacts from our API. This way you can always send behaviour events, opens without having the complexity to login first with an identified contact or use hard-to-understand anonymous contact concept

##### The API is stateless
* We can scale with our new stateless APIs in the backend. We now include anonymous in-app metrics support

##### Swift first approach
* We have improved the interoperability of our SDK with Swift. Using our SDK from Swift is now more convenient.
#####  Repetition of arguments
* We have improved the implementation workflow, so the energy is spent during the initial integration but not repeated during the life time of the app
#####  Unification of github projects
* The Predict SDK, The Emarsys core SDK, the Mobile Engage SDK and the corresponding sample app are all now in a single repository. You can now find up to date and tested usage examples easily.

####Migrate from Mobile Engage SDK
This is a guide on how to move from the Mobile Engage SDK to the new Emarsys SDK. This guide only covers the actual migration from the Mobile Engage SDK to the Emarsys SDK, please look at the [README](README.md) for more general details on how to get started with the Emarsys SDK.

## Project Configuration

In the Podfile configuration you need to remove the dependency to MobileEngage and the CoreSDK and add the new EmarsysSDK.

```
pod 'MobileEngageSDK'
pod 'CoreSDK'
```
↓
```
pod 'EmarsysSDK'
```

## Classes

### Protocol renamed

The `MEEventHandler` interface was renamed to `EMSEventHandler`.

```swift
class AppDelegate: UIResponder, UIApplicationDelegate, MEEventHandler {
  ...
}
```
↓
```
class AppDelegate: UIResponder, UIApplicationDelegate, EMSEventHandler {
  ...
}
```

### AppDelegate window property

> `Note`
>
> `window` property must exists in `AppDelegate`!

For the `window` property please check the official Apple documentation as linked below:

See this [link](https://developer.apple.com/documentation/uikit/uiapplicationdelegate/1623056-window?language=objc "Window") for more information.

## Methods

### setExperimentalFeatures

The Emarsys SDK integrates Inapp, there is no need for any additional setting.

### setCredentialsWithApplicationCode

```swift
let config = EMSConfig.make { builder in
  ...
  builder.setCredentialsWithApplicationCode(configuration.applicationCode, configuration.applicationPassword)
  ...
}
```
↓
```swift
let config = EMSConfig.make { builder in
  ...
  builder.mobileEngageApplicationCode(configuration.applicationCode)
  ...
}
```

### appLogin()

A call of `MobileEngage.appLogin` without parameters is no longer necessary. You no longer login anonymously, instead upon registering your device, we will automatically create an anonymous contact if we never saw this device.

### appLogin(contactFieldId, contactFieldvalue)

The workflow for linking a device to a contact was changed slightly. Instead of passing both the *contactFieldId* and the *contactFieldValue* when the user logs in, you now only need to send the *contactFieldValue*. The *contactFieldId* is set once during the configuration of the Emarsys SDK. The *contactFieldId* is the Field ID in the Emarsys contact database of the field created for identifying mobile users. Check out [this guideline](https://help.emarsys.com/hc/en-us/articles/360004418234-Advanced-topics-Contact-authentication-from-mobile-devices) for more details.

```swift
MobileEngage.appLogin(contactFieldId, contactFieldvalue)
```
↓
```swift
let config = EMSConfig.make { builder in
  ...
  builder.setContactFieldId(contactFieldId)
  ...
}

Emarsys.setContactWithContactFieldValue(contactFieldValue)
```

### appLogout

```swift
MobileEngage.appLogout()
```
↓
```swift
Emarsys.clearContact()
```

### setPushToken

```swift
MobileEngage.setPushToken(deviceToken)
```
↓
```swift
Emarsys.push.setPushToken(deviceToken)
```

### setPushToken(null)

If you were calling the `setPushToken` method with `null` in order to remove the token, you need to change those calls to use the dedicated method `removePushToken` instead.

```swift
MobileEngage.setPushToken(null)
```
↓
```swift
Emarsys.push.removePushToken()
```

### trackMessageOpen(info)

```swift
MobileEngage.trackMessageOpen(userInfo)
```
↓
```swift
Emarsys.push.trackMessageOpen(userInfo)
```

### statusDelegate

The `MobileEngage.statusDelegate` property was removed, you can now specify a completion block for each method instead.

```swift
MobileEngage.statusDelegate = self
```
↓
```swift
Emarsys.push.setPushToken(token) { (err) in
  ...
}
```
