### Buzz Core
The heart of Buzz configuration is the _setup.properties_ file within the SAR archive. It's a property file that perhaps isn't the easiest one to understand, but the good thing is most people would be happy with the default settings. (It's not a XML file due to the fact that a lot of management people hate XML).

Most of the settings to be done in Buzz are controlled by Java System Properties and can be easily be set using for example the "-D" flag when starting JBoss.

Buzz core properties:
* buzz.level (Default=5)
SSSS
* buzz.enableBuiltInConfig (Default=true)
* buzz.externalConfigFilename (Default="")

### Munin
### NRPE
### JMX
### Mail
