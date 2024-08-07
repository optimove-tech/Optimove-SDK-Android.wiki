## Enable Preference Center ##

Preference center can be enabled by adding  `.enablePreferenceCenter()` to the `Optimove.initialize()`. This requires a base64 encoded string that can be found in your Optimove preference center settings screen.

Note: Optimove credentials will also be required for the preference center feature to work.


``` java
Optimove.initialize(this, new OptimoveConfig.Builder(
            "optimoveCreds",
            "optimobileCreds")
            .enablePreferenceCenter("base64PreferenceCenterCreds")
            .build());
```

## Retrieving a list of preferences ##

To retrieve a list of preferences use the `getPreferencesAsync`.

Example for getting and logging a list of preferences
``` java
OptimovePreferenceCenter.getInstance().getPreferencesAsync((OptimovePreferenceCenter.ResultType result, Preferences preferences) -> {
            switch (result) {
                case ERROR_USER_NOT_SET:
                    Log.d(TAG, "customer not set!");
                    break;
                case ERROR:
                    Log.d(TAG, "Error! go check logs!");
                    break;
                case SUCCESS: {

                    Log.d(TAG, "configured channels: " + preferences.getConfiguredChannels().toString());
                    List<Topic> topics = preferences.getCustomerPreferences();

                    for (int i = 0; i < topics.size(); i++) {
                        Topic topic = topics.get(i);
                        Log.d(TAG, topic.getId() + " " + topic.getName() + " " + topic.getSubscribedChannels().toString());
                    }

                    break;
                }
                default:
                    Log.d(TAG, "unknown result type");
            }
        });
```

## Set customer preferences ##

For updating customer preferences use `setCustomerPreferencesAsync`.

Example for updating preferences after getting the list of current preferences
``` java
List<OptimovePreferenceCenter.Channel> configuredChannels = preferences.getConfiguredChannels();
                    List<Topic> topics = preferences.getCustomerPreferences();

                    List<PreferenceUpdate> updates = new ArrayList<>();
                    for (int i = 0; i < topics.size(); i++) {
                        updates.add(new PreferenceUpdate(topics.get(i).getId(), configuredChannels.subList(0, 1)));
                    }

                    OptimovePreferenceCenter.getInstance().setCustomerPreferencesAsync((OptimovePreferenceCenter.ResultType setResult) -> {
                        Log.d(TAG, result.toString());
                    }, updates);
```