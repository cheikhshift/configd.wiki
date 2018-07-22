## About
This page covers how `configd` integrates with a Go project.


### Software requirements

- Go v1.8+


## Import configuration as a dep
`configd` adds your configuration data as a dependency to your project. This package will be located within the `vendor` directory of your Go project. The package will be named `configd`. The package exports your configuration as a variable, named Settings. You can access your configuration data hereon with this variable. `Settings` has  type `map[string]interface{}`.

To access your configuration data, you will need to import the package and use `Settings` as needed.

### Generating a package with configuration data
`configd-injector` command can be used to generate a package. The command downloads your configuration data and creates a package with your data. The package will be saved with the same name each time, the command will not generate duplicate configuration packages. To update your configuration data, you will need to run the command to get the latest configuration data.
