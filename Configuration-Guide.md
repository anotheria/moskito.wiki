MoSKito can be configured via external configuration file. This configuration is based on [ConfigureMe - the state of the art JSON configuration framework.](http://www.configureme.org/)

MoSKito Config is build of different configuration objects, which makes it easier to change and maintain. Each object can be configured separately. 

ConfigureMe watches the configuration files and reloads the content automatically. Most of the configured parameter can be changed without restart.

The configuration is in a json file, which is called moskito.json and must be on the classpath. 
An example configuration file is located [here](https://github.com/anotheria/moskito/blob/develop/moskito-inspect-standalone/src/main/resources/moskito.json)