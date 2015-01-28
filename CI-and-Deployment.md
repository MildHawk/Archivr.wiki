# Heroku

Archivr currently deploys to Heroku.

* Development - local
* [Production](archivr-dev.herokuapp.com) - Heroku

The app is managed under Andrew Smith's account.

# Travis CI

`Archivr` uses Travis CI for its continuous integration. All pull requests are run with `npm test`, which in turn triggers `gulp test`, which checks `lint`, `karma`, and `mocha` tasks. If any of them fail, the build errors out or fails.

Travis will automatically deploy the `develop` branch to `archivr-dev` app on Heroku after a successful build. It is effectively our gatekeeper to pushing good, clean code to the web.

Test results are reported on Travis CI. Useful to check progress of your build or why it's not passing.

* [Latest build](https://travis-ci.org/MildHawk/Archivr)
* [All builds](https://travis-ci.org/MildHawk/Archivr/builds)

Travis builds everything pushed to it. This can pollute the history on pull requests where there are lots of commits, and take longer to check your PR build. To work around this, add `[skip ci]` somewhere in the commit message. Make sure you are building the last commit of your PR, though! More info [here](http://docs.travis-ci.com/user/how-to-skip-a-build/).

There is no current "production" app on Heroku. It will be created at a later time.