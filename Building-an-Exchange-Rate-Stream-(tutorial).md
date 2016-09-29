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