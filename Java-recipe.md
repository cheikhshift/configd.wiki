## About
This page covers how to integrate `configd` with a Java project.

### Software requirements

- Machine with JDK
- Eclipse IDE (not required but really good.)

## Import configuration as a Class
`configd` adds your configuration data to your project as a Java class. The class will be saved to package `app.settings`, relative to the directory specified. The class will be named `Config`. It will share your configuration data as getter methods. To access your data hereon would require calling the getter method of the field desired. For example, if your configuration had field `"Textfield"`, the getter method would be : 

	public string getTextfield()...

Prior to calling any getter method, you must initialize your configuration object (`Config c = new Config()`). Once initialized, your data will be available, without any extra code required. 

 The values returned by the generated getter methods are set with `configd`'s web interface.

## Generating a class with configuration data
`configd-injector` command generates a Class with your configuration data. The command downloads your data and saves it as Java class. Your data will be accessible via getter methods within this new class. To update your configuration data, you will need to run the command to get the latest configuration.

### Credits
Possible with [jsonutils](https://github.com/bashtian/jsonutils)
