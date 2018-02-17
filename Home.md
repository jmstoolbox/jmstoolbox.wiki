## Welcome to the JMSToolBox WiKi !

**JMSToolBox current version : 4.7.2 (2018-02-01)**

#### Using JMSToolBox    
- [[Quick Start|Quick Start]]
- [[Dealing with messages|Dealing with Messages]]
- [[Topic "browsing"|Topic Browsing]]
- [[Templates and Variables|Templates and Variables]]
- [[Visualizers|Visualizers]]
- [[Columns Sets|Columns Sets]]
- [[Scripts|Scripts]]
- [[Using REST Services|REST Services]]

#### Features per major release:
- v4.x : Added "Visualizers"
- v3.x : Added "Topic Browsing"
- v2.x : Added REST features + Mac OS X executables
- v1.x : Initial version, Queue browsing

#### Setup per Q Provider

- [[Setup for IBM MQ (MQ Series)| Setup for IBM MQ]
- [[Setup for IBM Liberty Profile|Setup for IBM LibertyProfile]]
- [[Setup for IBM WebSphere SIB|Setup for IBM WebSphere SIB]]
- [[Setup for IBM WebSphere JMS|Setup for IBM WebSphere JMS]]
- [[Setup for Apache ActiveMQ (TomEE, Geronimo)|Setup for Apache ActiveMQ]]
- [[Setup for Apache ActiveMQ Artemis (Wildfly v10.x+, JBoss EAP v7.x+)|Setup for Apache Artemis]]
- [[Setup for JBoss HornetQ (WildFly v8.x, v9.x, JBoss AS v6.x)|Setup for JBOss HornetQ]]
- [[Setup for OpenMQ (GlassFish)|Setup for OpenMQ]]
- [[Setup for Oracle WebLogic Server|Setup for Oracle WebLogic Server]]
- [[Setup for Software AG Universal Messaging|Setup for Universal Messaging]]
- [[Setup for SonicMQ|Setup for SonicMQ]]
- [[Setup for TIBCO ems|Setup for TIBCO ems]]

#### Version history
- [[Release Notes|Release Notes]]

#### Tips & Tricks
- [[Running JMSToolBox with another JRE|JMSToolBox with another JRE]]

### Currently supported Q Managers

Name | Tested version| Remarks
---- | ------------- | -------
IBM MQ  | 9.0, 8.0, 7.x. 6.x  | Use "com.ibm.mq.allclient.jar" from "MQ supportpac" v8.0.0.2 (MQC8) or later. Previous versions have a bug that prevents secure remote connections to MQ
IBM WebSphere SIB | 9.0, 8.5.5     | Connects via JMX to the embedded SIB
IBM WebSphere JMS | 9.0, 8.5.5     | Connects via JNDI to a defined "JMS Connection Factory"
IBM WebSphere Liberty Profile | 17.x, 16.x , 8.5.5| Needs jars from the full profile for connection
Apache Active MQ  | 5.x+      | Required jars are bundled with JMSToolbox
Apache Active MQ  Artemis| 2.x, 1.2.0+      | Required jars are bundled with JMSToolbox
JBoss HornetQ     | 2.3.x+     | Required jars are bundled with JMSToolbox
OpenMQ     | 5.1       | Required jars are bundled with JMSToolbox
Oracle WebLogic Server    | 12.2       | Needs some jars from the WebLogic installation to run
Software AG Universal Messaging  | 9.x       | Needs some jars from the Universal Messaging server to run
SonicMQ     | 2015 (v10.0)     | Needs some jars from the SonicMQ installation to run
TIBCO ems | 8.3     | Needs some jars from the TIBCO ems installation to run
