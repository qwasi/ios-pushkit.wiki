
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