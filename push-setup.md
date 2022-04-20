# Configuration & Setup (FCM)

To integrate into your Android project, you have to complete the following steps:

## Set up a Firebase Project & enable FCM

In order to enable push notifications for Android with Kumulos, you'll need to set up an [FCM project](https://firebase.google.com/docs/cloud-messaging/) and configure push for your app. These steps are shown in the following video guide.

> Please note it is the Google Service Account private key JSON file that needs to be uploaded to your mobile UI, not the Google Services JSON file you include in your app project.

## Configure Push in your mobile UI

Access your mobile UI and select your app, then select Messaging, Configuration.

On the "Mobile Push" tab, click the cog icon in the row for Android and in the popup when prompted enter the credentials for FCM.

## Integrate SDK components with your Android project

After configuring Kumulos & FCM, simply follow the SDK integration steps below.

To begin, ensure you have [added the Firebase components](https://firebase.google.com/docs/android/setup) to your app as shown below.

In the **root** `build.gradle`, ensure the Google repository is enabled and the google-services plugin is on the classpath:

```groovy
buildscript {
    // ...
    dependencies {
        // ...
        classpath 'com.google.gms:google-services:4.3.10' // google-services plugin
    }
}

allprojects {
    // ...
    repositories {
        google() // Google's Maven repository
        // ...
    }
}
```

Next, in your **app** module's `build.gradle` add FCM dependency and apply the google-services plugin. Kumulos supports [19.0.0, 22.99.99] Firebase Messaging version range, which corresponds to [20.0.0, 28.99.99] Bill of Materials version range.

```groovy
apply plugin: 'com.android.application'

dependencies {
    ...
    // Kumulos debug & release libraries
    debugImplementation 'com.kumulos.android:kumulos-android-debug:14.0.2'
    releaseImplementation 'com.kumulos.android:kumulos-android-release:14.0.2'
    // Add library dependency for Kumulos to retrieve FCM push tokens
    implementation platform('com.google.firebase:firebase-bom:28.2.0')
    implementation 'com.google.firebase:firebase-messaging'
}

// ADD THIS AT THE BOTTOM
apply plugin: 'com.google.gms.google-services'
```

Download the `google-services.json` file from your Firebase app 'General' settings, and add it to your `app/` folder.

Now you can add the Kumulos `FirebaseMessagingService` and `PushBroadcastReceiver` to your `AndroidManifest.xml`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example">

    <!-- Optionally add the wake lock permission to stop the CPU from sleeping when a message is received -->
    <!-- <uses-permission android:name="android.permission.WAKE_LOCK" /> -->
    <!-- Optionally add the boot completed permission to allow periodic tasks to persist across phone reboots -->
    <!-- <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" /> -->

    <application
        android:name=".ExampleApp"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">

        ...

        <!-- Kumulos FCM handler -->
        <service android:name="com.kumulos.android.FirebaseMessagingService" android:exported="false">
            <intent-filter>
                <action android:name="com.google.firebase.MESSAGING_EVENT" />
            </intent-filter>
        </service>

        <!-- Kumulos Push receiver -->
        <receiver android:name="com.kumulos.android.PushBroadcastReceiver" android:exported="false">
            <intent-filter>
                <action android:name="com.kumulos.push.RECEIVED" />
                <action android:name="com.kumulos.push.OPENED" />
                <action android:name="com.kumulos.push.DISMISSED" />
                <action android:name="com.kumulos.push.BUTTON_CLICKED" />
            </intent-filter>
        </receiver>
    </application>

</manifest>
```

Finally configure your SDK for In-App and opt-in the device for Push notifications:

```java
KumulosConfig config = new KumulosConfig.Builder("YOUR_API_KEY", "YOUR_SECRET_KEY")
    .enableInAppMessaging(KumulosConfig.InAppConsentStrategy.AUTO_ENROLL)
    .build();

Kumulos.initialize(this, config);

Kumulos.pushRegister(context);
```

> N.B. make sure to call after the SDK has been initialized

If you want to unregister the installation, you can use `Kumulos.pushUnregister(context)`.

## Register to receive push and in-app messages from your app


