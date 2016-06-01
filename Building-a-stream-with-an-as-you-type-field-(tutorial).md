In this tutorial we will be explaining how to create a stream that, when added to a face, will ask you to enter a country name and provide an as-you-type interface for that field. So - when someone will type "United", "United States" (among others) will show up in a list for you to choose from.

Some streams that use this functionality are:

* The Weather stream - that will let you enter the name of a city and help auto-complete it from the weather API.

The code in this tutorial is based on the [Building Configurable Streams tutorial](https://github.com/VectorWatch/Developer-Platform/wiki/Building-configurable-streams-(tutorial)), so please make sure you go over that sample before continuing with this one.

In the "Building Configurable Streams" tutorial, we have seen that the "config" event is triggered in your code when a user adds a stream to a watch face, while returning the list of options a user can choose from.

Let's now see what needs to be changed so that the returned options are not only dynamic, but will be returned as-you-type:

```js
vectorWatch.on('config', function(event, response) {
    // your stream was just dragged onto a watch face
    logger.info('on config');

    var country = response.createAutocomplete('Country');
    country.setHint('Select country');
    country.setAsYouType(3); // after 3 characters, throw the "options" event to get matching countries
    country.setDynamic(true); // list options come from the server-side
    response.send();
});
```

When the "config" event was triggering, we are now creating a new Autocomplete element, and are adding it to the response object. You can see that the new list element is now set to be dynamic, and also - is set to be an "As You Type" field. What this means is that when the user types 3 or more characters in that field, the "options" event will be triggered:

```js
vectorWatch.on('options', function(event, response) {
    // dynamic options for a specific setting name was requested
    logger.info('on options');

    var settingName = event.getSettingName();
    var searchTerm = event.getSearchTerm();

    switch(settingName) {
        case 'Country':
            getCountriesList(searchTerm).then(function(countries) {
                for (var i=0;i<countries.length;i++) {
                    response.addOption(countries[i]['name']);
                }
                response.send();
            }).catch(function(e) {
                logger.error(e);
                response.addOption("ERROR");
                response.send();
            });
            break;
        default:
            logger.error("Invalid setting name: " + settingName);
            response.addOption('ERROR');
            response.send();
    }
});
```

All that's now left is to create the `getCountriesList` function that will populate the response object:

```js
function getCountriesList(searchTerm) {
    return new Promise(function (resolve, reject) {
        var url = 'https://restcountries.eu/rest/v1/name/' + encodeURIComponent(searchTerm);

        request(url, function (error, httpResponse, body) {
            if (httpResponse.statusCode != 200) {
                reject('Countries REST call error ' + httpResponse.statusCode + ' for ' + url + ' : ' + error);
            }

            try {
                var bodyObject = JSON.parse(body);
                resolve(bodyObject);
            } catch(err) {
                reject('Malformed REST service response for ' + url + ': ' + err.message);
            }

        });
    });
}
```

You can notice that it will call and external API from restcountries.eu and populates the response object.

So now, you add the stream to a watch face (in the emulator on on your phone), you will be able to use the text field to start typing a country name.

But no matter the choice, your selection will be ignored. This is because when the "subscribe" event is triggered, a "malformed user setting" error is thrown.

So we now need to update the "subscribe" event code to take your "Country" selection into account:

```js
vectorWatch.on('subscribe', function(event, response) {
    // your stream was added to a watch face
    var streamText;
    try {
        streamText = event.getUserSettings().settings['Country'].name;
        logger.info('on subscribe: ' + streamText);
    } catch(err) {
        logger.error('on subscribe - malformed user setting: ' + err.message);
        streamText = 'ERROR';
    }

    response.setValue(streamText);

    response.send();
});
```

At this point you have a dynamic configuration screen for your stream, with the options being computed dynamically based on the user's input after 2 characters were entered in the stream. Feel free to play with it on your watch or in the emulator.

If you want to complicate it a bit further, we can update it so that when the user sets up the stream, during the "subscribe" event it calls the REST web service again getting something like the currency used in that country:

```js

vectorWatch.on('subscribe', function(event, response) {
    // your stream was added to a watch face
    var streamText;
    try {
        getCountryCurrency(event.getUserSettings().settings['Country'].name).then(function(currency) {
            response.setValue(currency);
            response.send();
        }).catch(function(e) {
            logger.error(e);
            response.setValue("ERROR");
            response.send();
        });

        logger.info('on subscribe: ' + streamText);
    } catch(err) {
        logger.error('on subscribe - malformed user setting: ' + err.message);
        response.setValue("ERROR");
        response.send();
    }
});

function getCountryCurrency(country) {
    return new Promise(function (resolve, reject) {
        var url = 'https://restcountries.eu/rest/v1/name/' + encodeURIComponent(country);

        request(url, function (error, httpResponse, body) {
            if (httpResponse.statusCode != 200) {
                reject('Countries REST call error ' + httpResponse.statusCode + ' for ' + url + ' : ' + error);
            }

            try {
                var bodyObject = JSON.parse(body);
                resolve(bodyObject[0]['currencies'][0]);
            } catch(err) {
                reject('Malformed REST service response for ' + url + ': ' + err.message);
            }

        });
    });
}
```

You can find the final code for this sample in the [autocomplete.js](https://github.com/VectorWatch/Developer-Platform/blob/master/streams/autocomplete.js) file in this repository.

Next up - [we'll be building a stream that updates regularly](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-that-updates-regularly-(tutorial)).