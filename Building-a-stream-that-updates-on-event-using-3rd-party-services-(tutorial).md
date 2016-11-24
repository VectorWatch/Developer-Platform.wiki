In this tutorial we will be explaining how to create a stream that can be called by 3rd party services using web hooks to initiate stream data updates.

Some streams that use this functionality are:

* The Facebook stream (# of likes on my last post) - that will update when getting new likes.
More: https://developers.facebook.com/docs/graph-api/webhooks

The code in this tutorial is based on the [Hello World Stream tutorial](https://github.com/VectorWatch/Developer-Platform/wiki/Getting-Started-with-Vector-Watch-Streams), so please make sure you go over that sample before continuing with this one.

In the Hello World stream we built a stream that was showing a basic "Hello World!" text on a user's watch. In this tutorial we will update it to update the stream call based on a webhook.

Each stream exposes a specific URL that you can use as a webhook. The URL contains the stream UUID, that you can get from the stream editing URL:

https:// developer.vectorwatch.com/plaform/#/developer/stream/**12345678901234567890**/0

(in this case, the stream UUID would be **12345678901234567890**)

The URL that you would then use as the WebHook URL has the following format:

https:// endpoint.vector.watch/VectorCloud/rest/v1/stream/**12345678901234567890**/webhook

When this URL is called, the "webhook" event is triggered in your code. You'll nee to write the proper code to catch this event, followed by an eventual push to some or all the users that are subscribed:

```js
vectorWatch.on('webhook', function (event, response) {
    logger.info('Webhook!');
    
    var streamText = event.getQuery()['msg'];
    if (typeof streamText == 'undefined') {
        streamText = 'Unknown';
    }
    pushUpdate(streamText);
    
    response.setContentType('text/plain');
    response.statusCode = 200;
    response.setContent('OK');
    response.send();
});

function pushUpdate(streamText) {
    storageProvider.getAllUserSettingsAsync().then(function(records) {
        records.forEach(function(record) {
            // record.userSettings
            vectorWatch.pushStreamValue(record.channelLabel, streamText);
        });
    });
}
```

See more about the "webhook" events in our [API documentation](https://github.com/VectorWatch/Developer-Platform/wiki/Streams-API-Reference#vectorwatch-events).



As you can see, we are using the Vector Watch storageProvider to be able to cycle through the users that subscribed to this stream, so make sure you add it at the top of your stream:

```js
var StorageProvider = require('vectorwatch-storageprovider');
var storageProvider = new StorageProvider();
vectorWatch.setStorageProvider(storageProvider);
```

To test the stream, you'll have to do the following:

First - make sure that the stream is running in your browser. The "Run" button should have a green icon next to it. Then, add the stream to your watch face using the emulator.
 
Next, access the webhook URL with a "msg" GET parameter:

**!Important. Your stream needs to be published (at least privately) for the webhook to be forwarded.**

https:// endpoint.vector.watch/VectorCloud/rest/v1/stream/***12345678901234567890***/webhook?msg=Webhook

(please remember to change the stream UUID with yours)

At this point, you should see the "Hello" message being displayed on the emulator, which means that the webhook call resulted in the stream to change values.

You should be set now. Try testing the stream some more in the emulator on your watch. 

You can find the final code for this sample in the [webhooks.js](https://github.com/VectorWatch/Developer-Platform/blob/master/streams/webhooks.js) file in this repository.

Next up - [we'll build an exchange rate stream](https://github.com/VectorWatch/Developer-Platform/wiki/Building-an-Exchange-Rate-Stream-(tutorial)).