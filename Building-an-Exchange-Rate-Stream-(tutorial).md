In this tutorial we will be explaining how to create an exchange rate stream.

We will use configurable options to ask the user to select a "from" and a "to" currency;

We will check for new exchange rates every hour and update all the users that are subscribed to this stream. We'll be using an open API from Yahoo to get the exchange rates.

The code in this tutorial is based on [Building a stream with an as you type field](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-with-an-as-you-type-field-(tutorial)), so please make sure you go over that sample before continuing with this one.

In the "Building a stream with an as you type field" tutorial we built a stream that was requiring users to enter a country name, then we were doing API calls to show the currency being used in that particular country.

In our case, while end users will configure the stream, they will have to enter three things: A "From" currency, a "To" currency, and then a format (value only or value and labels).

To do this, the "config" event would have to look like this:

```js
vectorWatch.on('config', function(event, response) {
    // your stream was just dragged onto a watch face
    logger.info('on config');

    var from = response.createAutocomplete('From');
    from.setHint('Select from currency');
    from.setDynamic(true);
    from.setAsYouType(1);

    var to = response.createAutocomplete('To');
    to.setHint('Select to currency');
    to.setDynamic(true);
    to.setAsYouType(1);

    var format = response.createGridList('Format');
    format.setHint('Select format');
    format.addOption('Value');
    format.addOption('Value & Labels');

    response.send();
});
```

The "From" and "To" inputs are dynamic, so we'd need to use the "options" event to populate them when the users start typing. As you can see above, the "option" event will be called after the 1st character was entered by the end user.

We will use a predefined list of currencies to return the proper potential currency names that match what the user entered:

```js
var currencies = ["BWP", "SGD", "PEN", "TWD", "BRL", "DZD", "MYR", "BYN", "SHP", "BDT", "BOB", "TZS", "BSD", "BND", "IQD", "LVL", "BBD", "CRC", "ALL", "ERN", "MVR", "MDL", "GIP", "AFN", "ITL", "GTQ", "FJD", "RWF", "XCD", "ZAR", "ECS", "NPR", "BYR", "PYG", "MXN", "DOP", "MAD", "GBP", "DJF", "CUC", "BHD", "COP", "YER", "USD", "BZD", "MGA", "BTN", "MKD", "KGS", "LSL", "XDR", "KZT", "KWD", "SOS", "RON", "LBP", "XPD", "SVC", "PKR", "TOP", "XAU", "BMD", "KRW", "KHR", "SDG", "ILS", "CLF", "HNL", "UZS", "ILA", "VND", "SEK", "ETB", "NOK", "IEP", "EGP", "PHP", "AUD", "CZX", "GNF", "JPY", "TJS", "LAK", "RSD", "IDR", "MWK", "CVE", "CNH", "MNT", "INX", "CAD", "CZK", "ANG", "DEM", "QAR", "CUP", "BGN", "AED", "ISX", "AZN", "MRO", "CAX", "JOD", "VUV", "EUR", "NIO", "HRK", "JMD", "XCP", "DKK", "MXV", "UGX", "LTL", "CDF", "WST", "LRD", "CLP", "XPT", "LYD", "NGN", "THB", "PAB", "OMR", "XCU", "HKD", "MMK", "TMT", "SBD", "AMD", "ZMW", "KYD", "SZL", "ZAC", "AWG", "PLN", "CYP", "HUF", "HRX", "XAG", "ARS", "IRR", "TRY", "SAR", "SLL", "XOF", "SYP", "UYU", "SRD", "RUB", "KES", "PLX", "PGK", "FRF", "GYD", "STD", "GMD", "GHS", "LKR", "KPW", "NAD", "MYX", "BIF", "UAH", "MUR", "SCR", "XPF", "VEF", "DKX", "XAF", "NZD", "MZN", "INR", "TND", "ISK", "HUX", "FKP", "CHF", "GEL", "MOP", "SIT", "KMF", "ZWL", "BAM", "AOA", "CNY", "TTD", "BRX", "HTG"];

vectorWatch.on('options', function(event, response) {
    // dynamic options for a specific setting name was requested
    logger.info('on options');
    var settings = event.getUserSettings().settings;
    var searchTerm = event.getSearchTerm();

    switch(event.req.body.settingName) {
        case 'From':
        case 'To':
            for (var i=0;i<currencies.length;i++) {
                if (currencies[i].indexOf(searchTerm.toUpperCase()) === 0) {
                    response.addOption(currencies[i]);
                }
            }
            response.send();
            break;
    }

    return response;
});
```

