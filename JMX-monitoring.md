### Enabling tomcat for remote JMX monitoring 

Basically just following this good [reference](https://www.liferay.com/web/thiago.moreira/blog/-/blogs/how-to-monitor-liferay-tomcat-remotely-through-firewalls-using-visualvm), with some adjustments:

- Download [tomcat-catalina-jmx-remote-7.0.40.jar](http://search.maven.org/remotecontent?filepath=org/apache/tomcat/tomcat-catalina-jmx-remote/7.0.40/tomcat-catalina-jmx-remote-7.0.40.jar) (7.0.40 is the current Tomcat version on target server).

On server:
- put that jar under $tomcat/lib/
- edit $tomcat/conf/server.xml to add under `<Server>`:
```xml
<Listener className="org.apache.catalina.mbeans.JmxRemoteLifecycleListener" 
          rmiRegistryPortPlatform="10001" rmiServerPortPlatform="10002" 
          useLocalPorts="true" />
```
- edit $tomcat/bin/setenv.sh to add:
```shell
export JAVA_OPTS="$JAVA_OPTS -Djava.rmi.server.hostname=localhost -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false"
```
- restart tomcat and verify all starts OK; catalina.out should show something like:
```
INFO: The JMX Remote Listener has configured the registry on port 10001 and the server on port 10002 for the Platform server
```

On monitoring machine:
- open a terminal and run:
```shell
ssh -vN -L10001:localhost:10001 -L10002:localhost:10002  username@targetserver.org
```
- install [VisualVM](http://visualvm.java.net/download.html)  (1.3.8 in this exercise)
- put a copy of the same jmx remote jar file above under VisualVM's platform/lib/ directory
- start VisualVM
- click the "Add JMX connection" button
- in the Connection field enter `service:jmx:rmi://localhost:10002/jndi/rmi://localhost:10001/jmxrmi`
- select this entry under the "Local" section in the tree

That's it!

### Load testing

- use [Gatling](http://gatling.io/)
- basically, follow the [quick start](http://gatling.io/docs/2.1.3/quickstart.html)
- then, set up the JMX monitoring above, and record a user session with the application
- this is the plan (not yet done)