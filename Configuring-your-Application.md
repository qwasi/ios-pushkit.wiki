Configuring your application is simple. This guide assumes you have an application to which you are adding the QWASI iOS SDK. For an example application, see the iOS [AcmePush](portal#doc?ios-acmepush-example) example.

### Requirements

This guide assumes you have knowledge of programming languages, _xCode_ with the _iOS SDK_ and an _Apple Developer Account_ with _iOS developer access_.

* Apple Developer : [https://developer.apple.com/programs/ios/](https://developer.apple.com/programs/ios/)

* The latest Xcode and iOS for development

* An iOS application provisioned for push. See the [iOS Getting Started Guide](getting-started#creating-and-configuring-your-ios-app-id)

* An iOS device connected to your Mac with a USB and configured in your [Provisioning Profile.](getting-started#create-a-provisioning-profile)


###	Step 1 - Add the _PushKit.framework_

1. [Download and Save the SDK](https://github.com/qwasi/ios-pushkit/releases)

2.  Unzip the archive file.

3.  Drag and drop the _PushKit.framework_ folder into _xCode_ as shown in the following screen.
![Step_2](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/examples/simple_ios/Step_2.png)

[](Comment > For Step by Step instructions on creating a new application that receives push notifications from scratch visit the [Simple iOS Push App Tutorial](ios-simple-example).)


###	Step 2 - Add the Dependencies

The *PushKit.framework* requires that you also link your project with *CoreLocation.framework*, *CoreBluetooth.framework*, *SystemConfiguration.framework* and *libz.dylib*.

1.  Add the _CoreLocation.framework_ to your project by pressing the <span class="fa fa-plus"></span> button and selecting _CoreLocation.framework_ from the Frameworks and Libraries dialog.
![Step_2b](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/examples/simple_ios/Step_2b.png)

2.  Add the _SystemConfiguration.framework_ to your project by pressing the <span class="fa fa-plus"></span> button and selecting _SystemConfiguration.framework_ from the Frameworks and Libraries dialog.

3.  Add the _libz.dylib_ library to your project by pressing the <span class="fa fa-plus"></span> button and selecting _libz.dylib_ from the Frameworks and Libraries dialog.

4.  You should now see _PushKit.framework_, _CoreLocation.framework_, _SystemConfiguration.framework_, and the _libz.dylib_ listed in the _Linked Frameworks and Libraries_ section of the _General_ settings.
<!--<br><br>![Step_2c](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/examples/simple_ios/Step_2c.png)-->

### Step 3 - Build Settings

1.  In the Project you must adjust the _Build Settings_ <span class="fa fa-long-arrow-right"></span> _Other Linker flags_ to contain **-ObjC**

2.  This setting can be found by selecting _All_ _Combined_ and typing _other linker_ in the search field
<br><br>![Step_2c](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/examples/simple_ios/Step_3.png)

3.  Set the **Provisioning Profile - Debug** in the _Code Signing_ section.  If you do not see your Provisioning Profile with your _Bundle Identifier_ you will need to update your Apple Developer Account and/or Update the Accounts
<br>![Step_1](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/examples/acmepush_ios/Step_1a.png)


### Step 4 - Import PushKit/PushKit.h

Import `PushKit/PushKit.h` in your project's precompiled header.  Every project has a file such as `ProjectName-Prefix.pch`

```objc
//
//  Prefix header
//
 
#import <Availability.h>

#ifndef __IPHONE_5_0
   #warning "This project uses features only available in iOS SDK 5.0 and later."
#endif

#ifdef __OBJC__
    #import <UIKit/UIKit.h>
    #import <Foundation/Foundation.h>
    #import <PushKit/PushKit.h>
#endif
```

### Step 5 - Configure `AppDelegate.h` and `AppDelegate.m`

The `AppDelegate.h` needs to implement the `NotificationManagerDelegate` prototype.

```objc
#import <UIKit/UIKit.h>
#import <PushKit/PushKit.h> // If you have not added the header to the ProjectName-Prefix.pch

@interface AppDelegate : UIResponder <UIApplicationDelegate, NotificationManagerDelegate>

@property (strong, nonatomic) UIWindow *window;

@end
```

Modify AppDelegate.m to initialize with PushKit. PushKit initialization will happen automatically when the application launches. This happens when the `didFinishLaunchingWithOptions` in `AppDelegate.m` returns. You also should implement the `didRegisterForApplication` and `didReceiveNotification` methods.

```objc
@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    // If we are using Sandbox Mode (for development only)
    #ifdef DEBUG
        [NotificationManager shared].debug = YES;
    #endif

    // Push notifications are enabled by default, but can be disabled
    // This is useful if you want to have another user interface perform an opt-in
    // [NotificationManager shared].pushEnabled = NO;
    [NotificationManager shared].userToken = @"17755551212";

    // Here we are going to allow notifications in the background
    [NotificationManager shared].notificationMode = PKNotificationModeAll;

    // Location tracking is disabled by default and requires manual activation at anytime
    [LocationManager shared].enabled = NO; // YES to activate
    [LocationManager shared].locationMode |= PKLocationModeTrackChangesInUse;

    [[NotificationManager shared] subscribeToChannels: @[ @"foo"]];

    // Event reporting is enabled by default, it can easily be disabled at any time
    // [NotificationManager shared].eventsEnabled = NO;
    [[NotificationManager shared] postEvent: @"Foo" withData: @{@"SomeField" : @"SomeValue"}];

    // To augment any class that you want to use receive PushKit Notifications on add an observer
    //  to PushKit.  This will allow you to receive notifications on another class instead of the AppDelegate didReceiveNotification
    [[NSNotificationCenter defaultCenter] addObserver: self selector: @selector(gotAMessage:) name: @"PushKit.didReceiveNotification" object: nil];

    return YES;
}

- (void)gotAMessage:(NSNotification*)note {
    // note.object is an instance of PKNotification
    NSLog(@"Got a note here %@", note.object);
}

-(void)didInitializeNotificationManager:(NotificationManager *)manager {
    NSLog(@"App has registered for your Push Application: %@", manager.application);
}

-(void)didFailToInitializeNotificationManager:(NotificationManager *)manager withError:(NSError *)err {
    NSLog(@"%@", err);
}

-(void)didReceiveNotification:(PKNotification *)note {
    NSLog(@"Got a notification! %@", note);
}
```

### Step 6 - Configure your Application to communicate with QWASI

For your application to communicate with QWASI it must set the following properties.

1.  The _App Id_ you received from your QWASI Account Manager.

2.  The _API Key_ you received from your QWASI Account Manager.

3.  _Optional_ - if you are using a QWASI API Server other than https://api.qwasi.com/v1 you will also need an _API URL_ as well

You can configure these properties either in code by calling `NotificationManager.configureWithApplication` or by adding a `PushKit.plist` file to your project.

#### 6.1.1 Setting the properties programatically

To set the properties in code you should call `configureWithApplication` in your `AppDelegate.m` as follows

```objc
[[NotificationManager shared] configureWithApplication:(NSString *) withApiKey:(NSString *) withApiUrl:(NSString *)];
```

#### 6.1.2 Configuring a PushKit.plist file

1.  In the _xCode Project Navigator_ drill down into the _Supporting Files_ and create a _New File_ (by right clicking).

2.  Select _Property List_ and press _Next_

3.  Save the file with the name _PushKit.plist_

4.  Create an `app_id` property by clicking on the <span class="fa fa-plus-circle"></span> as shown below.

5.  Set the `app_id` value to the _App Id_ you received from your QWASI Account Manager.

6.  Also create a `api_key` property and set the value to the _API Key_ you received from your QWASI Account Manager.

7.  _Optional_ - if you are using a QWASI API Server other than https://api.qwasi.com/v1 you can add `api_url` as well

<br><br>![Step_1](https://raw.githubusercontent.com/qwasi/ios-pushkit/docs/res/examples/simple_ios/Step_4.png)


### Step 7 - Final steps

#### Register the Device with QWASI

Under most circumstances a user token should be associated with a device.  This is done by setting the `userToken`.  Typically, we suggest using a mobile number, or possibly a member id. This is dependent on your application implementation and integration with QWASI. If using the mobile number (or msisdn), please use the international format of “+(country code) (number)”.  If you choose to not set a userToken, the default `device` identifier will be used.

#### Receiving Push Notifications

When a push notification has been sent to a QWASI push enabled device, the `didReceiveNotification` method is invoked. This method should also be present in the `AppDelegate.m` file. If you want to receive notifications elsewhere in your application, we suggest using the iOS event bus.

```objc
// This method is called every time a new notification is received in the AppDelegate
-(void)didReceiveNotification:(PKNotification *)note {
    NSLog(@"Got a notification! %@", note);
}

// Receiving a PKNotification on a class other than the AppDelegate use the iOS event bus
[[NSNotificationCenter defaultCenter] addObserver: self selector: @selector(gotAMessage:) name: @"PushKit.didReceiveNotification" object: nil];

// Example NSNotification
- (void)gotAMessage:(NSNotification*)note {
  // note.object is an instance of PKNotification
  NSLog(@"Got a note here %@", note.object);
}
```

#### Sending a Push Notification.

The most simple way to test sending a Push Notification to your App is using `curl`.  Notice that the API KEY and APP ID are required.  The "to" parameter can be a user token set in the app OR for tags use `"tags":["baseball"]`.  Your API server may be different in production.

```
curl -X POST -H Content-Type:application/json -H X-QWASI-API-KEY:YOUR_API_KEY -H X-QWASI-APP-ID:YOUR_APP_ID -H Cache-Control:no-cache -H -d '{
        "jsonrpc":"2.0",
        "id":1234,
        "method":"message.send",
        "params": {
           "to": ["552ff2bad51692823f868e4f"],
            "notification": {
               "text": "This is a test"
            },
            "payload": "This is a short message.",
            "options": {
               "encodedPayload": false
            }
        }
    }' https://api.qwasi.com/v1
```
#### Event Notifications

If you would like to send application usage or notifications back to your systems, or to your QWASI AIM Account, we suggest using the built in Event Notification Service. Events can be anything you dream up. The data you send back to QWASI is an `NSDictionary` object, so it can contain anything.

```objc
[[NotificationManager shared] postEvent: @"Foo" withData: @{@"SomeField" : @"SomeValue"}];
```
#### Enabling Location Services

If your QWASI account has Location Services enabled, you can begin tracking your app location usage by adding the following line after the app has successfully registered with QWASI.
<!--For more information on how Locations and Beacons are managed with the QWASI SDK visit the [Location Services Guide](location).-->

```objc
[LocationManager shared].enabled = YES;
```