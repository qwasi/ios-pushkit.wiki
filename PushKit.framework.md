The QWASI iOS SDK is a custom framework (PushKit.framework) that provides the interface and resources required to enable QWASI services within an application. The framework includes the libraries and headers necessary to enable Push Notifications, Location Services and Event Registration.

The QWASI iOS SDK contains four main components.

[`@class NotificationManager;`](#notificationmanager)

[`@protocol NotificationManagerDelegate <UIApplicationDelegate>`](#notificationmanagerdelegate)

[`@class PKNotification;`](#pknotification)

[`@class LocationManager;`](#locationmanager)

[`@protocol LocationManagerDelegate <UIApplicationDelegate>`](#locationmanagerdelegate)

[`@class PKLocation`](#pklocation)

### NotificationManager

The NotificationManager object is a singleton (as denoted by the `+(NotificationManager *) shared;`). It contains the userToken, application id and a flag to ENABLE or DISABLE access to QWASI Services. The important fields for this object are set using the `PushKit.plist` file described in Step 4 of the [Config QWASI Guide](configuring-your-application).  If you are not using the `PushKit.plist` file, you can use the `initWithApplication` method.

```objc
@interface NotificationManager : NSObject

@property (nonatomic) id delegate;
@property (nonatomic,readonly) NSString* application;               // The application id
@property (nonatomic,readonly) NSString* apiUrl;                    // URL of api server
@property (nonatomic,readonly) NSString* deviceId;                  // Automatically assigned device id
@property (nonatomic,readwrite) BOOL debug;                         // set the device debug flag
@property (nonatomic) NSString* userToken;                          // The device user token
@property (nonatomic) BOOL enabled;                                 // Enable/Disable the library

@property (nonatomic,readwrite) BOOL pushEnabled;                   // Enable/Disable push notification
@property (nonatomic,readonly) NSString* pushToken;                 // APNS Push Token
@property (nonatomic) PKNotificationMode notificationMode;

@property (nonatomic) DEPRECATED_ATTRIBUTE BOOL locationEnabled;              // Deprecated
@property (nonatomic) DEPRECATED_ATTRIBUTE PKLocationMode locationMode;       // Deprecated
@property (nonatomic, readonly) DEPRECATED_ATTRIBUTE CLLocation* lastLocation;// Deprecated

+(NotificationManager*)shared;                                      // The shared manager instance

-(void)configureWithApplication:(NSString*)appId
                     withApiKey:(NSString*)apiKey
                     withApiUrl:(NSString*)url;

-(void)postEvent:(NSString*)event
        withData:(NSDictionary*)data;

-(void)subscribeToChannels:(NSArray*)channels;
-(void)unsubscribeToChannels:(NSArray*)channels;

-(BOOL)pollForNotifications;                 // Poll for Notifications if push is off or disabled

-(NSString*)versionString;
+(NSString*)versionString;

+(void)setRemoteLoggingEnabled:(BOOL)enabled;
@end
```

The NotificationManager is created automatically by the NotificationManagerDelegate upon initialization of your `AppDelegate`.
The important property of the NotificationManager object is the `userToken`.  The user token allows QWASI to associate your application installation with a user in the QWASI System.  For instance, if you wish to have a login or registration for your application based off the mobile phone number of the user, after they have logged into your app, you would set that value by assigning the userToken a value.  Because it is a singleton you can make these call anywhere in your application.

```objc
[NotificationManager shared].userToken = @"+14085551212";
```

To retrieve notifications that were sent to the devce and either the device had Push Notifications disabled, `pollForNotifications` can be called to retrieve any notifications that may have not been delivered to the device yet. A common place to call this method is in `(void)applicationWillEnterForeground:(UIApplication *)application` of `AppDelegate`.

While you are in development and want to test push while *NOT* connected to your machine via USB, please use the following debug flag.  If you do not use this flag, the API server will attempt to use your production push certificate by default.

```objc
#ifdef DEBUG
    [NotificationManager shared].debug = YES;
#endif
```

### NotificationManagerDelegate

The NotificationManagerDelegate is a [protocol](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/WorkingwithProtocols/WorkingwithProtocols.html) which defines how the QWASI PushKit Framework interacts with your application.  It is the primary place all interactions with the PushKit Framework occur.

```objc
@class NotificationManager, PKNotification, PKLocationSet, PKPosition, PKGeofencePosition, CLRegion;
@protocol NotificationManagerDelegate <UIApplicationDelegate>
@optional
-(void)notificationManager:(NotificationManager*)manager didRegisterDevice:(NSString*)deviceId;
-(void)notificationManager:(NotificationManager *)manager didFailToRegisterDevice:(NSError*)err;

-(void)didRegisterForNotifications:(NotificationManager*)manager;
-(void)didFailToRegisterForNotifications:(NotificationManager*)manager withError:(NSError*)err;

-(void)didUnregisterForNotifications:(NotificationManager*)manager;
-(void)didFailToUnregisterForNotifications:(NotificationManager*)manager withError:(NSError*)err;

-(void)didPostEvent:(NSString*)event withData:(NSDictionary*)data
                    withManager:(NotificationManager*)manager;

-(void)didFailToPostEvent:(NSString*)event withData:(NSDictionary*)data
                    withManager:(NotificationManager*)manager withError:(NSError*)err;

-(void)didReceiveNotification:(PKNotification*)note;
-(void)didFailToReceiveNotification:(PKNotification*)note withError:(NSError*)err;

-(void)didSubscribeToTags:(NSArray*)tags;
-(void)didFailtoSubscribeToTags:(NSArray*)tags withError:(NSError*)err;
-(void)didUnsubscribeToTags:(NSArray*)tags;
-(void)didFailtoUnsubscribeToTags:(NSArray*)tags withError:(NSError*)err;

@optional
-(void)didUpdateLocation:(PKLocationSet*)location
    atPosition:(PKPosition*)position DEPRECATED_ATTRIBUTE;
-(void)didEnterLocation:(PKLocationSet*)location
    atPosition:(PKPosition*)position DEPRECATED_ATTRIBUTE;
-(void)didExitLocation:(PKLocationSet*)location
    atPosition:(PKPosition*)position DEPRECATED_ATTRIBUTE;
-(void)debugGeofenceEnter:(PKGeofencePosition*)geoFence
    withRegion:(CLRegion*)region DEPRECATED_ATTRIBUTE;
-(void)debugGeofenceExit:(PKGeofencePosition*)geoFence
    withRegion:(CLRegion*)region DEPRECATED_ATTRIBUTE;
@end

```

### PKNotification

A PKNotification object is passed to the NotificationManagerDelegate's `-(void)didReceiveNotification:(PKNotification*)note;` method when the application receives a push notification.

```objc
typedef NS_OPTIONS(NSUInteger, PKNotificationMode) {
	PKNotificationModeNone         = 0,
	PKNotificationModeForeground   = 1 << 0,    // Application was active when notification received
	PKNotificationModeInteractive  = 1 << 1,    // User selected the note from Notification Center
	PKNotificationModeBackground   = 1 << 2,    // Notification was delivered in the background
    PKNotificationModeBackgroundFetch = 1 << 3, // Using the background fetch mechanism
    PKNotificationModeDefault      = (PKNotificationModeForeground | PKNotificationModeInteractive
        | PKNotificationModeBackground),
    PKNotificationModeAll          = (PKNotificationModeForeground | PKNotificationModeInteractive
        | PKNotificationModeBackground | PKNotificationModeBackgroundFetch)
} NS_ENUM_AVAILABLE_IOS(3_0);

extern NSString* const kDlrTypeDelivered;
extern NSString* const kDlrTypeOpened;

@interface PKNotification : NSObject
@property (nonatomic,readonly) NSString* id;           // Message ID
@property (nonatomic,readonly) NSString* text;         // Notification Text
@property (nonatomic,readonly) NSString* app;          // App Id
@property (nonatomic,readonly) NSString* channel;      // Channel Push was delivered on
@property (nonatomic,readonly) NSDictionary* aps;      // Original APNS Payload
@property (nonatomic,readonly) id payload;             // Rich Payload
@property (nonatomic,readonly) NSUInteger payloadSize; // Size of the payload
@property (nonatomic,readonly) NSString* payloadType;  // Payload mime-type
@property (nonatomic,readonly) NSDate* timestamp;      // Message timestamp
@property (nonatomic,readonly) NSDate* created;        // Message creation date
@property (nonatomic,readonly) PKNotificationMode mode;// Mode the notification was received on
@property (nonatomic,readonly) BOOL isRaw;             // Notification is raw without a rich payload
@property (nonatomic,readonly) BOOL isPass;            // Notification is a passbook pass (PKPass*)
@property (nonatomic,readonly) NSArray* tags;          // Tags on a notification are metadata
@property (nonatomic,readonly) BOOL fetched            // The notification was previously fetched
@property (nonatomic,readonly) BOOL polled;            // The notification was polled for
@end
```

### LocationManager
Starting in 2.0.3, the locic that manages location has been removed from `NotificationManager` and is now encapsulated in `LocationManager`.  The methods in `NotificationManager` are now deprecated.  The new interface for location is managed through the `Locationmanager`.

```objc
typedef NS_OPTIONS(NSUInteger, PKLocationMode) {
    PKLocationModeNone                  = 0,
    PKLocationModeTrackChangesInUse     = 1 << 0,       // Update location while application is in use
    PKLocationModeTrackChangesAlways    = 1 << 1,       // Update location always, even in background
    PKLocationModeLocateBeacons         = 1 << 2,       // Locate nearby beacons
    PKLocationModeLocateWaypoints       = 1 << 3,       // Report nearby geographic waypoints
    PKLocationModeGeoFence              = PKLocationModeLocateWaypoints,
    PKLocationModeRangeBeacons          = (1 << 4)|PKLocationModeLocateBeacons, // Cont. range beacons
    PKLocationModeNavigation            = 1 << 5,
    PKLocationModeHiResolution          = PKLocationModeNavigation,
    PKLocationModeDefault               = PKLocationModeTrackChangesInUse
} NS_ENUM_AVAILABLE_IOS(3_0);

@interface LocationManager : NSObject<CLLocationManagerDelegate>
@property (nonatomic) id delegate;
@property (nonatomic) BOOL enabled;                             // Enable or disable location manager
@property (nonatomic) PKLocationMode locationMode;              // LocationManager mode
@property (nonatomic, readonly) NSUInteger authorizationStatus;
@property (nonatomic, readonly) CLLocation* lastLocation;       // Last updated location

+(LocationManager*)shared;

- (void)resetLocationData;
@end
```

### LocationManagerDelegate

The `LocationManagerDelegate` contains those methods that should be implemented by the `AppDelegate` to receive local notifications related to location.  They can be grouped into two logical capabilities.
1.  Location Monitoring - when you want your application to receive location events when location has changed.  Tracking essentially means that Location Services are ENABLED or DISABLED.
2.  Geofence and Beacon Monitoring - when you want notifications around 2d spatial geofences or iBeacon.

```objc
@protocol LocationManagerDelegate <UIApplicationDelegate>
@optional
#pragma mark -
#pragma mark Location Monitoring
- (void)locationManager:(LocationManager*)manager didEnableTracking:(PKLocationMode)mode;
- (void)locationManager:(LocationManager*)manager failedToEnableTracking:(NSError*)err;
- (void)locationManager:(LocationManager*)manager didUpdateLocation:(CLLocation*)location;

#pragma mark -
#pragma mark Geofence and Beacon Monitoring
- (void)locationManager:(LocationManager *)manager didEnterPosition:(PKPosition*)pos;
- (void)locationManager:(LocationManager *)manager didExitPosition:(PKPosition*)pos;
- (void)locationManager:(LocationManager *)manager didLocateBeacon:(PKBeaconPosition*)beacon;

```

### PKLocation

The `PushKit.framework` encapsulates all the logic required to both report on iBeacon and Locations of Interest (Geo-Fences). Client side programming to manage locations is not necessary in most cases. Management of these locations are typically performed with the Agile Interaction Management (AIM) UI or directly with the PushKit API. Please contact your account representative if you wish to make the most of the PushKit Location services.

The `PKPosition` and its associated child classes.

```objc

@interface PKPosition : NSObject
@property (nonatomic, readonly) PKLocation* location;
@property (nonatomic, readonly) CLRegion* region;
@property (nonatomic, readonly) NSString* identifier;
@property (nonatomic, readonly) NSString* name;
@property (nonatomic, readonly) NSNumber* latitude;
@property (nonatomic, readonly) NSNumber* longitude;
@property (nonatomic, readonly) NSNumber* radius;
@property (nonatomic, readonly) NSTimeInterval exitInterval;
@property (nonatomic, readonly) NSTimeInterval enterInterval;
@property (nonatomic, readonly) PKLocationState locationState;
@end

@interface PK2DPointPosition : PKPosition
@property (nonatomic, readonly) CLCircularRegion* region;
@end

@interface PKBeaconPosition: PKPosition
@property (nonatomic, readonly) NSUUID* uuid;
@property (nonatomic, readonly) CLBeaconRegion* region;
@property (nonatomic, readonly) NSNumber* majorVersion;
@property (nonatomic, readonly) NSNumber* minorVersion;
@property (nonatomic, readonly) CLProximity proximity;
@property (nonatomic, readonly) CLBeacon* lastBeacon;
@end
```
