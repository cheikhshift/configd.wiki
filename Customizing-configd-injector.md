## About
`configd-injector` is a command that adds your configuration data, as a dependency. to your project. The program downloads configuration data from a `configd` host, the program then adds a package to your project, this package will have your configuration data. This host can be a local or paid instance.  
`configd-injector`  is written in Go.  

## Minimum system requirements
- 64 bit operating system
- 1 Gb ram

## Software requirements
- Go v1.8+

## Downloading the source
You can find the public repository [here](https://github.com/cheikhshift/configd-injector).

### Download with Go

Run the following command in your terminal, this will download the source code as well as build a binary in `$GOPATH/bin` of the program. This binary will be named `configd-injector`

	go get github.com/cheikhshift/configd-injector


## Help
To get more information about the options offered by this command, run it with flag `-h`.

## Program configuration
The program reads configuration data from environment variables.

### CONFIGD
Environment variable `CONFIGD` can be used to set a default API key.

### CONFIGD_URL
Environment variable `CONFIGD_URL` defines which URL (unique resource locator)  the program will be used for fetching configuration data. 
An example URL, with an instance on localhost would be : `http://localhost:8000/get_configuration`