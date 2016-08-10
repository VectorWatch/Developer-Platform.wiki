In this tutorial we will be explaining how to create a stream that pushes new data every 30 minutes.

Some streams that use this functionality are:

* The weather stream - that will send weather updates every 30 minutes
* The stocks stream - that will send stock price updates every 30 minutes

The code in this tutorial is based on the [Hello World Stream tutorial](https://github.com/VectorWatch/Developer-Platform/wiki/Getting-Started-with-Vector-Watch-Streams), so please make sure you go over that sample before continuing with this one.

In the Hello World stream we built a stream that was showing a basic "Hello World!" text on a user's watch. In this tutorial we will update it to show the current time on our server, and will update every 30 minutes.

First, we'll make sure that when the "subscribe" event returns the current time instead of the "Hello World" text:

```js
vectorWatch.on('subscribe', function(event, response) {
    // your stream was added to a watch face
    logger.info('on subscribe');
 
    var streamText = getCurrentTime();

    response.setValue(streamText);
    response.send();
});

function zerofy(n) {
    return (n<10)?'0'+n:n;
}

function getCurrentTime() {
    var d = new Date();
    return zerofy(d.getHours()) + ':' + zerofy(d.getMinutes());
}
```

Now, when a user adds the stream to a watch face, the current server time is displayed on the watch. Next - let's see how we can update it on a regular basis.

To be able to update the stream value, you'll have to use the vectorwatch-storageprovider, which will expose all the data that you need to send those stream push updates, and node-schedule that will help with the job scheduling.

To use the storage provider, make sure you require, instantiate and link it to the vectorWatch object:

```js
var StorageProvider = require('vectorwatch-storageprovider');
var storageProvider = new StorageProvider();
vectorWatch.setStorageProvider(storageProvider);
```

Let's also add the node-schedule dependency that will let us run scheduled jobs.

```js
var Schedule = require('node-schedule');
```

Then, when starting your server (usually at the end of your file), add a callback for your code that will schedule the update job, and define the job scheduling function:

```js
function scheduleJob() {
    var scheduleRule = new Schedule.RecurrenceRule();
    scheduleRule.minute = [15, 45]; // will execute at :15 and :45 every hour
    Schedule.scheduleJob(scheduleRule, pushUpdates);
}

vectorWatch.createServer(scheduleJob);
```

Now all that's left is to define the `pushUpdates` function - that will do the actual push updates:

```js
function pushUpdates() {
    var streamText = getCurrentTime();
    storageProvider.getAllUserSettingsAsync().then(function(records) {
        records.forEach(function(record) {
            // record.userSettings
            vectorWatch.pushStreamValue(record.channelLabel, streamText);
        });
    });
}
```

Read more about the Storage Provider functionality in our [API Documentation](https://github.com/VectorWatch/Developer-Platform/wiki/StorageProvider).

You should be set now. Try testing the stream in the emulator on your watch. 

You can find the final code for this sample in the [updating.js](https://github.com/VectorWatch/Developer-Platform/blob/master/streams/updating.js) file in this repository.

Next up - [we'll build a stream that requires authentication](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-that-requires-authentication-(tutorial)).