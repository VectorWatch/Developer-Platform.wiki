In this tutorial we will be explaining how to create a stream that requires configuration options when adding it to a watch face.

Some streams that use this functionality are:

* The date stream - that will ask for a date format once added to a watch face
* The weather stream - that will ask for a city name once added to a watch face

The code in this tutorial is based on the [Hello World Stream tutorial](https://github.com/VectorWatch/Developer-Platform/wiki/Getting-Started-with-Vector-Watch-Streams), so please make sure you go over that sample before continuing with this one.

In the previous tutorial, we have seen that the "config" event is triggered in your code when a user adds a stream to a watch face.

In the code that corresponds to the "config" event there is a response object that will need to be populated with options that will show to the user once they add the stream to a face.

Here is a code sample that will display a basic grid for the user to choose from:

```js
vectorWatch.on('config', function(event, response) {
    // your stream was just dragged onto a watch face
    logger.info('on config');

    var what = response.createGridList('What');
    what.addOption('Hello');
    what.addOption('Bienvenue');
    what.addOption('Hola');

    response.send();
});
```

See more about the "config" events in our [API documentation](https://github.com/VectorWatch/Developer-Platform/wiki/Streams-API-Reference#vectorwatch-events).

So now, you add the stream to a watch face (in the emulator on on your phone), you will be asked to choose one of the options defined above before the stream gets added to the watch face.

But no matter the choice, the same "Hello World!" text will show up on the watch face. This is because when the "subscribe" event is triggered, the previous user selection is ignored.

To take it into account, you simply need to update the "subscribe" event code to something like:

```js
vectorWatch.on('subscribe', function(event, response) {
    // your stream was added to a watch face
    var streamText;
    try {
        streamText = event.getUserSettings().settings['What'].name;
        logger.info('on subscribe: ' + streamText);
    } catch(err) {
        logger.error('on subscribe - malformed user setting: ' + err.message);
        streamText = 'ERROR';
    }

    response.setValue(streamText);

    response.send();
});
```

See more about the "subscribe" events in our [API documentation](https://github.com/VectorWatch/Developer-Platform/wiki/Streams-API-Reference#vectorwatch-events).

At this point you can also `logger.info(event.getUserSettings());` to get a better understanding of what you can work with.

You can find the final code for this sample in the [configrable.js](https://github.com/VectorWatch/Developer-Platform/blob/master/streams/configurable.js) file in this repository.

Next up - [let's see how we can create dynamic stream options](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-with-dynamic-configuration-options-(tutorial)).