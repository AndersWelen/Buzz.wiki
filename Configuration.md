## Buzz Core
The heart of Buzz configuration is the _setup.properties_ file within the SAR archive. It's a property file that perhaps isn't the easiest one to understand, but the good thing is most people would be happy with the default settings. (It's not a XML file due to the fact that a lot of management people hate XML).

Most of the settings to be done in Buzz are controlled by Java System Properties and can be easily be set using for example the "-D" flag when starting JBoss. It is also possible to change a lot of them in runtime using MBeans (MBean name: buzz:service=Configuration).

Buzz core system properties (default values within parentheses):
* **buzz.level**(5): The level of interest (1 means very basic, 10 means much details). All measurements configured in Buzz has a level. Use this value to control how much data and details you want to collect.
* **buzz.enableBuiltInConfig**(true): Should the build-in configuration file be used?
* **buzz.externalConfigFilename**(""): An external configuration file can be used to add and/or change the build-in configuration file. Using this option you don't have to "fiddle" with the built-in file and can more easily upgrade Buzz from one version to another.

Some measurements needs to be enabled in various Application Server versions. Here is a list of them

* JBoss 4: JTS statistics
<pre>
     File: $JBOSS_HOME/server/XXX/conf/jboss-service.xml
     ...
           &lt;mbean code="com.arjuna.ats.jbossatx.jta.TransactionManagerService"
                 name="jboss:service=TransactionManager"&gt;
                &lt;attribute name="TransactionTimeout"&gt;300&lt;/attribute&gt;
                &lt;attribute name="ObjectStoreDir"&gt;${jboss.server.data.dir}/tx-object-store&lt;/attribute&gt;
                &lt;attribute name="StatisticsEnabled"&gt;true&lt;/attribute&gt;
           &lt;/mbean&gt;
     ...
</pre>
* JBoss 5: JTS statistics
<pre>
       File: $JBOSS_HOME/server/XXX/deploy/transaction-jboss-beans.xml
           ...
           &lt;bean name="TransactionManager" class="com.arjuna.ats.jbossatx.jta.TransactionManagerService"&gt;
           ...
               &lt;property name="statisticsEnabled"&gt;true&lt;/property&gt;
           ...
           &lt;/bean&gt;
           ...
</pre>
* JBoss 6: JTS statistics
<pre>
       File: $JBOSS_HOME/server/XXX/deploy/transaction-jboss-beans.xml
           ...
           &lt;bean name="CoordinatorEnvironmentBean" class="com.arjuna.ats.arjuna.common.CoordinatorEnvironmentBean"&gt;
           ...
               &lt;property name="enabledStatistics"&gt;true&lt;/property&gt;
           ...
           &lt;/bean&gt;
           ...
</pre>
* JBoss 7/WildFly 8: JTS statistics
<pre>
  CLI command: /subsystem=transactions/:write-attribute(name=enable-statistics, value=true)
</pre>
* Hibernate: Statistics
<pre>
       persistance.xml
                       &lt;property name="jboss.entity.manager.factory.jndi.name" value="java:/XXX"/&gt;
                       &lt;property name="hibernate.generate_statistics" value="true"/&gt;

       hibernate.properties
                       hibernate.session_factory_name=java:/XXX
                       hibernate.generate_statistics=true
</pre>

## Protocols
Buzz ships with the following protocols. Note that they are all (with the exception of JMX) disabled default.

### JMX
Measurement values, alarms and warnings can easily be collected using the methods in the MBean **buzz:service=protocol,type=jmx**.

The JMX protocol system properties (default values within parentheses):
* **buzz.jmx.enabled**(true): Should the protocol be enabled?
* **buzz.jmx.timeToCache**(10000): How long should the values be cached

### Munin
The [Munin](http://munin-monitoring.org/) protocol consists of a TCP Server Socket implementing the Munin protocol. Buzz should support version 1.4.0 and newer. The munin server needs to know of this new munin node by adding it to the **munin.conf** file:

<pre>
[JBoss]
    address myserver.welen.net
    port 4949
</pre>

The default interval for Munin is 5 minutes. Since version 2 there are a new setting **update_rate** that can be used to change that interval. It's not that simple though so please read the following [article](http://translate.google.com/translate?sl=auto&tl=en&js=n&prev=_t&hl=en&ie=UTF-8&eotf=1&u=http%3A%2F%2Fpellelatarte.fr%2F2012%2F11%2Fmunin-configurer-le-temps-de-rafraichissement%2F).

The Munin protocol system properties (default values within parentheses):
* **buzz.munin.enabled**(false): Should the protocol be enabled?
* **buzz.munin.name**(jboss): The identifying string sent to the Munin server
* **buzz.munin.address**(127.0.0.1): The network address to bind to
* **buzz.munin.port**(4949): The TCP port to bind to
* **buzz.munin.TcpReadTimeOut**(10000): TCP read timeout
* **buzz.munin.maxThreads**(5): Maximal concurrent threads
 
### NRPE
Buzz supports the NRPE protocol (used by Nagios, Icinga etc) by embedding the project [JNRPE](http://jnrpe.sourceforge.net).

Fetching alarms/warnings:
> check_nrpe -n -H 127.0.0.1 -c checkJBoss

Fetching individual values

> check_nrpe -n -H 127.0.0.1 -c getValue -a 'jvmHeapMemory/JVMHeapMemory/used'

Fetching individual values with check

> check_nrpe -n -H 127.0.0.1 -c getValue -a 'jvmHeapMemory/JVMHeapMemory/used!11:99!200:'

Use the MBean **buzz:service=protocol,type=jmx** to find out the actual measurement (like "jvmHeapMemory/JVMHeapMemory/used" in the examples above).

The NRPE protocol system properties (default values within parentheses):
* **buzz.nrpe.enabled**(false): Should the protocol be enabled?
* **buzz.nrpe.address**(127.0.0.1): The network address to bind to
* **buzz.nrpe.port**(5666): The TCP port to bind to
* **buzz.nrpe.acceptedHosts**(127.0.0.1): List of hosts to accept calls from
* **buzz.nrpe.useSSL**(false): Use SSL? (Not implemented yet!)

### Log4J
Measurements, warnings and alarms can be logged using log4j. Use the standard logging setup in the application server to control the output.

The Log4j protocol system properties (default values within parentheses):
* **buzz.log4j.enabled**(false): Should the protocol be enabled?
* **buzz.log4j.sleepTime**(60000): Time (ms) to wait between checks
* **buzz.log4j.logPrefix**("Message from Buzz: "): Log prefix string
* **buzz.log4j.logValues**(true): Log measurements?
* **buzz.log4j.logWarnings**(true): Log warnings?
* **buzz.log4j.logAlarms**(true): Log alarms?

### Mail
Measurements, warnings and alarms can be sent by email.

The mail protocol system properties (default values within parentheses):
* **buzz.mail.enabled**(false): Should the protocol be enabled?
* **buzz.mail.sleepTime**(60000): Time (ms) to wait between checks
* **buzz.mail.JNDIName**("java:Mail"): The JNDI name of the mail service
* **buzz.mail.fromAddress**("buzz.mail.plugin@somewhere.in.space"): The "From" value in the email
* **buzz.mail.ToAddresses**("to@someone.that.bother"): A list of email addresses to send to
* **buzz.mail.serverId**(localhost): The email server
* **buzz.mail.subject**(Buzz mail plugin warnings/errors from server: %serverId%): The email "subject" 
