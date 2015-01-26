Explain database architecture here.

The database is implemented with Mongoose. 

It has the following collections: 
-User
-Screenshot

### User collection
The user collection has the following key-value pairs:
* username(String, required)
* password(String, required) --> Hashed password with bcrypt
* images(Array) --> Array of screenshots ids that belong to that user. Ex: [23,43,12,4]
* galleries(Array) --> Array of objects where the key is the name of the gallery and the value is an array of screenshot ids that belong to that gallery. Ex [{TravelPictures: [1,2,3]}, {OtherGallery: [10,21]}]
*createdAt(Date)

### Screenshot collection
The screenshot collection has the following key-value pairs:
* url(String, required) --> Ex: "http://www.google.com"
* originalImage(String, required) --> Url of screenshot image without the notes. URL EXAMPLE
* annotatedImage(String, required) --> Url of notes image made above the screenshot without the original screenshot as the background. URL EXAMPLE
* user_id(ObjectId, required) --> Id of user that took the screenshot
* visits(Number) --> Number of visits to that screenshot
* access(String) --> Only possible values are public or private
* createdAt(Date)

The images are stored on ...