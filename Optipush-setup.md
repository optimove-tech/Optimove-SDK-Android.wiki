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

Optimove Product Integration team will request a key to your service account. This service account should contain a custom role with just one permission - `cloudmessaging.messages.create` (you can read about custom roles [here](https://cloud.google.com/iam/docs/understanding-custom-roles), about this specific permission [here](https://firebase.google.com/docs/projects/iam/permissions#messaging))
Optimove will use this service account to execute campaigns using your FCM.
Follow these steps to generate this key:

1. Go to your Google Cloud Platform console
2. Navigate to IAM  & Admin
3. Navigate to Roles
4. Click on "Create Role" at the top
5. Fill the fields (As a name you can choose something like 'Optimove FCM')
6. Click on "Add Permissions"
7. Search for `cloudmessaging.messages.create` and choose it
8. Click create
9. Navigate to Service Accounts
10. Click on "Create Service Account" at the top
11. Select the custom role you created in 8
12. Click done
13. Click on the service account you generated
14. Generate a key to this service account

If you have multiple Firebase projects (for example, one Firebase project for production and one for staging), please provide for every project:
- A key to a service account
- List of app namespaces 