Now that we have the configuration steps working, let's think about what happens when one subscribes to this stream.

In the "Building a stream with an as you type field" tutorial we were calling an API based on the selected country that would return the country's currency. In a similar fashion, we will now call an API with the "From" and "To" parameters that will return the exchange rate.

In this tutorial we chose to use an [open API from Yahoo](https://developer.yahoo.com/yql/console/?q=show%20tables&env=store://datatables.org/alltableswithkeys#h=select+*+from+yahoo.finance.xchange+where+pair+in+(%22EURUSD%22%2C%22GBPUSD%22)).

First, we'll write a function that will get the rate from the above API using Promises:

```js
function getRate(from, to) {
    return new Promise(function (resolve, reject) {
        var url = "https://query.yahooapis.com/v1/public/yql?q=select%20*%20from%20yahoo.finance.xchange%20where%20pair%20in%20(%22"+encodeURIComponent(from)+encodeURIComponent(to)+"%22)&format=json&diagnostics=true&env=store%3A%2F%2Fdatatables.org%2Falltableswithkeys&callback=";

        request(url, function (error, httpResponse, body) {
            if (error) {
                reject('REST call error: ' + error.message + ' for ' + url);
                return;
            }

            if (httpResponse && httpResponse.statusCode != 200) {
                reject('REST call error: ' + httpResponse.statusCode + ' for ' + url);
                return;
            }

            try {
                body = JSON.parse(body);
                resolve(body);
            } catch(err) {
                reject('Malformed JSON response from ' + url + ': ' + err.message);
            }

        });
    });
}
```

Then we have a formatting function based on the format that the user have chosen:

```js
function getStreamText(settings, rate) {
    if (settings['Format'].name === 'Value') {
        return rate;
    } else {
        return settings['From'].name  + " = " + rate + " " + settings['To'].name;
    }
}
```

And next we link them together during the "subscribe" event:

```js
vectorWatch.on('subscribe', function(event, response) {
    // your stream was added to a watch face
    var streamText;
    var settings = event.getUserSettings().settings;

    try {
        getRate(settings['From'].name, settings['To'].name).then(function(body) {
            var streamText = getStreamText(settings, body.query.results.rate.Rate);
            response.setValue(streamText);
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
```

At this point everything should work just fine, and you should be able to test the stream in the emulator or right on your phone & watch assuming that you published it privately.

The only thing missing is a way to make sure that the stream updates and users don't get stuck with the same value on their wrist forever.

To do this, we'll use a scheduler that will call the Yahoo API every hour for all currency combos that users are subscribed to, then pushing these updates to the end-users:

```js
function pushUpdates() {
    storageProvider.getAllUserSettingsAsync().then(function(records) {
        records.forEach(function(record) {
            var settings = record.userSettings;
            try {
                getRate(settings['From'].name, settings['To'].name).then(function(body) {
                    var streamText = getStreamText(settings, body.query.results.rate.Rate);
                    vectorWatch.pushStreamValue(record.channelLabel, streamText);
                }).catch(function(e) {
                    logger.error(e);
                });
            } catch(err) {
                logger.error('on push - malformed user setting: ' + err.message);
            }
        });
    });
}

function scheduleJob() {
    var scheduleRule = new Schedule.RecurrenceRule();
    scheduleRule.minute = [0]; // will execute once every hour
    Schedule.scheduleJob(scheduleRule, pushUpdates);
}

vectorWatch.createServer(scheduleJob);
```

At this point we are all set, and the stream should work as expected.

You can find the final code for this sample in the [exchange.js](https://github.com/VectorWatch/Developer-Platform/blob/master/streams/exchange.js) file in this repository.