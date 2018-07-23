## About
This page covers how to integrate `configd` with a NodeJS project.

### Software requirements

- NodeJS v5+

## Import configuration as a module
`configd` adds your configuration data to your project as a module. The module is saved to the `node_modules` directory of the path specified. The module exports one object (as the module)  with your configuration data. To access your data hereon would require importing the module, and use the object as needed. The exported object's fields and values are set with `configd`'s web interface.

## Generating a module with configuration data
`configd-injector` generates a module with your configuration data. The command downloads your data and saves it as a NodeJS module. The module will be saved with the same name each time, the command will not generate duplicate configuration modules. To update your configuration data, you will need to run the command to get the latest configuration data.

