Process images
1. UIImage: built in class for dealing with images (https://developer.apple.com/documentation/uikit/uiimage#declarations).
2.  Easy to encode, decode, and display image with UIImage (https://stackoverflow.com/questions/11251340/convert-between-uiimage-and-base64-string/11251478#11251478).  This example uses base-64.
3.  This would be one potential option, with the encoded text stored in the database as a string (sent via JSON), because who cares, it's never gonna be used commercially.
4.  Alternatively, the more "proper" way to do it would be to use the Swift MongoDB driver (https://github.com/OpenKitten/MongoKitten) to store the file in binary "chunks" using GridFS (https://docs.mongodb.com/manual/core/gridfs/).  Using Swift, files can be programmatically retrieved, sent for storage, removed from the server remotely, and searched for (http://docs.openkitten.org/tutorials/gridfs/).  No need to use JSON or anything like that.  Any file under 16 MB would not have to be broken into chunks.

I don't like JSON, so I will be using the driver for everything.  This should allow me to skip dealing with the server thing since that seems like a hassle.