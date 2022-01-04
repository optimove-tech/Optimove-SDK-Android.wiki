### Basic migration
 - Fully migrated to AndroidX library - No backward compatibility to the support library. 
 - SDK init - your BuildConfig is no longer used to automatically initialize the SDK. Use the manual initialization in your Application extending class: 

```java
Optimove.configure(this, new TenantInfo(BuildConfig.OPTIMOVE_TENANT_TOKEN, BuildConfig.OPTIMOVE_CONFIG_NAME));
```
- Proguard - remove the rules related to Optimove from you Proguard file.
- Optimove is now distributed to the Maven Central, you can remove these lines:

```groovy
maven {
	url  "https://mobiussolutionsltd.bintray.com/optimove-sdk"
}
```
Make sure  that you added mavenCentral:
```groovy
buildscript {
	repositories {
	  mavenCentral()
	  //...
	}
  //...
}
```
- **If you consume SDK version higher or equal to 4.2.0 and your target version is lower than 31** add `tools:remove="android:dataExtractionRules"` to the application tag of your manifest.
### Optipush
- [Setup](https://firebase.google.com/docs/cloud-messaging/) Firebase Messaging Service for your project.
- Optimove Product Integration team will request a key to your service account. This service account should contain a custom role with just one permission - `cloudmessaging.messages.create` (you can read about custom roles [here](https://cloud.google.com/iam/docs/understanding-custom-roles), about this specific permission [here](https://firebase.google.com/docs/projects/iam/permissions#messaging))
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

-  **If you don't have your own** `FirebaseMessagingService`  extending service, register `OptipushMessagingService` inside your `AndroidManifest.xml`:
```xml
<application
  <service  
    android:name="com.optimove.sdk.optimove_sdk.optipush.messaging.OptipushMessagingService"  
    android:exported="false">  
    <intent-filter>             
      <action android:name="com.google.firebase.MESSAGING_EVENT"/>  
    </intent-filter>
  </service>
</application>
```
   if you do have your own `FirebaseMessagingService`  extending service, change 
  
       new OptipushFcmTokenHandler().onTokenRefresh();
   to:

       Optimove.getInstance().fcmTokenRefreshed();

Inside your `onNewToken` method.
