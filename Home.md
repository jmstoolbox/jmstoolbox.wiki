## Welcome to the JMSToolBox WiKi !

**JMSToolBox current version :** [![GitHub release](https://img.shields.io/github/release/jmstoolbox/jmstoolbox.svg)](https://github.com/jmstoolbox/jmstoolbox/releases/latest)

#### Using JMSToolBox    
- [[Quick Start|1.1 Quick Start]]
- [[Dealing with messages|1.2 Dealing with Messages]]
- [[Topic "browsing"|1.3 Topic Browsing]]
- [[Templates and Variables|1.4 Templates and Variables]]
- [[Visualizers|1.5 Visualizers]]
- [[Columns Sets|1.6 Columns Sets]]
- [[Scripts|1.7 Scripts]]
- [[Using REST Services|1.8 REST Services]]

#### Setup per Q Provider

- [[Setup for IBM MQ (MQ Series)| 2.1 Setup for IBM MQ]]
- [[Setup for IBM Liberty Profile / Open Liberty|2.2 Setup for IBM LibertyProfile]]
- [[Setup for IBM WebSphere SIB|2.3 Setup for IBM WebSphere SIB]]
- [[Setup for IBM WebSphere JMS|2.4 Setup for IBM WebSphere JMS]]
- [[Setup for Apache ActiveMQ (TomEE, Geronimo)|2.5 Setup for Apache ActiveMQ]]
- [[Setup for Apache ActiveMQ Artemis (Wildfly v10.x+, JBoss EAP v7.x+)|2.6 Setup for Apache Artemis]]
- [[Setup for JBoss HornetQ (WildFly v8.x, v9.x, JBoss AS v6.x)|2.7 Setup for JBOss HornetQ]]
- [[Setup for Microsoft Azure SB|2.14 Setup for Azure SB]]
- [[Setup for OpenMQ (GlassFish)|2.8 Setup for OpenMQ]]
- [[Setup for Oracle AQ|2.15 Setup for Oracle AQ]]
- [[Setup for Oracle WebLogic Server|2.9 Setup for Oracle WebLogic Server]]
- [[Setup for Solace PubSub+ |2.13 Setup for Solace PubSub]]
- [[Setup for Software AG Universal Messaging|2.10 Setup for Universal Messaging]]
- [[Setup for SonicMQ|2.11 Setup for SonicMQ]]
- [[Setup for TIBCO ems|2.12 Setup for TIBCO ems]]

#### Features per major release:
- v6.x : Moved to Java 17
- v5.x : Moved to Java 11, removed support for 32 bits OS, removed support for GTK2 on linux
- v4.x : Added "Visualizers"
- v3.x : Added "Topic Browsing"
- v2.x : Added REST features + Mac OS X executables
- v1.x : Initial version, Queue browsing

#### Version history
- [Release notes](https://github.com/jmstoolbox/jmstoolbox/blob/dev/org.titou10.jtb.build/changelog.txt)

#### Tips & Tricks
- [[Running JMSToolBox with another JRE|3.0 JMSToolBox with another JRE]]

### Currently supported Q Managers

Name | Tested version| Remarks
---- | ------------- | -------
IBM MQ  | 9.0, 8.0, 7.x. 6.x  | Use "com.ibm.mq.allclient.jar" from "MQ supportpac" v8.0.0.2 (MQC8) or later. Previous versions have a bug that prevents secure remote connections to MQ
IBM WebSphere SIB | 9.0, 8.5.5     | Connects via JMX to the embedded SIB
IBM WebSphere JMS | 9.0, 8.5.5     | Connects via JNDI to a defined "JMS Connection Factory"
IBM WebSphere Liberty Profile | 16.x+ , 8.5.5| Needs jars from the full profile for connection
Apache Active MQ  | 5.x+      | Required jars are bundled with JMSToolbox
Apache Active MQ  Artemis| 2.x, 1.2.0+      | Required jars are bundled with JMSToolbox
Azure SB| Premium tier with JMS 2.0      | Required jars are bundled with JMSToolbox
JBoss HornetQ     | 2.3.x+     | Required jars are bundled with JMSToolbox
Open Liberty | 18.x+| Needs jars from the websphere full profile for connection
OpenMQ     | 5.1       | Required jars are bundled with JMSToolbox
Oracle WebLogic Server    | 12.2       | Needs some jars from the WebLogic installation to run
Software AG Universal Messaging  | 9.x       | Needs some jars from the Universal Messaging server to run
Solace PubSub+ | v9.0+  | Required jars are bundled with JMSToolbox
SonicMQ     | 2015 (v10.0)     | Needs some jars from the SonicMQ installation to run
TIBCO ems | 8.3     | Needs some jars from the TIBCO ems installation to run
