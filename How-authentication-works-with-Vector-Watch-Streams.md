Streams have the ability to display private information for a given user.

Here are a few examples:
* The Facebook stream can show how many likes and comments you got on your latest post
* The Google Analytics stream can show you how many users you have on your website right now

In order to show this information, Vector needs the user's permission.

There is an open authentication protocol that we support in order to make this work. It is called oAuth 2.0. You can read more about it here: https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2

Once the users authenticates and gives Vector access to their private information, some REST APIs need to be provided that will expose that particular information.

Taking the Facebook example above, once the user authenticates with their Facebook account, there needs to be some kind of API from Facebook that, with that authentication token, will return the number of likes and comments on the latest post. That information can be queried once an hour or so, and send to the user's Vector Watch.

If you plan to create Streams that expose this type of information, please first make sure that the platform that has that information supports oAuth 2.0 as an authentication method, and that it exposes that information through REST APIs.