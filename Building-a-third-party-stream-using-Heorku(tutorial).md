### Prerequisite

* Download and install git -- [https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* Download and install node -- [https://nodejs.org/en/](https://nodejs.org/en/)
* Create an account on Heroku (https://signup.heroku.com/)
* Download, install and login with heroku toolbelt -- [https://toolbelt.heroku.com/](https://toolbelt.heroku.com/)


### Steps

Now let's create a new repository that contains all the required files. 
```
mkdir hello-heroku
cd hello-heroku
git init
```

Now just create 2 files, `index.js` and `package.js` with the contents from [https://github.com/VectorWatch/hello-heroku](https://github.com/VectorWatch/hello-heroku). You can also use any other script from our tutorials([https://github.com/VectorWatch/Developer-Platform/tree/master/streams](https://github.com/VectorWatch/Developer-Platform/tree/master/streams)) instead of index.js. Let's now commit these initial changes:

```
git add .
git commit -m "Initial commit"
```

Please note that if you used another file from our tutorials, you may want to add some code to keep your server up and running at every time. Because Heroku would kill your instance if there is no incoming connection, we added a custom rule to our scheduler that will trigger a request for our instance, every 30 minutes.

```
function keepAlive() {
    //A request to Vector server on the webhook endpoint will trigger an outside request for the current application
    var url = 'https://endpoint.vector.watch/VectorCloud/rest/v1/stream/'+process.env.STREAM_UUID+'/webhook';
    request(url);
}

function scheduleJob() {
    // Custom rule in order to keep the heroku server alive.
    var scheduleRuleHeroku = new Schedule.RecurrenceRule();
    scheduleRuleHeroku.minute = [0,30];
    Schedule.scheduleJob(scheduleRuleHeroku, keepAlive);
}

vectorWatch.createServer(scheduleJob);
```

Alternatively, you can **fork** and **clone** our hello-heroku repository on Github from [https://github.com/VectorWatch/hello-heroku](https://github.com/VectorWatch/hello-heroku).

Now let's check that everything works fine and that you have the necessary requirements. First of all let's install the node requirements and run the code. 
```
cd hello-heroku
npm install
npm start
```
This should just print to your console that it started running `index.js`. If this fails, please check that you have node and npm both installed. 

After this, we'll move to Heroku and deploy this application into one of their servers. In order to achieve this, let's create a new app on Heroku.
```
heroku create vector-hello-world
```
Please note that Heroku app names are unique, so you'll have to give it a unique name.

Then, we'll push the changes to this newly created app and we'll make sure it runs on 1 dyno, the free option.  

```
git push heroku master
heroku ps:scale web=1
```

Let's now edit the stream created in the Vector platform. If you didn't create a new stream yet, you should do this first. After that, we should set the newly created app’s URL to your stream. For this, go to the stream’s settings tab and check the specific checkbox that allows you to set the stream URL. We now need the newly created created Heroku app’s link. To get this you may either type `heroku open` in your console, or get it from the Heroku console, where you have all your apps. The link should be something like [https://vector-hello-world.herokuapp.com/](https://vector-hello-world.herokuapp.com/), depending on your app's name. Paste that URL into the stream settings and then save the stream.


After this we need to set up the stream's environment variables. Go to [https://dashboard.heroku.com/](https://dashboard.heroku.com/) to the newly created app, settings tab and click on Reveal Config Vars. You will have to manually add the following variables and values for them:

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
```

As you can see, above there are some variables that you will have to set from the new created stream: 

* {{name}} - this is the newly created stream name. Please update this every time you change the stream name.
* {{uuid}} - the newly created stream uuid. You can find this in the link of your stream(check image below)
* {{user_email}} - your email
* {{token}} - the stream token. This is available in the current stream settings as a readonly field.
* {{version}} - the stream version. You can find this in the link of your stream(check image below)

![](http://i132.photobucket.com/albums/q9/radumvlad/13493356_10154555854504341_816735220_o.jpeg)

You can now publish your stream as a private one and test it by downloading and installing it on a face. For a better debug, you can also check the logs for the newly created Heroku app. This is achieved by tapping on More and View Logs, in the Heroku current app’s dashboard.
