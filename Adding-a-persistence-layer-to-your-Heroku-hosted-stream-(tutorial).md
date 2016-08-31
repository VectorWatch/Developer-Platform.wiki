### Prerequisites

* You must have a working stream hosted on Heroku, with in-memory storage. The [Building a third party stream using Heorku](https://github.com/VectorWatch/Developer-Platform/wiki/Building-a-third-party-stream-using-Heorku-(tutorial)) tutorial shows you how to do this.
* Download and install mysql -- [http://dev.mysql.com/downloads/mysql/](http://dev.mysql.com/downloads/mysql/)

### Updating the environment variables

Go to [https://dashboard.heroku.com/](https://dashboard.heroku.com/) and select your app, settings tab and click on Reveal Config Vars. You will have to manually update the following variable and value:

```
STORAGE mysql
```

### Setting up a MySQL instance

The next step involves configuring the storage(a mysql server). For this we will use ClearDB, a heroku add-on. First, we need to add this from the terminal to our current project.

```
heroku addons:create cleardb:ignite
```

Please note that to add the MySQL add-on, you will need to enter some credit-card information with Heroku. You should not be charged for using it though.

After this we need to run the dump.sql file for the newly created database. In order to do this, first we need to find out the database credentials with `heroku config | grep CLEARDB_DATABASE_URL`. The response should be something like `CLEARDB_DATABASE_URL: mysql://b3319d3c66xxxx:e89dxxxx@us-cdbr-iron-east-04.cleardb.net/heroku_6b696e5416fxxxx?reconnect=true`. From this response, we can now get the viable information to connect to the MySQL server and run the dump file. We need the following: 
* {{db_name}} - heroku_6b696e5416fxxxx
* {{db_host}} - us-cdbr-iron-east-04.cleardb.net
* {{db_user}} - b3319d3c66xxxx
* {{db_pass}} - e89dxxxx

Then, we copy these into the mysql command that will run the dump sql. 

```
mysql --host={{db_host}} --user={{db_user}} --password={{db_pass}} --reconnect {{db_name}} < dump.sql
```

In this particular case the command will be `mysql --host=us-cdbr-iron-east-04.cleardb.net --user=b3319d3c66xxxx --password=e89dxxxx --reconnect heroku_6b696e5416fxxxx < dump.sql`.

Then we need to store the credentials from above in some environment variables, so that the module is aware of them. Go back to heroku dashboard and add the following environment variables from `Settings->Config variables tab`. 

```
VECTOR_DB {{db_name}}
VECTOR_DB_HOST {{db_host}}
VECTOR_DB_USER {{db_user}}
VECTOR_DB_PASS {{db_pass}}
VECTOR_DB_CONN_LIMIT 10
```

With this command you are also setting the maximum number of connections, which, for a free plan on ClearDB is 10.

You should be all set at this point, where if the Herokup application restarts, it will not loose the reference to the customers that already subscribed to your stream. 