MoSKito can be configured via external configuration file. This configuration is based on [ConfigureMe - annotation based configuration framework with json configuration files](https://github.com/anotheria/configureme).

MoSKito Config is build of different configuration objects, which makes it easier to change and maintain. Each object can be configured separately. 

ConfigureMe watches the configuration files and reloads the content automatically. Most of the configured parameter can be changed without restart.

The configuration is in a json file, which is called moskito.json and must be on the classpath. 
An example configuration file is located [here](https://github.com/anotheria/moskito/blob/develop/moskito-inspect-standalone/src/main/resources/moskito.json)

*Hint: It is easier to change some of the configuration option via the interface, goto Everything Else | Config navigation item, and store the current config in the file.*

# Configuration Objects

This are the objects in the [Configuration class](https://github.com/anotheria/moskito/blob/develop/moskito-core/src/main/java/net/anotheria/moskito/core/config/MoskitoConfiguration.java) and hence sections in the configuration file.

| Section | Description | Usage |
| ------ | ------ | ----- |
| applicationName | Application name, attribute | Used for logging output |
| intervals  | Monitoring intervals, array | Intervals in which data is collected |
| killSwitch  | Disables collection of metrics | Switches off tracing and metrics if required |
| thresholdsAlertsConfig | Alerting configuration | |
| thresholdsConfig  | Thresholds |  |
| gaugesConfig  | Gauges |  |
| dashboardsConfig | Dashboards | Configuration of the dashboards |
| loadFactorsConfig | Loadfactors |  Used in the load factors feature |
| accumulatorsConfig | Accumulators config | Configuration of accumulators, auto-accumulators and accumulator sets |
| pluginsConfig | Plugins | Which plugins are to be loaded |
| mbeanProducersConfig | MBean producers | | 
| builtinProducersConfig | Builtin producers configuraation | Turn on/off builtin producers |
| tomcatRequestProcessorProducerConfig | TODO |
| tracingConfig | Tracing configuration  | |
| journeyConfig | Journey configuration  | |
| errorHandlingConfig | Error Handling config | |
| filterConfig | Configuration of filters | Filters used for http request processing. |
| taggingConfig | Tagging Configuration |

..

The sections are explained in more detail here. The naming of the attribute is kept. Please remember that configureme requires objects to be named with @ prefix.

## applicationName	
## intervals	
## killSwitch	

Example:
```
  "@killSwitch": {
    "disableMetricCollection": false,
    "disableTracing": false
  },
````

## thresholdsAlertsConfig	
## thresholdsConfig	
## gaugesConfig	
## dashboardsConfig	
## loadFactorsConfig	
## accumulatorsConfig	
## pluginsConfig	
## mbeanProducersConfig
## builtinProducersConfig
## tomcatRequestProcessorProducerConfig
## tracingConfig	
## journeyConfig	
## errorHandlingConfig	
## filterConfig	
## taggingConfig
