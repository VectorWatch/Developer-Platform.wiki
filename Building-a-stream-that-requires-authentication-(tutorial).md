In this tutorial we will be explaining how to create a stream that requires authentication.

Some streams that use this functionality are:

* The Facebook stream - that will require that the user logs-in once the stream is downloaded to the phone

The code in this tutorial is based on the [Hello World Stream tutorial](https://github.com/VectorWatch/Developer-Platform/wiki/Getting-Started-with-Vector-Watch-Streams), so please make sure you go over that sample before continuing with this one.

In the Hello World stream we built a stream that was showing a basic "Hello World!" text on a user's watch. In this tutorial we will update it to require that the user logs-in to Facebook when downloading the stream and then, as the user adds it to a watch face, the current number of Facebook Friends will be displayed in the stream text.

First, we will need to create a Facebook App. Start at https://developers.facebook.com/apps/ and create a "Website" app. Give it a name and select a category - like "Productivity". You can then skip the app set-up process, and make sure you save your App ID and your App Secret.

Back to the Developers Platform, for the stream to require authentication, go in the stream's settings and check the "Requires authentication" checkbox.

Since this box is now checked, we need to register a auth provider with Vector Watch:

```js
var OAuth2Provider = require('vectorwatch-authprovider-oauth2');
var StorageProvider = require('vectorwatch-storageprovider');

var authProvider = new OAuth2Provider (StorageProvider, {
    clientId: ***, // your App Id
    clientSecret: ***, // your App Secret

    accessTokenUrl: 'https://graph.facebook.com/oauth/access_token',
    authorizeUrl: 'https://www.facebook.com/dialog/oauth?response_type=code&scope=user_events,user_posts'
});

vectorWatch.setStorageProvider(storageProvider);
vectorWatch.setAuthProvider(authProvider);
```
 

..............

..............

..............

You should be set now. Try testing the stream in the emulator on your watch. 

You can find the final code for this sample in the [authenticate.js](https://github.com/VectorWatch/Developer-Platform/blob/master/streams/authenticate.js) file in this repository.

Next up - [we'll build a stream that updates base on 3rd party events](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-that-updates-on-event-using-3rd-party-services-(tutorial)).