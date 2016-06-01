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

This event is triggered when a user added your stream to a watch face. It should respond with the full list of possible steps that the user has to go through as either [Autocomplete](#autocomplete) or [GridList](#gridlist)s.

To listen to the "config" event on your code:

**[vectorWatch](#vectorwatch).on('config', function(event:[RequestConfigEvent](#requestconfigevent), response:[RequestConfigResponse](#requestconfigresponse)) {});**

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

## RequestConfigEvent

**[vectorWatch](#vectorwatch).on('config', function(*event*, response) {});**

#### Public Methods and Properties

*Promise event.getAuthTokensAsync()*

Asynchronously gets the current user's authentication token, assuming a stream that requires authentication when being downloaded.

### RequestConfigResponse

The RequestConfigResponse will be passed as an argument to the "config" event callback:

**[vectorWatch](#vectorwatch).on('config', function(event, *response*) {})**

#### Public Methods and Properties

**[Autocomplete](#autocomplete) response.createAutocomplete(name::String)**

Adds a new Autocomplete steps in the stream add-to-face wizard.

**[GridList](#gridlist) response.createGridList(name::String)**

Adds a new GridList steps in the stream add-to-face wizard.

**response.send()**

Once all the steps were added to the wizard, packages and sends the response back to the phone.

## GridList

Creating a GridList instance:

**[response](#requestconfigresponse).createGridList(name:String)**

#### Public Methods and Properties

**GridList.addOption(name:String, value:String)**

Adds new options to the current grid - to be displayed to the user as they go through the wizard.

**GridList.setDynamic(state: Boolean)**

The current grid list could also load its options dynamically by throwing the "options" event. This is useful for cases where list elements are different based on previous choices.

## Autocomplete

Creating an Autocomplete instance:

**[response](#requestconfigresponse).createAutocomplete(name:String)**

This creates a new Autocomplete step in the "Add stream to face" setup wizard. The name will be used on the phone UI as well as in the other events that will be triggered subsequently.

#### Public Methods and Properties

**Autocomplete.setHint(hint:String)**

Sets the hint of this list - to be displayed on the phone while on the current step when adding the stream to a face.

**Autocomplete.addOption(name:String, value:String)**

Adds new options to the current list - to be displayed to the user as they go through the wizard.

**Autocomplete.setDynamic(state: Boolean)**

The current Autocomplete list could also load its options dynamically by throwing the "options" event. This is useful for cases where list elements are different based on previous choices or user inputs.

**Autocomplete.setAsYouType(nChars:int)**

For dynamic lists, you can set them up in such a way that once the user started typing a minimum number if characters (nChars), the "options" event will be triggered to get possible values.

This can be useful if you are dealing with large lists that you want to filter as the user types.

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