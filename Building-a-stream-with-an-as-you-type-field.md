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
    country.setAsYouType(3);
    country.setDynamic(true);

    response.send();
});
```

When the "config" event was triggering, we are now creating a new Autocomplete element, and are adding it to the response object. You can see that the new list element now is set to be dynamic, and also - is set to be an "As You Type" field. What this means is that when the user types 3 or more characters in that field, the "options" event will be triggered:

```js
vectorWatch.on('options', function(event, response) {
    // dynamic options for a specific setting name was requested
    logger.info('on options');

    var settingName = event.getSettingName();
    var searchTerm = event.getSearchTerm();

    switch(settingName) {
        case 'Country':
            getCountriesList(response, searchTerm);
            break;
        default:
            logger.error('Invalid setting name: ' + settingName);
            response.addOption('ERROR');
            response.send();
    }
});
```

So now, you add the stream to a watch face (in the emulator on on your phone), you will go through a two-step wizard to choose your options.

But no matter the choice, the second option will be ignored. This is because when the "subscribe" event is triggered, only the first option is taken into account.

To use the second option as well, you simply need to update the "subscribe" event code to something like:

```js
vectorWatch.on('subscribe', function(event, response) {
    // your stream was added to a watch face
    logger.info('on subscribe');

    var settings = event.getUserSettings().settings;
    var streamText = settings['What'].name + ' ' + settings['Who'].name;

    response.setValue(streamText);
    response.send();
});
```

Great, now we have it working. A two-step stream configuration wizard. Still, this is not what our goal was. Our goal was to have the 2nd step show values based on what the user chose in the first step. So how do we do this?

When the "config" event is triggered, we now send the elements (a grid and an autocomplete field) together with their data. What we need to do instead is specify that we are talking about dynamically-populated options. Here is how to do that:

```js
vectorWatch.on('config', function(event, response) {
    // your stream was just dragged onto a watch face
    logger.info('on config');

    var what = response.createGridList('What');
    what.setDynamic(true);
    what.addOption('Hello');
    what.addOption('Bonjour');
    what.addOption('Hola');

    var who = response.createAutocomplete('Who');
    who.setDynamic(true);

    response.send();
});
```

Have you noticed the `.setDynamic(true);` call? This is what makes a list or a grid dynamic.

But now - there should be another event that is triggered to load those dynamic options based on the users' choice. That event is called "options".

In our case, let's return a different list of potential elements as follows:

* Hello
 * Frield
 * Vector
 * World
* Bonjour
 * Mon Ami
 * Vector
 * Le Monde
* Hola
 * Amigo
 * Vector
 * Mundo

Here is the code you need to add in order to return the correct values:

```js
vectorWatch.on('options', function(event, response) {
    // dynamic options for a specific setting name was requested
    logger.info('on options');
    var settings = event.getUserSettings().settings;

    switch(event.req.body.settingName) {
        case 'Who':
            switch(settings['What'].name) {
                case 'Hello':
                    response.addOption('Friend');
                    response.addOption('Vector');
                    response.addOption('World');
                    break;
                case 'Bienvenue':
                    response.addOption('Mon Ami');
                    response.addOption('Vector');
                    response.addOption('Le Monde');
                    break;
                case 'Hola':
                    response.addOption('Amigo');
                    response.addOption('Vector');
                    response.addOption('Mundo');
                    break;
            }
            break;
    }

    return response;
});
```

At this point you have a dynamic configuration screen for your stream. Feel free to play with it on your watch or in the emulator.

You can find the final code for this sample in the [configrable-dynamic.js](https://github.com/VectorWatch/Developer-Platform/blob/master/streams/configurable-dynamic.js) file in this repository.

Next up - [we'll be building a stream that updates regularly](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-that-updates-regularly-(tutorial)).