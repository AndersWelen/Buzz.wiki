# This project is no longer maintained. Project [JMole](https://bitbucket.org/awelen/jmole) does more or less the same thing, but better ;-)

Buzz is a monitoring framework for the JBoss/WildFly Application Server (and basic support for a JBoss ESB, running in a JBoss AS). It started of as a [Munin](http://munin-monitoring.org/) plugin, but has evolved into supporting several other protocols like NRPE (Nagios, Icinga), mail, log4j and JMX. It is also easy to add your own protocol.

Buzz is **NOT** a complete monitoring tool. It's a more of a platform to easily provide such systems with information from within the JBoss Application Server. It's based on experience of what is really needed from customers (that often already has a monitoring system in place).

Some key _ideas_ behind Buzz has been:
* Genuine, automatic discovery (Auto discovery is actually performed for **each** call in runtime)
* Supports the following JBoss/Wildfly versions (Should also work for EAP versions)
 * 4.2.x
 * 5.x
 * 6.x
 * 7.x
   * 7.0.0.Final needs un-commenting stuff in the setup.properties file
    * 7.1.1.Final have an [issue](https://github.com/AndersWelen/Buzz/issues/1)
 * 8.x Just very basic verification of deployment so far
* JRE 1.5 or later
* Easy to deploy (It's is the exact same SAR deployment artifact for all version of JBoss/WildFly)

Documentation:
* [Installation](https://github.com/AndersWelen/Buzz/wiki/Installation)
* [Configuration](https://github.com/AndersWelen/Buzz/wiki/Configuration)
* [TODO](https://github.com/AndersWelen/Buzz/wiki/TODO)
* [FAQ](https://github.com/AndersWelen/Buzz/wiki/FAQ)

The project are using the branch model described here: http://nvie.com/posts/a-successful-git-branching-model/