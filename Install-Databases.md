<!-- @format -->

# Install Databases locally and using Docker

## Locally

### MongoDb

You can find the officla documentation here <a href=" https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/"> aqui </a>

Step 1 Install:

```js
brew tap mongodb/brew
brew update
brew install mongodb-community@5.0
```

Step 2 Run the server:

```js
brew services list //  see the services that you have installed and running
brew services start mongodb-community@5.0 // to start the server, alternative you can run again brew services list to see if it has started
brew services stop mongodb-community@5.0 // to stop the server

```

Step 3 Get your server details:

```js
mongosh // you will see information displayed in the terminal.

''
Current Mongosh Log ID:	6265fddbbebc89d40eed48d7
Connecting to:		mongodb://127.0.0.1:27017/?directConnection=true&serverSelectionTimeoutMS=2000&appName=mongosh+1.1.9
Using MongoDB:		5.0.5
Using Mongosh:		1.1.9

For mongosh info see: https://docs.mongodb.com/mongodb-shell/
''
```

Now you can copy the port to connect to MongoDB through a GUI as AttlasDB or in your nodejs server

```js
	mongodb://127.0.0.1:27017/
```

Useful commands to tun in the terminal:

```js
mongosh
show dbs
```

### MongoDb through MongoDb Compass
