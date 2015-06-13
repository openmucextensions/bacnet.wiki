### Clone the repository
Clone the repository by using one of the options offered by GitHub:

![Clone repository](images/clone.png)

As shown in the screenshot, the source files can also be downloaded as ZIP file.
### Build the driver
To build the driver, [Gradle](https://gradle.org/) must be installed on your system. To check your Gradle installation, execute `gradle -version` in a command window. To build the driver, simply execute the following command:

`gradle build`

The driver jar file will be build and can be found in the build subdirectory afterwards.
### Install in OpenMUC
To install the driver, copy it into the `bundles` subdirectory of the OpenMUC installation.