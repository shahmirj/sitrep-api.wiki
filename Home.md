Sitrep API is the backend that provides the API layer for the sitrep stack. The API is rest based and runs on Heroku.

# Getting started
Please follow the instructions to get sitrep API working on your machine. The instructions were built using MAC OSX but they should be straightforward to port in other areas.

##Setting up the development environment
We use `heroku` for running the app using `gunicorn` and docker to store our services. _Note the instructions below are for MAC OSX_.

### Required software

```
$ brew install heroku python docker docker-machine
$ pip install -r requirements.txt
```

### Database Requirements
We use docker to make life easier but if you have a dedicated or an existing mongo database running you can skip the following step.

```
$ docker run --name sitrep-mongo -p 27017:27017 -d mongo
```

You can check the connection from your host by running

```
$ mongo $(docker-machine ip docky):27017
2:01:54 shahmirj@angelking sitrep-api: mongo $(docker-machine ip docky)
MongoDB shell version: 3.2.0
connecting to: X.X.X.X/test
> 
```

### Local `.env`
You need to create this file to ensure that your `heroku local` container runs using the local environment variables. Touch a `.env` file in your root checked out directory and it should have the following content.

```conf
APPLICATION_ENV=development
PYTHONUNBUFFERED=TRUE
MONGOLAB_URI="mongodb://X.X.X.X/sitrep_testing"
```

##Running sitrep in development environment

To get started it should be as simple as running

```
$ heroku local                                                                                                                              feature-mongo-migration ? 
forego | starting web.1 on port 5000
web.1  | [2016-02-07 02:05:25 +0000] [67221] [INFO] Starting gunicorn 19.3.0
web.1  | [2016-02-07 02:05:25 +0000] [67221] [INFO] Listening at: http://0.0.0.0:5000 (67221)
web.1  | [2016-02-07 02:05:25 +0000] [67221] [INFO] Using worker: sync
web.1  | [2016-02-07 02:05:25 +0000] [67224] [INFO] Booting worker with pid: 67224
web.1  | Enviornment set to development.
```

And then you can view the website at `http://0.0.0.0:5000`