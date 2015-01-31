# Heroku

Archivr currently deploys to Heroku.

* Development - local
* [Production](archivr-dev.herokuapp.com) - Heroku

The app is managed under Andrew Smith's account.

# Travis CI

`Archivr` uses Travis CI for its continuous integration. All pull requests are run with `npm test`, which in turn triggers `gulp test`, which checks `lint`, `karma`, and `mocha` tasks. If any of them fail, the build errors out or fails.

The [Travis account](https://travis-ci.org/MildHawk/Archivr) is managed by Andrew Smith.

## Travis and Heroku

Travis will automatically deploy the `develop` branch to `archivr-dev` app on Heroku after a successful build. It is effectively our gatekeeper to pushing good, clean code to the web.

Test results are reported on Travis CI. Useful to check progress of your build or why it's not passing.

* [Latest build](https://travis-ci.org/MildHawk/Archivr)
* [All builds](https://travis-ci.org/MildHawk/Archivr/builds)

## Travis and Mocha

Usually Travis will provide helpful error messages. However, if it crashes in the `mocha` tests, there will be no message. This is due to a workaround used to force `gulp` to exit after running the tests. In order to debug mocha tests, go into the `gulpfile.js` and read the notes on the task `gulp mocha`.

## Travis and environment variables

Environment variables are added to Travis to support necessary testing. These variables are entered manually through the [settings on the Travis page](http://docs.travis-ci.com/user/environment-variables/#Using-Settings). Keep these up-to-date, as the server will need these to run properly in the test environment.