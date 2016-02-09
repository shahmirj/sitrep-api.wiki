You can run the APP inside docker. This will ensure all the dependencies are set up correctly before running the app.

## Building a local version

To run the docker app you need to first build it, so inside your root repository you can run:

```
$ docker build -t sitrep-api .
```

Once you have built you can now run the container locally by running

## Running the API

```
$ docker run -p 80:8000 -e "APPLICATION_ENV=development" -v $(pwd):/repo --rm -ti sitrep-api
```

You should get something like

``` 
* Starting database mongodb                               [ OK ] 
[2016-02-09 00:49:36 +0000] [43] [INFO] Starting gunicorn 19.3.0
[2016-02-09 00:49:36 +0000] [43] [INFO] Listening at: http://0.0.0.0:8000 (43)
[2016-02-09 00:49:36 +0000] [43] [INFO] Using worker: sync
[2016-02-09 00:49:36 +0000] [48] [INFO] Booting worker with pid: 48
Environment set to development.
```

You can always run it in the background using `-d` or the following command

```
$ docker run -p 80:8000 -e "APPLICATION_ENV=development" -v $(pwd):/repo -d -ti sitrep-api
```

The API should now be accessible using `IP=$(docker-machine ip docky)` and hitting `curl $IP`
