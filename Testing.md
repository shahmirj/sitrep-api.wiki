To test simply run a docker instance in bash mode and start up `mongodb`

```
$ docker run -v $(pwd):/repo --rm -ti sitrep-api bash
```

You should now be inside the docker machine you need to ensure the database is running

```
root@XXX:/repo# service mongodb start
 * Starting database mongodb        [ OK ]
```

And now you should be able to run `make test`.

```
root@XXX:/repo# service mongodb start
 * Starting database mongodb        [ OK ]
root@XXX: /repo# make test
root@10f4d04efefd:/repo# make test
Environment set to testing.
Connecting to 'mongodb://127.0.0.1:27017/sitrep_testing'.
.......
----------------------------------------------------------------------
Ran 7 tests in 0.066s

OK
```