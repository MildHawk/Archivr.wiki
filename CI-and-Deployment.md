# Heroku

Archivr currently deploys to Heroku.

* **[Development](archivr-dev.herokuapp.com)**
* Deployment (TODO: to be created)

The app is managed under Andrew Smith's account.

# Travis CI

`Archivr` uses Travis CI for its continuous integration. All pull requests are run with `npm test`, which in turn triggers `gulp test`, which checks `lint`, `karma`, and `mocha` tasks. If any of them fail, the build errors out or fails.

Travis will automatically deploy the `develop` branch to `archivr-dev` app on Heroku after a successful build. It is effectively our gatekeeper to pushing good, clean code to the web.

Test results are reported on Travis CI. Useful to check progress of your build or why it's not passing.

* [Latest build](https://travis-ci.org/MildHawk/Archivr)
* [All builds](https://travis-ci.org/MildHawk/Archivr/builds)

Travis does not build every push, only the pull requests. This option was chosen to reduce load. It can be changed later if necessary.

There is no current "production" app on Heroku. It will be created at a later time.