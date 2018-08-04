## About
This page covers how to integrate `configd` with a TypeScript project.

### Software requirements

- TypeScript project.

## Import configuration as a Class
`configd` adds your configuration data to your project as an exported TypeScript class. The class will be saved to a new folder, named `configd`,  relative to the directory specified. The class will be named `Config`.  It will share your configuration data through getter methods. To access your data hereon would require calling the getter method of the field desired. For example, if your configuration JSON had field `"Textfield"`, the getter method would be : 

	public string getTextfield()...

Prior to calling any getter method, you must initialize your configuration class (`Config c = new Config()`). Once initialized, your data will be available, without any extra code required. 

 The values returned by the generated getter methods are set with `configd`'s web interface.

## Generating a class with configuration data
`configd-injector` command generates a Class with your configuration data. The command downloads your data and saves it as TypeScript class. By specifying your project's `node_modules` folder as the project path, your configuration will be stored as a module, accessible without relative paths.

### Credits
Possible with [jsonutils](https://github.com/bashtian/jsonutils)
