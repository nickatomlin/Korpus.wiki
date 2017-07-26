[Korpus](https://designist.github.io/Korpus/#/index/) heavily relies on a backend of JSON documents, both for the index and story pages. These documents should be quickly accessible and easily readable; in the future, we want to search these documents for keywords, titles, etc. Therefore, we are considering storing these documents in a database like CouchDB, etc. for easy access. The setup described below works on Mac. For Windows users, nginx is more trouble than it's worth, so it's best to just get the data from a local file and leave the database stuff to non-Windows devs. 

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
We might consider a solution like the following one, using RequireJS:
~~~~
var options = {
    host: 'http://username:password@127.0.0.1/',
    port: 5984,
    path: '/aldar/5459352f3b9eb1d2b71071a7f40008ef',
    method: 'GET',
    headers: {
        'Content-Type': 'application/json'
    }
};

var req = http.get(options, function(res) {
  console.log(res);
});
~~~~
However, this and similar approaches fail for the following reason: cross-origin requests are not allowed on the server side, and using something like RequireJS, or Axios, etc. will inevitably run into COR errors.

To deal with this, we use an Nginx proxy to connect the website to the database under the same server. Following [these instructions](https://gist.github.com/soheilhy/8b94347ff8336d971ad0), we can set the website to `localhost:80` and the data to `localhost:80/data`. Begin by installing nginx
~~~~
brew install nginx
~~~~
Then, navigate to `/usr/local/etc/nginx` and open up the `nginx.conf` file. Scroll down to the server and location settings and update your code to look like this:
~~~~
server {
    listen       80;
    location / {
        # The location of the website:
        proxy_pass http://127.0.0.1:8000;
    }
    location /data {
        rewrite ^/data(.*) /$1 break;
        # The location of the CouchDB database:
        proxy_pass http://127.0.0.1:5984;
    }
}
~~~~
If everything works as planned, you can then visit [localhost:80](http://localhost:80) and view the site there. It will still show up at [localhost:8000](http://localhost:8000) (or wherever your site is located) as well, but it is proxied to the `localhost:80` port. Similarly, you can visit [localhost:80/data](http://localhost:80/data) to see your CouchDB database in action.

## Accessing your file
Now that everything is complete, a short snippet of code, like the following one, is sufficient to grab your data from the CouchDB database:
~~~~
.getJSON("data/aldar/5459352f3b9eb1d2b71071a7f40008ef", function(data) {
	ReactDOM.render(
		<TimedTextDisplay sentences={data["sentences"]}/>,
		document.getElementById("main")
	);
});
~~~~