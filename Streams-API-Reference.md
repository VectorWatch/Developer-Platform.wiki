## Environment variables

**process.env.STREAM_UID** - your unique identifier for your stream. It is automatically generated and added to the Docker environment.

**process.env.VECTOR_TOKEN** - your developer authentication token. It is automatically generated and added to the Docker environment.

## VectorWatch

All streams should use the VectorWatch module and instantiate it to make sure it runs properly:

```js
var VectorWatch = require('vectorwatch-browser');
var vectorWatch = new VectorWatch({
    streamUID: process.env.STREAM_UID,
    token: process.env.VECTOR_TOKEN
});
```

#### Public Methods and Properties

**[Logger](#logger) vectorWatch.logger**

Used to log traces, warning or errors. 

**vectorWatch.on(eventName:string, callbackFunction:function)**

Used to define callbacks for various events like "config", "options", "subscribe" and "unsubscribe".

**vectorWatch.createServer([callbackFunction:function])**

Once everything is defined, call the "createServer" function to execute your stream code and wait for events to be triggered.

## VectorWatch Events

Various user actions will trigger events in your code when adding or removing streams from watch faces.

#### config

This event is triggered when a user added your stream to a watch face. It should respond with the full list of possible steps that the user has to go through as either [Autocomplete](https://github.com/VectorWatch/Developer-Platform/wiki/Lists#autocomplete) or [GridList](https://github.com/VectorWatch/Developer-Platform/wiki/Lists#gridlist)s.

To listen to the "config" event on your code:

**[vectorWatch](#vectorwatch).on('config', function(event:[RequestConfigEvent](https://github.com/VectorWatch/Developer-Platform/wiki/RequestConfig#requestconfigevent), response:[RequestConfigResponse](https://github.com/VectorWatch/Developer-Platform/wiki/RequestConfig#requestconfigresponse)) {});**

#### options

This event is triggered to get possible option names and values in a given wizard step, for dynamic lists.

To listen to the "options" event on your code:

**[vectorWatch](#vectorwatch).on('options', function(event:[RequestOptionsEvent](#requestoptionsevent), response:[RequestOptionsResponse](#requestoptionsresponse)) {});**

#### subscribe

This event is triggered when the used completed their wizard, to subscribe the current user to your stream, while also returning the value of the stream based on their selection.

To listen to the "subscribe" event on your code:

**[vectorWatch](#vectorwatch).on('subscribe', function(event:[SubscribeToStreamEvent](#subscribetostreamevent), response:[SubscribeToStreamResponse](#subscribetostreamresponse)) {});**

#### unsubscribe

This event is triggered when the used removed your stream from a watch face.

To listen to the "unsubscribe" event on your code:

**[vectorWatch](#vectorwatch).on('unsubscribe', function(event:[RequestUnsubscribeEvent](#requestunsubscribeevent), response:[RequestUnsubscribeResponse](#requestunsubscriberesponse)) {});**

## RequestOptionsEvent

#### Public Methods and Properties

**event.req.body.settingName**

The name of the current step name in the wizard, as defied in the "configure" event while calling response.createAutocomplete(name) or the response.createGridList(name)

**[UserSettings](#usersettings) event.getUserSettings()**

Object with the selections the user made in the wizard so far

## RequestOptionsResponse

#### Public Methods and Properties

**response.addOption(name:String[, value:String])**

Adds a new options to the current list

**response.send()**

Packages and sends the response back to the phone

## SubscribeToStreamEvent

#### Public Methods and Properties

**[UserSettings](#usersettings) event.getUserSettings().settings**

Object with the selections the user made in the wizard

## SubscribeToStreamResponse

#### Public Methods and Properties

**response.setValue(streamText:String)**

Sets the value to be displayed in the stream on the watch face

**response.send()**

Packages and sends the response back to the phone

## UserSettings

#### Public Methods and Properties

**UserSettings.settings**

Key-value object with the selections that the user made.

## Logger

**[vectorWatch](#vectorwatch).logger**

The output will be captured by the Vector Cloud platform and made available to the developers for debugging purposes.

#### Public Methods and Properties

**Logger.info(message:String)**

Logs the message, outputs to the browser's console if running in the browser / will be discarded when running in production (in a docker).

**Logger.error(message:String)**

Logs the message, outputs to the browser's console if running in the browser / will be logged and made available to the developer when running in production (in a docker).