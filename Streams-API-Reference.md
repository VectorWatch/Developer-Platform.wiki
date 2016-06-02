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

**vectorWatch.pushStreamValue(channelLabel, streamText:String)**

Can be called to push stream text updates to all the users that subscribed to your stream. See the [Building a stream that updates regularly](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-that-updates-regularly-(tutorial)) tutorial for details.

**vectorWatch.setStorageProvider(storageProvider:[StorageProvider](https://github.com/VectorWatch/Developer-Platform/wiki/StorageProvider))**

Sets the storage provider

**vectorWatch.setAuthProvider(authProvider:[OAuth2Provider](https://github.com/VectorWatch/Developer-Platform/wiki/AuthProvider))**

Sets the authentication providers - for streams that require users to log-in into a 3rd party service to be used

## VectorWatch Events

Various user actions will trigger events in your code when adding or removing streams from watch faces.

#### config

This event is triggered when a user added your stream to a watch face. It should respond with the full list of possible steps that the user has to go through as either [Autocomplete](https://github.com/VectorWatch/Developer-Platform/wiki/Lists#autocomplete) or [GridList](https://github.com/VectorWatch/Developer-Platform/wiki/Lists#gridlist)s.

To listen to the "config" event on your code:

**[vectorWatch](#vectorwatch).on('config', function(event:[RequestConfigEvent](https://github.com/VectorWatch/Developer-Platform/wiki/RequestConfig#requestconfigevent), response:[RequestConfigResponse](https://github.com/VectorWatch/Developer-Platform/wiki/RequestConfig#requestconfigresponse)) {});**

#### options

This event is triggered to get possible option names and values in a given wizard step, for dynamic lists.

To listen to the "options" event on your code:

**[vectorWatch](#vectorwatch).on('options', function(event:[RequestOptionsEvent](https://github.com/VectorWatch/Developer-Platform/wiki/RequestOptions#requestoptionsevent), response:[RequestOptionsResponse](https://github.com/VectorWatch/Developer-Platform/wiki/RequestOptions#requestoptionsresponse)) {});**

#### subscribe

This event is triggered when the used completed their wizard, to subscribe the current user to your stream, while also returning the value of the stream based on their selection.

To listen to the "subscribe" event on your code:

**[vectorWatch](#vectorwatch).on('subscribe', function(event:[SubscribeToStreamEvent](https://github.com/VectorWatch/Developer-Platform/wiki/RequestSubscribe#subscribetostreamevent), response:[SubscribeToStreamResponse](https://github.com/VectorWatch/Developer-Platform/wiki/RequestSubscribe#subscribetostreamresponse)) {});**

#### unsubscribe

This event is triggered when the used removed your stream from a watch face.

To listen to the "unsubscribe" event on your code:

**[vectorWatch](#vectorwatch).on('unsubscribe', function(event:[RequestUnsubscribeEvent](https://github.com/VectorWatch/Developer-Platform/wiki/RequestSubscribe#requestunsubscribeevent), response:[RequestUnsubscribeResponse](https://github.com/VectorWatch/Developer-Platform/wiki/RequestSubscribe#requestunsubscriberesponse)) {});**

#### webhook

The Vector Cloud Platform implements webhooks, thus enabling a way for 3rd party services to call your stream that can then update the subscribed users.

This event is triggered when a 3rd party services calls your webhook.

To listen to the "webhook" event on your code:

**[vectorWatch](#vectorwatch).on('webhook', function(event:[RequestWebhookEvent](https://github.com/VectorWatch/Developer-Platform/wiki/RequestWebhook#requestwebhookevent), response:[RequestWebhookResponse](https://github.com/VectorWatch/Developer-Platform/wiki/RequestWebhook#requestwebhookresponse)) {});**
## Logger

**[vectorWatch](#vectorwatch).logger**

The output will be captured by the Vector Cloud platform and made available to the developers for debugging purposes.

#### Public Methods and Properties

**Logger.info(message:String)**

Logs the message, outputs to the browser's console if running in the browser / will be discarded when running in production (in a docker).

**Logger.error(message:String)**

Logs the message, outputs to the browser's console if running in the browser / will be logged and made available to the developer when running in production (in a docker).