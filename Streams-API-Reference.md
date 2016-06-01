## process.env variables

.STREAM_UID - your unique identifier for your stream. It is automatically generated and added to the Docker environment.

.VECTOR_TOKEN - your developer authentication token. It is automatically generated and added to the Docker environment.

## VectorWatch

All streams should use the VectorWatch module and instantiate it to make sure it runs properly:

```js
var VectorWatch = require('vectorwatch-browser');
var vectorWatch = new VectorWatch({
    streamUID: process.env.STREAM_UID,
    token: process.env.VECTOR_TOKEN
});
```

*Public Methods and Properties*

`[Logger](#logger)logger`

`Undefined on(eventName:string, callbackFunctuion:function)`

`Undefined createServer([callbackFunction:function])`

## Logger
[vectorWatch](#vectorwatch).logger

## GridList

[response](#onconfigresponse).createGridList(name)

.addOption(name, value)

## createAutocomplete

[response](#onconfigresponse).createAutocomplete(name)

.setHint(hint)

.setDynamic(true|false)

.addOption(name, value)

.setAsYouType(nChars)

## OnConfigEvent

[vectorWatch](#vectorwatch).on('config', function(*event*, response) {})

### OnConfigResponse

[vectorWatch](#vectorwatch).on('config', function(event, *response*) {})

.createAutocomplete(name)

.createGridList(name)

.send()