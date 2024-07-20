MoSKito can be configured via external configuration file. This configuration is based on [ConfigureMe - annotation based configuration framework with json configuration files](https://github.com/anotheria/configureme).

MoSKito Config is build of different configuration objects, which makes it easier to change and maintain. Each object can be configured separately. 

ConfigureMe watches the configuration files and reloads the content automatically. Most of the configured parameter can be changed without restart.

The configuration is in a json file, which is called moskito.json and must be on the classpath. 
An example configuration file is located [here](https://github.com/anotheria/moskito/blob/develop/moskito-inspect-standalone/src/main/resources/moskito.json)

*Hint: It is easier to change some of the configuration option via the interface, goto Everything Else | Config navigation item, and store the current config in the file.*

# Configuration Objects

This are the objects in the [Configuration class](https://github.com/anotheria/moskito/blob/develop/moskito-core/src/main/java/net/anotheria/moskito/core/config/MoskitoConfiguration.java) and hence sections in the configuration file.

| Section | Description | 
| ------ | ------ |
| applicationName | TODO |
| intervals  | TODO |
| killSwitch  | TODO |
| thresholdsAlertsConfig | TODO |
| thresholdsConfig  | TODO |
| gaugesConfig  | TODO |
| dashboardsConfig | TODO |
| loadFactorsConfig | TODO |
| accumulatorsConfig | TODO |
| pluginsConfig | TODO |
| mbeanProducersConfig | TODO |
| builtinProducersConfig | TODO |
| tomcatRequestProcessorProducerConfig | TODO |
| tracingConfig | TODO |
| journeyConfig | TODO |
| errorHandlingConfig | TODO |
| filterConfig | TODO |
| taggingConfig | TODO |
