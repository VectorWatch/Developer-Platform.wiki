### Why host a stream on Heroku (or a similar platform)

When developing new streams using our in-browser interface, you might run into some limitations where for example you cannot make certain HTTP requests due to HTTP access control (CORS) limitations. In this case, the HTTP requests that you might make to reach other services will not pass through when made from your browser, but should work just fine when made from a server-based node.js environment.

Another reason why you might want to host your own streams is if you don't want to share on our servers some secret authentication keys, or when you need more flexibility than what our hosting service provides.

### Prerequisite

* Download and install git -- [https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* Download and install node -- [https://nodejs.org/en/](https://nodejs.org/en/)
* Create an account on Heroku (https://signup.heroku.com/)
* Download, install and login with heroku toolbelt -- [https://toolbelt.heroku.com/](https://toolbelt.heroku.com/)

### Steps

Now let's create a new repository that contains all the required files. 
```shell
mkdir hello-heroku
cd hello-heroku
git init
```

Next, download our hello-heroku sample from github: [https://github.com/VectorWatch/hello-heroku/archive/master.zip](https://github.com/VectorWatch/hello-heroku/archive/master.zip), and copy the `index.js`, `package.js` and `dump.sql` files in the folder you've just created.

```
git add .
git commit -m "Initial commit"
```

Now let's check that everything works fine and that you have the necessary requirements. First of all let's install the node requirements and run the code. 

```
npm install
npm start
```

This should just print to your console that it started running `index.js`. If this fails, please check that you have node and npm both installed. 

After this, we'll move to Heroku and deploy this application on one of their servers. In order to achieve this, let's create a new app on Heroku.

```
heroku create vector-hello-world
```

!Please note that Heroku app names are unique, so you'll have to give it a unique name.

Then, we'll push the changes to this newly created app and we'll make sure it runs on 1 dyno, the free option.  

```
git push heroku master
heroku ps:scale web=1
```

Let's now edit the stream created in the Vector platform. If you didn't create a new stream yet, you should do this first by visiting [https://developers.vectorwatch.com/platform/](https://developer.vectorwatch.com/platform/).

Once you've done that, we should set the newly created heroku app’s URL to your stream. For this, go to the stream’s settings tab and check the specific checkbox that allows you to set the stream URL. We now need the newly created created Heroku app’s link. To get this you may either type `heroku open` in your console, or get it from the Heroku console, where you have all your apps. The link should be something like [https://vector-hello-world.herokuapp.com/](https://vector-hello-world.herokuapp.com/), depending on your app's name. Paste that URL into the stream settings and then save the stream.

Next, we will need to set up the stream's environment variables. Go to [https://dashboard.heroku.com/](https://dashboard.heroku.com/) to the newly created app, settings tab, and click on Reveal Config Vars. You will have to manually add the following variables and values for them:

```
CONTENT_P_VERSION 4
PORT 80
PUSH_URL http://endpoint.vector.watch/VectorCloud/rest/v1/stream/push
STORAGE memory
STREAM_NAME {{name}}
STREAM_UUID {{uuid}}
USER_EMAIL {{user_emal}}
VECTOR_TOKEN {{token}}
VERSION {{version}}
SCHEDULE_EXPRESSION {{expression}}
```

As you can see, above there are some variables that you will have to set from the new created stream: 

* {{name}} - this is the newly created stream name. Please update this every time you change the stream name.
* {{uuid}} - the newly created stream uuid. You can find this in the link of your stream(check image below)
* {{user_email}} - your email
* {{token}} - the stream token. This is available in the current stream settings as a readonly field.
* {{version}} - the stream version. You can find this in the link of your stream(check image below)
* {{expression}} - the node schedule expression. Use `*/5 * * * *` in this example to update the stream every 5 minutes. For more information please check [node-schedule](https://github.com/node-schedule/node-schedule) documentation.

![](http://i132.photobucket.com/albums/q9/radumvlad/13493356_10154555854504341_816735220_o.jpeg)

You can now publish your stream as a private one and test it by downloading and installing it on a face. For a better debug, you can also check the logs for the newly created Heroku app. This is achieved by tapping on More and View Logs, in the Heroku current app’s dashboard.

At this point, your stream should work just fine with one limitation. If you build it in a way that it sends push updates to your customers on webhook or regularly, since the storage method used here is "memory", when the heroku app will restart all the subscribed users to your stream will be deleted. As a result, push updates will not reach old subscribers any more.

To add a persistence layer to your stream, you will need to use a persistent storage system - like a database. See this next tutorial on how to achieve this: [Adding a persistence layer to your Heroku-hosted stream (tutorial)](Adding-a-persistence-layer-to-your-Heroku-hosted-stream-(tutorial))