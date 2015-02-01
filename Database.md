The database is implemented with Mongoose. 

It has the following collections: 
* User
* Screenshot

### User collection
The user collection has the following key-value pairs:
* _username_(String, required)
* _password_(String, required) --> Hashed password with bcrypt
* _images_(Array) --> Array of screenshots ids that belong to that user. Ex: [23,43,12,4]
* _galleries_(Array) --> Array of objects where the key is the name of the gallery and the value is an array of screenshot ids that belong to that gallery. Ex [{TravelPictures: [1,2,3]}, {OtherGallery: [10,21]}]
* _createdAt_(Date)

### Screenshot collection
The screenshot collection has the following key-value pairs:
* _url_(String, required) --> Ex: "http://www.google.com"
* _originalImage_(String, required) --> Url of screenshot image without the notes. 
Ex: http://res.cloudinary.com/detd3ybi4/image/upload/v1422570180/bwiwsfpoldbdes5ruw5x.png
* _annotatedImage_(String, required) --> Url of notes image made above the screenshot without the original screenshot as the background. 
* _user_id_(ObjectId, required) --> Id of user that took the screenshot
* _visits_(Number) --> Number of visits to that screenshot
* _access_(String) --> Only possible values are public or private
* _createdAt_(Date)

The images are stored on Cloudinary

# Database Seeding

The database is seeding for development environments. Seed data is stored in `server/config/seed.js`. Currently, it loads 2 sample users and 15 sample screenshots. The screenshots reference extant Cloudinary files.

Seeding the database is called from `express.js`. 

Configuration for which environments will use seeding can be set in the `/server/config/environment` files. Done by setting `seedDB` property to equal `true`.