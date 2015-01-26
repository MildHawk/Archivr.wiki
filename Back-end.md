The backend uses this technologies: 
* Express
* Nightmare --> Useful library to automate tasks in the browser. We use it to take screenshots
* Bcrypt --> We use it to hash passwords before storing them in the database
* Passport --> 

It exposes the following API endpoints to communicate data between client and server:
* api/user
  * GET
  * POST

*api/user/:username
  *GET
  *PUT
  *DELETE

*api/user/:username/screenshot/
  *GET
  *POST

*api/user/:username/screenshot/:id
  *GET
  *PUT
  *DELETE