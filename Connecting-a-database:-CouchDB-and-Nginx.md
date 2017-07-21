[Korpus](https://designist.github.io/Korpus/#/index/) heavily relies on a backend of JSON documents, both for the index and story pages. These documents should be quickly accessible and easily readable; in the future, we want to search these documents for keywords, titles, etc. Therefore, we are considering storing these documents in a database like CouchDB, etc. for easy access.

## CouchDB: creating the database
The current database was built using CouchDB's Fauxton, a fancy UI for viewing and creating databases, as well as uploading files. The following instructions are Mac-specific but can probably be generalized:

1. Go to [the installation website](http://docs.couchdb.org/en/2.0.0/install/mac.html) and download and install CouchDB.
2. Opening the application should launch Fauxton in your browser, which looks like this:
<img width="1312" alt="screen shot 2017-07-21 at 4 13 30 pm" src="https://user-images.githubusercontent.com/13228316/28480625-939285a0-6e2f-11e7-8ac7-56fe5ae5fafd.png">
3. Click the "Create Database" button and name your database whatever you want. You'll need to do some basic username/password config.
4. Navigate to the database, where you can find an option to add a New Doc. Upload a JSON file of choice here. Later on, you can do this with `curl` from the command-line, as described [here](http://docs.couchdb.org/en/2.0.0/intro/tour.html).

Congrats, you've made a database and uploaded a file. If you wanna check this worked via the command line, type the following code into your terminal:
~~~~
HOST="http://username:password@127.0.0.1:5984/"
curl GET $HOST/database_name/document_id
~~~~
This should return your document.

## Connecting to Nginx
