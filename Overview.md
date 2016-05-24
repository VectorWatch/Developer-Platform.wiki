# Welcome to the Vector Watch Developer Platform portal!

Before getting started with how to build custom watch faces, streams and applications on our platform, let's first talk about the overall architecture the the high level components of our platform.

The Vector Watch is a smart watch that is always connected to the user's phone using Bluetooth Low Energy. While this protocol is very power-efficient, you should know that the connection speed is relatively slow. As an example, installing a new watch face that has a custom background image, will take about 3 minutes to get to the watch.

The user's phone is then connected to the Vector Cloud using either 4G ora WiFi connection.

On the cloud site, the Vector Cloud then talks to the Developer Cloud. This is where your code is usually hosted.

## Watch Faces
In this section we will explain what makes a watch face, and give a high level overview of how one would go about building one.

## Streams
In this section we will explain what makes a stream, and give a high level overview of how one would go about building one.

**Stream data sources.**
Some are on the watch (ex: steps), some are on the phone (ex: events), some are in the cloud (ex: weather)

**A stream might require authentication.**
Example: Facebook.
When setting up a stream, you can provide a oAuth URL that will be prompted when the user downloads the stream on their phone. Once authenticated, an oAuth token will be generated and passed on to the Developer Cloud with every call.

**A stream might require some configuration options.**
Example: Weather.
When a user is adding the stream to a watch face, they might be prompted with some configuration options. For example, the Weather stream asks for a city (as a text field), while the Date stream will ask for a date format (as a grid).

**A stream might need to update on a regular basis**
Example: Facebook, Weather.
Once a user added the Weather stream to their watch face, they expect it to update on a regular basis with the most recent information.

## Watch Apps