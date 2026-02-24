# Java-DB-utility
If you’re trying to hook up your application to a NoSQL database (a type of flexible storage for big data), this utility handles all the complicated "handshake" steps for you
Usage
To use this utility, initialize the MongoConnector class with your URI
MongoConnector db = new MongoConnector("your-uri-here");
db.connect();
