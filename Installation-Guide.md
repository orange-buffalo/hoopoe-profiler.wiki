* [Basics](#basics)  
* [JBoss Servers](#jboss)  

<a name="basics"/>
## Basics
The core of hoopoe-profiler is the java agent to instrument the code of profiled application. The jar file also contains bundled plugins and extensions.

1. Download [the hoopoe-agent.jar](https://bintray.com/orange-buffalo/hoopoe-profiler/hoopoe-profiler/_latestVersion).

2. Register hoopoe-agent.jar in application's java options:
    ```
    -javaagent:<path-to-hoopoe-agent.jar>
    ``` 

For most application servers setup is done. We know some peculiarities of JBoss servers, see below if you use one.    

<a name="jboss"/>
## JBoss Servers
JBoss servers (AS, EAP, WildFly) have some special traits to be concerned when using java agents:

1. `ModuleClassLoader` breaks javaclassloader contract ([MODULES-250](https://issues.jboss.org/browse/MODULES-250)).
2. `LogManager` implementation is not friendly to java agents ([WFLY-895](https://issues.jboss.org/browse/WFLY-895)).
Thus some additional steps required to setup hoopoe (agent registration, of course, should be also done as shown above). 

**Domain mode**

Edit `host.xml`:

1. Set system properties to allow packages to be loaded from bootstrap classloader and fix log manager:
  ```xml
  <server name="server-one" group="main-server-group">
    <system-properties>
        <property name="jboss.modules.system.pkgs" value="hoopoe.core.bootstrap,org.jboss.logmanager"/>
        <property name="java.util.logging.manager" value="org.jboss.logmanager.LogManager"/>
        ...
    </system-properties>
  ...
  ```

2. Locate `jboss-logmanager-*.jar` in `$JBOSS_HOME/modules/system/layers/base/org/jboss/logmanager/main`.

3. Add this jar to bootstrap classloader:
  ```xml
  <server name="server-one" group="main-server-group">
    ..
    <jvm name="default">
      <jvm-options>
         <option value="-Xbootclasspath/p:<path-to-log-manager.jar>"/>
         <option value="-javaagent:<path-to-hoopoe-agent.jar>"/>
         ...
       </jvm-options>
    </jvm>
  ...
  ```
    

