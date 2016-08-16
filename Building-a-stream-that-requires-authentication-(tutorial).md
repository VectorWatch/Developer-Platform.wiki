In this tutorial we will be explaining how to create a stream that requires authentication.

Some streams that use this functionality are:

* The Facebook stream - that will require that the user logs-in once the stream is downloaded to the phone

The code in this tutorial is based on the [Hello World Stream tutorial](https://github.com/VectorWatch/Developer-Platform/wiki/Getting-Started-with-Vector-Watch-Streams), so please make sure you go over that sample before continuing with this one.

In the Hello World stream we built a stream that was showing a basic "Hello World!" text on a user's watch. In this tutorial we will update it to require that the user logs-in to Facebook when downloading the stream and then, as the user adds it to a watch face, the current number of Facebook Friends will be displayed in the stream text.

First, we will need to create a Facebook App. Start at https://developers.facebook.com/apps/ and create a "Website" app. Give it a name and select a category - like "Productivity".

Next, select "Website" as your platform, and enter "https://developer.vectorwatch.com/" as the website URL.

When done, make sure you save your App ID and your App Secret.

Back to the Developers Platform, for the stream to require authentication, go in the stream's settings and check the "Requires authentication" checkbox.

Since this box is now checked, we need to register a auth provider with Vector Watch:

```js
var OAuth2Provider = require('vectorwatch-authprovider-oauth2');
var StorageProvider = require('vectorwatch-storageprovider');
var request = require('request');

var storageProvider = new StorageProvider();
vectorWatch.setStorageProvider(storageProvider);

var authProvider = new OAuth2Provider (storageProvider, {
    clientId: '***', // your App Id
    clientSecret: '***', // your App Secret

    accessTokenUrl: 'https://graph.facebook.com/oauth/access_token',
    authorizeUrl: 'https://www.facebook.com/dialog/oauth?response_type=code&scope=user_events,user_posts',
    callbackUrl: 'https://developer.vectorwatch.com/platform/authCallback/'+process.env.STREAM_UUID+'/' + process.env.VERSION
});
vectorWatch.setAuthProvider(authProvider);
```

Make sure that you replace the clientID (App ID) and the clientSecret (App Secret) with the values you got when creating the Facebook App.

Read more about OAuth2Provider in our [API Documentation](https://github.com/VectorWatch/Developer-Platform/wiki/AuthProvider).

When downloading this stream on the emulator or on you watch, you will first be asked to log-in with your Facebook account. This is an end-user behavior and has nothing to do with the Facebook account you have used to create the app previously. That account is a Facebook Developer account.

After adding the stream to a watch face, you will see that the stream text is still "Hello World!". What we need to do next is call a Facebook API that will return the user's number of Facebook friends so that we can display it in the stream text.

```js
vectorWatch.on('subscribe', function(event, response) {
    // your stream was added to a watch face
    logger.info('on subscribe');

    event.getAuthTokensAsync().then(function(authTokens) {
        if (!authTokens) {
            response.sendInvalidAuthTokens();
        }

        var options = {
            url: 'https://graph.facebook.com/v2.6/me/?fields=id%2Cname',
            headers: {
                'Authorization': 'OAuth ' + authTokens.access_token
            }
        };

        request(options, function(error, httpResponse, body) {
            if (error) {
                logger.error('REST call error: ' + error.message + ' for ' + options.url);
                response.setValue("ERROR");
                response.send();
                return;
            }

            if (httpResponse && httpResponse.statusCode != 200) {
                logger.error('REST call error: ' + httpResponse.statusCode + ' for ' + options.url);
                response.setValue("ERROR");
                response.send();
                return;
            }

            try {
                body = JSON.parse(body);
                response.setValue(body['name']);
            } catch (err) {
                logger.error('Malformed JSON response from ' + options.url + ': ' + err.message);
                response.setValue("ERROR");
            }

            response.send();
        });
    });
});
```

You should be set now. Try testing the stream in the emulator on your watch. 

You can find the final code for this sample in the [authenticate.js](https://github.com/VectorWatch/Developer-Platform/blob/master/streams/authenticate.js) file in this repository.

Next up - [we'll build a stream that updates base on 3rd party events](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-that-updates-on-event-using-3rd-party-services-(tutorial)).