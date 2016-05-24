In this tutorial we will be explaining how to create a stream that requires configuration options when adding it to a watch face.

Some streams that use this functionality are:

* The date stream - that will ask for a date format once added to a watch face
* The weather stream - that will ask for a city name once added to a watch face

In the previous tutorial, we have seen that the "config" event is triggered in your code when a user adds a stream to a watch face.

In the code that corresponds to the "config" event there is a response object that will need to be populated with options that will show to the user once they add the stream to a face.

Here is a code sample that will display a basic grid for the user to choose from:

```js
vectorWatch.on('config', function(event, response) {
    // your stream was just dragged onto a watch face
    console.log('on config');

    response.send();
});
```
Tutorial contents TBD