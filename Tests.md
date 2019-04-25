## Development Best Practices

When running day-to-day, you should peg yourself to the current release. You can do this with...


```
$ engine update
```

This will install the latest release. Be sure to run `engine test` after to make sure we didn't break anything!

If you are trying to do some development against engine, check out a branch and commit yout work there. Engine's command should all still work. Once done, commit, get these built into a new release, and then `engine upgrade` to get back to the mainline release. 

## Running Tests

https://travis-ci.org/superterran/engine

### Local Usage

Trigger all tests...

```
$ bin/tests
```

To call indiviual tests within the tool...

```
$ bin/tests 000-testname
```

or just call it directly from the engine root

```
$ etc/tests/000-testname.sh
```

