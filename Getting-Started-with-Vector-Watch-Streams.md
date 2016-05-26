Please make sure you read [this section](https://github.com/VectorWatch/Developer-Platform/wiki#streams) before moving forward.

We'll start exploring the Vector Watch platform by creating a very basic stream that will display a "Hello World" message on your watch.

A few things you should know about our cloud streams:

* All are being hosed in docker containers in the Developer Cloud hosted by us
* The streams are being developed using Node.JS
* While developing streams, we provide a fully functional IDE that will run in your browser. The Node.JS code will run in your browser while developing it
* When ready to be deployed, you can publish your stream. This will undergo an approval process before landing in one of the docker containers.

## Let's build our first stream!

To create your first stream, please head over to http://developer.vectorwatch.com/platform/, log-in with your Vector Watch account, select "Streams" and choose "Create New".

Next, Specify a name and a description for your stream. Let's call it "Hello World".

In the newly created stream, copy and paste the contents of the hello world stream from here:  https://github.com/VectorWatch/Developer-Platform/blob/master/streams/hello-world.js

Now simply save the stream, and make sure that it is running (i.e. the Run button on top is red). Next - let's test this stream.

## Testing your stream using our emulator

On the right side of the code editor you might have noticed a watch and a few buttons that correspond to some user-initiated actions.

**Adding a stream to a watch face**

The first one will trigger the "Add stream to a watch face" workflow. This will basically emulate what happens on the phone as a user will add your stream to one if their watch faces.

First - the "config" event will be triggered in your code. Here is where you will be able to show a list of configuration options. For example - if this were a weather stream, you would ask for a city. But for now, that callback does not really do anything, so the user will have nothing to configure.

Next, the "subscribe" event will be triggered. This is to notify you that someone has just added your stream to a watch face, and gives you the opportunity to return a specific text to be displayed as the stream value. In our case, we will simply return a "Hello World!" text that will then be displayed on the watch.

You should now notice that the "Hello World!" text is showing on the emulated watch in your browser.

**Removing streams from a watch face**

The second action that you can emulate is removing the stream from a watch face. As this happens, the "unsubscribe" event will be triggered, letting you take specific actions. 

## Testing your stream on your own watch

If you own a Vector Watch and assuming that you are connected with the same account on the Vector Watch app on your phone, you can simply go in the Vector App's store under "streams", where you should be able to see your newly created stream.

Simply download it, then go back in the watch maker and add it on to one of your watch faces. Just like with the emulator, the above events will be called and "Hello World!" should show up on your watch.

##Debugging streams

You might have noticed that at the top of the sample code there is a "debugger;" line. This will be used to trigger the browser debugger.

Simply open the Development Tools on your browser and hit the "Run" button at the top of the code editor. At this point your code will stop at the "debugger" line. You can now scroll down in the Developer Tools source view and add breakpoints next to all the `vectorWatch.logger.info()` lines and continue with the execution of the script.

Please note that we are using `vectorWatch.logger.info()` instead of `console.log()` as when this will run in a docker, all the logging will be saved and available for you at a later stage for production debugging purposes. The logger we use has multiple levels, so besides of `vectorWatch.logger.info()` you can also use `vectorWatch.logger.error()`.

At this point when you will be adding the stream to a watch face (in the emulator or on your phone), the code will break and you can start debugging it.

Next up - [let's build a stream that requires configuration options](https://github.com/VectorWatch/Developer-Platform/wiki/Building-configurable-streams-(tutorial)).