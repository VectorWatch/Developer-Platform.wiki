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
    console.log('on subscribe');
 
    var streamText = getCurrentTime();

    response.setValue(streamText);
    response.send();
});

function getCurrentTime() {
    var d = new Date();
    return d.getHours() + ':' + d.getMinutes();
}
```

Next up - [we'll build a stream that requires authentication](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-that-requires-authentication-(tutorial)).