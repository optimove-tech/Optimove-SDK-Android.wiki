## 1. Add Java 8
Add the following to the app module's `build.gradle` file, under the `android` object.

```groovy
compileOptions {
    sourceCompatibility JavaVersion.VERSION_1_8
    targetCompatibility JavaVersion.VERSION_1_8
}
```

## 2. For Kotlin support only
Kotlin is completely interoperable with Java Apps that are written in Kotlin can use the SDK. However, these apps should add the formentioned `compileOptions` in app module's `build.gradle` file and also the following object below:

```groovy
compileOptions {
    sourceCompatibility JavaVersion.VERSION_1_8
    targetCompatibility JavaVersion.VERSION_1_8
}
kotlinOptions {
    jvmTarget = '1.8'
}
```

If you get an error like `:app:transformClassesWithDesugarForDebug`, you may have to enable desugaring in your `gradle.properties` file:
```groovy
android.enableD8.desugaring = true
```

## 3. Add Optimove Repository to Your Project
1. Make sure that you have the mavenCentral() repository in your project level `build.gradle` file
    ```groovy
    buildscript {
        repositories {
            mavenCentral()
            //...
        }
        //...
    }
    ```

2. In your app module's `build.gradle` file, update your dependency statement (under `dependencies` object) to:
    ```groovy
    implementation 'com.optimove.sdk:optimove-sdk:4.+'
    ```

>**Important Note**: 
>Optimove uses [semantic versioning](https://semver.org/), which means that each time you `Sync Now` your `build.gradle`, Optimove SDK will automatically get updated with any minor features, improvements and hotfixes.


## 4. Init Optimove in you Application extending class

You will receive from Optimove Product Integration team the following details to add to your SDK initialization:

- **YOUR_OPTIMOVE_TENANT_TOKEN** – Your unique SDK token in order to identify you from other SDKs
- **YOUR_OPTIMOVE_CONFIG_NAME** – The mobile config used to store your app events

```java
public class YourApplication extends Application {

  @Override
  public void onCreate() {
    super.onCreate();
    Optimove.configure(this, new TenantInfo("<YOUR_OPTIMOVE_TENANT_TOKEN>", "<YOUR_OPTIMOVE_CONFIG_NAME>"));
  }
}
```
If you are using staging and prod environments, you will receive 2 different config names. Consider using your BuildConfig file to declare them:

```groovy
buildTypes {
        release {
            ...
	        buildConfigField "String", "OPTIMOVE_TENANT_TOKEN", '"<YOUR_OPTIMOVE_TENANT_TOKEN>"'
	        buildConfigField "String", "OPTIMOVE_CONFIG_NAME", '"<YOUR_OPTIMOVE_CONFIG_NAME>"'
        }
        stg {
            ...
	        buildConfigField "String", "OPTIMOVE_TENANT_TOKEN", '"<YOUR_OPTIMOVE_TENANT_TOKEN>"'
	        buildConfigField "String", "OPTIMOVE_CONFIG_NAME", '"<YOUR_OPTIMOVE_CONFIG_NAME>-stg"'
        }
    }
```

Then initialize Optimove using:

```java
Optimove.configure(this, new TenantInfo(BuildConfig.OPTIMOVE_TENANT_TOKEN, BuildConfig.OPTIMOVE_CONFIG_NAME));
```

## 5. Automatic Backup
Starting from Android SDK version `23`, Android offers the Auto Backup for Apps feature as a way to back up and restore the user's data in the app.

The Optimove SDK depends on various local files being deleted once the app is uninstalled.
For that reason if the hosting app also defines `android:fullBackupContent="@xml/app_backup_rules"` in the manifest.xml file, Android will raise a merge conflict.

Follow these steps to resolve the conflict and maintain the data integrity of the Optimove SDK:

- Add `tools:replace="android:fullBackupContent">` to the application tag.
- Copy the content of the `optimove_backup_rules.xml` to your full-backup-content xml.

If your target version is 31 and higher and your app defines `android:dataExtractionRules="@xml/app_backup_rules"`, follow the same steps above.

**If you consume SDK version higher or equal to 4.2.0 and your target version is lower than 31** add `tools:remove="android:dataExtractionRules"` to the application tag.

>For more information about Android Automatic Backup checkout [backup Developer's Guide](https://developer.android.com/guide/topics/data/autobackup.html) article.
