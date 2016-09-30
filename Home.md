# Welcome to the Vector Watch Developer Platform portal!

Before getting started with how to build custom watch faces, streams and applications on our platform, let's first talk about the overall architecture the the high level components of our platform.

The Vector Watch is a smart watch that is always connected to the user's phone using Bluetooth Low Energy. While this protocol is very power-efficient, you should know that the connection speed is relatively slow. As an example, installing a new watch face that has a custom background image, will take about 3 minutes to get to the watch.

The user's phone is then connected to the Vector Cloud using either 4G ora WiFi connection.

On the cloud site, the Vector Cloud then talks to the Developer Cloud. This is where your code is usually hosted.

The Developer Cloud consists of a set of Docker containers where your code will actually run. 

![](https://raw.githubusercontent.com/VectorWatch/Developer-Platform/master/assets/platform.png)

## Watch Faces
In this section we will explain what makes a watch face, and give a high level overview of how one would go about building one.

See our [in-depth documentation of the Watch Face Builder](https://github.com/VectorWatch/Developer-Platform/wiki/Watch-Face-Builder)
 for more information.

See http://developer.vectorwatch.com/platform/ to start building your own watch faces.

## Streams

A stream is a piece of information that lives on one or more watch faces. The data that is being displayed on a stream can come from the watch (ex: steps), the phone (ex: events), or from the cloud (ex: weather).

Third party developers can develop cloud streams that usually connect to a 3rd party service (ex: Weather) to display data that is relevant to the current user.

**A stream might require authentication.**

Example: Facebook.
When setting up a stream, you can provide a oAuth URL that will be prompted when the user downloads the stream on their phone. Once authenticated, an oAuth token will be generated and passed on to the Developer Cloud with every call.

**A stream might require some configuration options.**

Example: Weather.
When a user is adding the stream to a watch face, they might be prompted with some configuration options. For example, the Weather stream asks for a city (as a text field), while the Date stream will ask for a date format (as a grid).

**A stream might need to update on a regular basis**

Example: Facebook, Weather.
Once a user added the Weather stream to their watch face, they expect it to update on a regular basis with the most recent information. There are two type of updates: scheduled and event-based.

The weather stream will update every 30 minutes. This means that in the Developer Cloud the developer can write code that, every 30 minutes, will wake up the script, make the required API calls to the 3rd party weather service they might use, and send weather stream updates to all the users that are "listening". 

The Facebook stream can update based on an event. This means that in the Developer Cloud one can implement an endpoint that can be called by the Facebook cloud whenever an event occurs. For example, you might register to get updates when you get new likes on one of your posts.

**Other resources** 

* [Using icons with streams](https://github.com/VectorWatch/Developer-Platform/wiki/Using-icons-with-streams)
* [Existing streams and their types](https://github.com/VectorWatch/Developer-Platform/wiki/Existing-streams-&-their-types)

## Watch Apps

In this section we will explain what makes a watch app, and give a high level overview of how one would go about building one.

Already working on a stream? See our [API reference](https://github.com/VectorWatch/Developer-Platform/wiki/Streams-API-Reference). 

Next - [Let's build our first stream](https://github.com/VectorWatch/Developer-Platform/wiki/Getting-Started-with-Vector-Watch-Streams)!