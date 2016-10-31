In this tutorial we will create a stream that updates from an RSS feed using IFTTT, and without writing one line of code.

Some streams that were built this way are:

* The BMW Blog stream
* The Techcrunch stream

If you do not know what IFTTT is, please go ahead and learn on [The IFTTT website](http://ifttt.com/)

The code in this tutorial is based on the [Building a stream that updates on event tutorial](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-that-updates-on-event-using-3rd-party-services-(tutorial)), so please make sure you go over that sample before continuing with this one.

Actually - the stream code that we will use is identical to the tutorial above.

So - once you have created your stream, you now have a URL that, when called, will push the "msg" url parameter to all the users that are subscribed to that particular stream:

https:// endpoint.vector.watch/VectorCloud/rest/v1/stream/**12345678901234567890**/webhook?msg=Webhook

(please remember to change the stream UUID with yours)

Next, we'll move on the IFTTT side, and create a new receipt. The trigger will be a RSS feed (new item), and the action will be a Maker HTTP request to the URL above.

We have actually created the receipt for you to use here:
[https://ifttt.com/recipes/481679-new-rss-item-to-vector-watch-stream](https://ifttt.com/recipes/481679-new-rss-item-to-vector-watch-stream)

Please remember to update the RSS feed source, as well as the stream UUID (see above).

And that's about it! You can now add a nice icon and publish your stream. It should work like a charm.

Each time a new item will be published in the RSS feed, the recipe will trigger, the HTTP request will be executed to our webhook that will then broadcast the title of the RSS feed item to all users that are subscribed.

Enjoy! 