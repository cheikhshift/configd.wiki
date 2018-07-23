## About
This page covers hosting a local `configd` instance. `configd` offers a web interface and API (Application programming interface) to manage configuration data.

### Overview
`configd` web server is written in Go. The program utilizes  abstractions from [gophersauce](http://gophersauce.com/docs) for its web interface. The web server stores configuration and user data to MongoDb. MongoDb was chosen due to its schema-less nature, nonetheless, the program manages data in the form of struct literals. The lack of schemas will facilitate user upgrades of the software without touching the database.

#### Frontend
The user interface logic of the program is written in JavaScript. The framework managing user interaction is AngularJS. The frontend of the web server was built to interface with the API published by the program.

### MongoDB
You will need an accessible MongoDB instance to run the program. You can find information on launching an instance from the links below :

- [Windows](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/)
- [OSX](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/)


## Configuration
`configd` reads configuration data from environment variables. These options enable further customization of the program.

### CONFIGD_DB_URI
Environment variable `CONFIGD_DB_URI` specifies the MongoDB connection string to use with the program. Defaults to `localhost`

### CONFIGD_DB_NAME
Environment variable `CONFIGD_DB_NAME` specifies the name of the database to use with MongoDB. Defaults to `configd`

### GMAIL_USERNAME
Environment variable `GMAIL_USERNAME` specifies the email of the SMTP account to use with password reset email.

### GMAIL_PASSWORD
Environment variable `GMAIL_PASSWORD` specifies the password of the SMTP account to use with password reset emails.

### PORT
Environment variable `PORT` specifies the port the program should listen on. Defaults to `8000`

