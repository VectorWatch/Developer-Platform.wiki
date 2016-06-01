## process.env variables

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

**Undefined vectorWatch.on(eventName:string, callbackFunctuion:function)**

**Undefined vectorWatch.createServer([callbackFunction:function])**

## Logger

**[vectorWatch](#vectorwatch).logger**

## GridList

Creating a GridList instance:
**[response](#onconfigresponse).createGridList(name:String)**

#### Public Methods and Properties

**Undefined addOption(name:String, value:String)**

## Autocomplete

Creating an Autocomplete instance:
*[response](#onconfigresponse).createAutocomplete(name:String)*

This creates a new Autocomplete step in the "Add stream to face" setup wizard. The name will be used on the phone UI as well as in the other events that will be triggered subsequently.

#### Public Methods and Properties

**Undefined setHint(hint:String)**
Sets the hint of this list - to be displayed on the phone while on the current step when adding the stream to a face.

`Undefined addOption(name:String, value:String)`
Adds new options to the current list - to be displayed to the user as they go through the wizard.

`Undefined setDynamic(state: Boolean)`
The current Autocomplete list could also load its options dynamically by throwing the "options" event. This is useful for cases where list elements are different based on previous choices or user inputs.

`Undefined setAsYouType(nChars:int)`
For dynamic lists, you can set them up in such a way that once the user started typing a minimum number if characters (nChars), the "options" event will be triggered to get possible values.

This can be useful if you are dealing with large lists that you want to filter as the user types.

## OnConfigEvent

[vectorWatch](#vectorwatch).on('config', function(*event*, response) {})

### OnConfigResponse

[vectorWatch](#vectorwatch).on('config', function(event, *response*) {})

.createAutocomplete(name)

.createGridList(name)

.send()