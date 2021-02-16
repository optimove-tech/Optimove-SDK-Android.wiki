## 3.0.0 -> 4.0.0 
### Basic migration
 - Fully migrated to AndroidX library - No backward compatibility to the support library. 
 - SDK init - your BuildConfig is no longer used to automatically initialize the SDK. Use the manual initialization in your Application extending class: 

       Optimove.configure(this, new TenantInfo(BuildConfig.OPTIMOVE_TENANT_TOKEN, BuildConfig.OPTIMOVE_CONFIG_NAME));
- Proguard - remove the rules related to Optimove from you Proguard file.
- Optimove is now distributed to the jcenter, you can remove these lines:

		maven {
		  url  "https://mobiussolutionsltd.bintray.com/optimove-sdk"
		}
	Make sure  that you have jcenter:
	
        buildscript {
	        repositories {
	            jcenter()
	            .
	        }
	        .
	    }
### Optipush
- [Setup](https://firebase.google.com/docs/cloud-messaging/) Firebase Messaging Service for your project.
- Optimove Project Integration team will request a service account file from you. This service account file should be connected to your FCM project and must include **a single IAM custom permission** - `cloudmessaging.messages.create` (you can read about custom roles [here](https://cloud.google.com/iam/docs/understanding-custom-roles), about this specific permission [here](https://firebase.google.com/docs/projects/iam/permissions#messaging)). Optimove will use this service account to execute campaigns.
If you have multiple Firebase projects (for example, one Firebase project for production and one for staging), please provide for every project:
	1. A service account
	2. List of app namespaces 
-  **If you don't have your own** `FirebaseMessagingService`  extending service, register `OptipushMessagingService` inside your `AndroidManifest.xml`:

       <service  
         android:name="com.optimove.sdk.optimove_sdk.optipush.messaging.OptipushMessagingService"  
         android:exported="false">  
          <intent-filter>             
              <action android:name="com.google.firebase.MESSAGING_EVENT"/>  
         </intent-filter>
       </service>
       
   if you do have your own `FirebaseMessagingService`  extending service, change 
  
       new OptipushFcmTokenHandler().onTokenRefresh();
   to:

       Optimove.getInstance().fcmTokenRefreshed();

    Inside your `onNewToken` method.