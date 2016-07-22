## StorageProvider

The StorageProvider can be used to store key/value data for each individual user that is using your stream.

If added to the VectorWatch object using the vectorWatch.setStorageProvider() call, we will automatically store entries for all users and all the options that they chose.

See the [Building a stream that updates regularly](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-that-updates-regularly-(tutorial)) tutorial for details.

#### Public Methods and Properties

**Promise storageProvider.getAllUserSettingsAsync()**

Returns a list with all DISTINCT user settings and channelLabels based on all the users that subscribed to your stream.

Let's assume that you have a stream that has a configuration step with 4 options, and 5 users added the stream. 2 chose the 1st option, 2 the 2nd and 1 the 3rd option, while none the 4th option. The list of user settings will have 3 elements - one for every combination of settings that were used.

**records[i].userSettings** is an object with all the settings for the current user

**records[i].channelLabel** is used to identify the users so that we can send them push notifications

When using the **vectorWatch.pushStreamValue(records[i].channelLabel, streamText)** call further on, you will send the streamText 3 times, and the Vector Cloud will multiplex it to the 5 users that subscribed.

logger.info() the list to understand how it's populated
