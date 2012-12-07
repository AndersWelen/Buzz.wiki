Buzz is a monitoring framework for the JBoss Application Server. It started of as a [Munin](http://munin-monitoring.org/) plugin, but has evolved into supporting several other protocols (like Nagios/NRPE etc).

Buzz is **NOT** a complete monitoring tool. It's a more of a platform to easily provide such systems with information from within the JBoss Application Server. It's based on experience of what is really needed from customers (that often already has a monitoring system in place).

Some key _ideas_ behind Buzz has been:
* Genuine, automatic discovery (Auto discovery is actually performed for **each** call in runtime)
* Support for JBoss 4,5,6 and 7 (Should also work for EAP versions)
* Easy to deploy (It's is the exact same SAR deployment artifact for all version of JBoss)

Documentation:
* [Installation](https://github.com/AndersWelen/Buzz/wiki/Installation)
* [Configuration](https://github.com/AndersWelen/Buzz/wiki/Configuration)
* [Typehandlers](https://github.com/AndersWelen/Buzz/wiki/Typehandlers)
* [Protocols](https://github.com/AndersWelen/Buzz/wiki/Protocols)

* [TODO](https://github.com/AndersWelen/Buzz/wiki/TODO)
* [FAQ](https://github.com/AndersWelen/Buzz/wiki/FAQ)