## Enable Preference Center ##

#### Standard Initialization

To enable the preference center functionality, follow these steps:

1. Find the preference center credentials string in your Optimove preference center settings screen.
2. Enable preference center like so:

``` java
Optimove.initialize(this, new OptimoveConfig.Builder("optimoveCreds", "optimobileCreds")
            .enablePreferenceCenter("preferenceCenterCredentials")
            .build());
```
**Important:** You'll need to provide your Optimove credentials for the preference center feature to work.

#### Delayed Initialization 
Similar to [here](https://github.com/optimove-tech/Optimove-SDK-Android/wiki/Initializing-the-SDK#late-initialisation) you can finish feature initialization later, for example, when your dynamically loaded credentials become available.

1. Add preference center to the list of desired features in the config builder. Note that Optimove needs to be included in the set of features for the preference center to work:

```java
OptimoveConfig.FeatureSet featureSet = new OptimoveConfig.FeatureSet().withOptimove().withPreferenceCenter();

Optimove.initialize(this, new OptimoveConfig.Builder(OptimoveConfig.Region.DEV, featureSet).build());
```

2. Retrieve the `preferenceCenterCredentials` string from your Optimove preference center settings screen.
3. Pass this string along with your other credentials in the `Optimove.setCredentials()` method as shown below:

```java
Optimove.setCredentials(
  optimoveCredentials: yourOptimoveCredentials,
  optimobileCredentials: yourOptimobileCredentials,
  preferenceCenterCredentials: yourPreferenceCenterCredentials
)
```

## Get customer preferences

To fetch a list of customer preferences, use the `getPreferencesAsync` method. Here’s an example implementation: 
``` java
OptimovePreferenceCenter.getInstance().getPreferencesAsync((OptimovePreferenceCenter.ResultType result, Preferences preferences) -> {
            switch (result) {
                case ERROR_USER_NOT_SET:
                    ...
                    break;
                case ERROR:
                    ...
                    break;
                case SUCCESS: {
                    ...
                    break;
                }
                default:
                    ...
            }
        });
```

#### Preference Properties
**Configured Channels** (the channels configured for the brand group)
```java
preferences.getConfiguredChannels() // List<Channel> e.g. MOBILE_PUSH, SMS
```
**Customer Preferences**
```java
List<Topic> customerPreferences = preferences.getCustomerPreferences() // List of customer preferences
customerPreferences[0].getId() // topic id
customerPreferences[0].getName() // topic name
customerPreferences[0].getDescription() // topic description
customerPreferences[0].getSubscribedChannels() // List<Channel> channels the customer is subscribed to, e.g. MOBILE_PUSH, SMS
```

## Set customer preferences
For updating customer preferences use `setCustomerPreferencesAsync`: 

Example for updating preferences after getting the list of current preferences
``` java
OptimovePreferenceCenter
    .getInstance()
    .setCustomerPreferencesAsync((OptimovePreferenceCenter.ResultType setResult) -> {
       ...
    }, updates);
```