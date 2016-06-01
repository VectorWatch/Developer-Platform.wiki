## StorageProvider

The StorageProvider can be used to store key/value data for each individual user that is using your stream.

If added to the VectorWatch object using the vectorWatch.setStorageProvider() call, we will automatically store entries for all users and all the options that they chose.

See the [Building a stream that updates regularly](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-that-updates-regularly-(tutorial)) tutorial for details.

#### Public Methods and Properties

**Promise storageProvider.getAllUserSettingsAsync()**

Returns a list with all DISTINCT user settings and channelLabels based on all the users that subscribed to your stream.

logger.info() the list to understand how it's created
