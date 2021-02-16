## 1. Add Firebase

[Setup](https://firebase.google.com/docs/cloud-messaging/) Firebase Messaging Service for your project.

## 2. SDK setup
If you implemented your own FirebaseMessagingService, consider this code:

```java
public class MyMessagingService extends FirebaseMessagingService {

    @Override
    public void onMessageReceived(RemoteMessage remoteMessage) {
      super.onMessageReceived(remoteMessage);
      boolean wasOptipushMessage = new OptipushMessagingHandler(this).onMessageReceived(remoteMessage);
      if (wasOptipushMessage) {
        // You should not attempt to present a notification at this point.
        return;
      }
      // The notification was meant for the App, perform your push logic/forward the remote message to other SDKs here
    }
    
    @Override
    public void onNewToken(String token) {
      super.onNewToken(token);
      // Forward the call to the Optimove SDK
        Optimove.getInstance().fcmTokenRefreshed();
      // Continue with the application logic/forward the token to other SDKs
    }
}
```

If you didnt implement your own FirebaseMessagingService, add our service to your `AndroidManifest.xml` service:

```xml
<application
  ...
  <service
    android:name="com.optimove.sdk.optimove_sdk.optipush.messaging.OptipushMessagingService"
    android:exported="false">
    <intent-filter>
      <action android:name="com.google.firebase.MESSAGING_EVENT"/>
    </intent-filter>
  </service>
  ...
</application>
```

## 3. Send us your Firebase custom Service Account

Optimove Product Integration team will request a service account file from you. This service account file should be connected to your FCM project and must include **a single IAM custom permission** - `cloudmessaging.messages.create` (you can read about custom roles [here](https://cloud.google.com/iam/docs/understanding-custom-roles), about this specific permission [here](https://firebase.google.com/docs/projects/iam/permissions#messaging)). Optimove will use this service account to execute campaigns.
If you have multiple Firebase projects (for example, one Firebase project for production and one for staging), please provide for every project:
- A service account
- List of app namespaces 