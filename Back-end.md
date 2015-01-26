The backend uses this technologies: 
* Express
* Nightmare --> Useful library to automate tasks in the browser. We use it to take screenshots
* Bcrypt --> We use it to hash passwords before storing them in the database
* Passport --> 

It exposes the following API endpoints to communicate data between client and server:
* api/user
  * GET
  * POST

* api/user/:username
  * GET
  * PUT
  * DELETE

* api/user/:username/screenshot/
  * GET
  * POST

* api/user/:username/screenshot/:id
  * GET
  * PUT
  * DELETE


# Configuration and accessing environment variables.

Some environment variables, such as API keys, will either be sourced from a file `local.env.json` or from the Heroku deployment environment. They will be kept in sync.

Configuration variables can be accessed like so:

```
var config = require('/server/config/environment');

// Returns config object with variables set on it. E.g.
console.log(config.PORT);
```

The `config` module pulls from the environment variables AS WELL AS some configuration files (`production.js`, `development.js`, and `test.js`) in the `environment` folder. First look at the `production.js`, `development.js`, or `test.js` files in that folder to see if the variable you want is there, otherwise inspect `index.js` for defaults. 

The `local.env.json` file is *not tracked* by GitHub for security. Go to the project Dropbox to download it. You will need this file if you want to run a local deployment.