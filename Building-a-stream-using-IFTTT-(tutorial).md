In this tutorial we will create a stream that updates from an RSS feed using IFTTT.

Some streams that were built this way are:

* The BMW Blog stream
* The Techcrunch stream

If you do not know what IFTTT is, please go ahead and learn on [The IFTTT website](http://ifttt.com/)

The code in this tutorial is based on the [Building a stream that updates on event tutorial](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-stream-that-updates-on-event-using-3rd-party-services-(tutorial)), so please make sure you go over that sample before continuing with this one.

Actually - the stream code that we will use is identical to the tutorial above.

So - once you have created your stream, you now have a URL that, when called, will push the "msg" url parameter to all the users that are subscribed to that particular stream:

https:// endpoint.vector.watch/VectorCloud/rest/v1/stream/12345678901234567890/webhook?msg=Webhook

(please remember to change the stream UUID with yours)

Next, we'll move on the IFTTT side, and create a new receipt. The trigger will be a RSS feed