Para que los assets (CSS y JS) sean reconocidos en el WAR compilado, deben estar en la carpeta isp-client-web\web-app\[css/js/assets]

# Configurar Tomcat en Produccion
1) Instalar Tomcat Servers 7.0.88, requeriremos 4 instancias. [Download](https://tomcat.apache.org/download-70.cgi) Usar la version 64 o 32 bits de acuerdo al sistema operativo.
2) Instalar 4 veces el servidor usando la siguiente configuracion de:
2.a) Para Tomcat 1
Server Shutdown Port: 8005
HTTP1.1/Connector Port: 8080
AJP1.3/Connector Port: 8009
Windows Service Name: Tomcat7

2.b) Para Tomcat 2
Server Shutdown Port: 8006
HTTP1.1/Connector Port: 8081
AJP1.3/Connector Port: 8010
Windows Service Name: Tomcat7.1

2.c) Para Tomcat 3
Server Shutdown Port: 8007
HTTP1.1/Connector Port: 8082
AJP1.3/Connector Port: 8011
Windows Service Name: Tomcat7.2

2.d) Para Tomcat 4
Server Shutdown Port: 8008
HTTP1.1/Connector Port: 8083
AJP1.3/Connector Port: 8012
Windows Service Name: Tomcat7.3

3) Agregar configuracion de cluster al archivo server.xml
<?xml version='1.0' encoding='utf-8'?>
<!--
  Licensed to the Apache Software Foundation (ASF) under one or more
  contributor license agreements.  See the NOTICE file distributed with
  this work for additional information regarding copyright ownership.
  The ASF licenses this file to You under the Apache License, Version 2.0
  (the "License"); you may not use this file except in compliance with
  the License.  You may obtain a copy of the License at

      http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License.
-->
<!-- Note:  A "Server" is not itself a "Container", so you may not
     define subcomponents such as "Valves" at this level.
     Documentation at /docs/config/server.html
 -->
<Server port="8005" shutdown="SHUTDOWN">
  <Listener className="org.apache.catalina.startup.VersionLoggerListener" />
  <!-- Security listener. Documentation at /docs/config/listeners.html
  <Listener className="org.apache.catalina.security.SecurityListener" />
  -->
  <!--APR library loader. Documentation at /docs/apr.html -->
  <Listener className="org.apache.catalina.core.AprLifecycleListener" SSLEngine="on" />
  <!--Initialize Jasper prior to webapps are loaded. Documentation at /docs/jasper-howto.html -->
  <Listener className="org.apache.catalina.core.JasperListener" />
  <!-- Prevent memory leaks due to use of particular java/javax APIs-->
  <Listener className="org.apache.catalina.core.JreMemoryLeakPreventionListener" />
  <Listener className="org.apache.catalina.mbeans.GlobalResourcesLifecycleListener" />
  <Listener className="org.apache.catalina.core.ThreadLocalLeakPreventionListener" />

  <!-- Global JNDI resources
       Documentation at /docs/jndi-resources-howto.html
  -->
  <GlobalNamingResources>
    <!-- Editable user database that can also be used by
         UserDatabaseRealm to authenticate users
    -->
    <Resource name="UserDatabase" auth="Container"
              type="org.apache.catalina.UserDatabase"
              description="User database that can be updated and saved"
              factory="org.apache.catalina.users.MemoryUserDatabaseFactory"
              pathname="conf/tomcat-users.xml" />
  </GlobalNamingResources>

  <!-- A "Service" is a collection of one or more "Connectors" that share
       a single "Container" Note:  A "Service" is not itself a "Container",
       so you may not define subcomponents such as "Valves" at this level.
       Documentation at /docs/config/service.html
   -->
  <Service name="Catalina">

    <!--The connectors can use a shared executor, you can define one or more named thread pools-->
    <!--
    <Executor name="tomcatThreadPool" namePrefix="catalina-exec-"
        maxThreads="150" minSpareThreads="4"/>
    -->


    <!-- A "Connector" represents an endpoint by which requests are received
         and responses are returned. Documentation at :
         Java HTTP Connector: /docs/config/http.html (blocking & non-blocking)
         Java AJP  Connector: /docs/config/ajp.html
         APR (HTTP/AJP) Connector: /docs/apr.html
         Define a non-SSL HTTP/1.1 Connector on port 8080
    -->
    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />
    <!-- A "Connector" using the shared thread pool-->
    <!--
    <Connector executor="tomcatThreadPool"
               port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />
    -->
    <!-- Define a SSL HTTP/1.1 Connector on port 8443
         This connector uses the BIO implementation that requires the JSSE
         style configuration. When using the APR/native implementation, the
         OpenSSL style configuration is required as described in the APR/native
         documentation -->
    <!--
    <Connector port="8443" protocol="org.apache.coyote.http11.Http11Protocol"
               maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
               clientAuth="false" sslProtocol="TLS" />
    -->

    <!-- Define an AJP 1.3 Connector on port 8009 -->
    <Connector port="8009" protocol="AJP/1.3" redirectPort="8443" />


    <!-- An Engine represents the entry point (within Catalina) that processes
         every request.  The Engine implementation for Tomcat stand alone
         analyzes the HTTP headers included with the request, and passes them
         on to the appropriate Host (virtual host).
         Documentation at /docs/config/engine.html -->

    <!-- You should set jvmRoute to support load-balancing via AJP ie :
    <Engine name="Catalina" defaultHost="localhost" jvmRoute="jvm1">
    -->
    <Engine name="Catalina" defaultHost="localhost" jvmRoute="worker1">

      <!--For clustering, please take a look at documentation at:
          /docs/cluster-howto.html  (simple how to)
          /docs/config/cluster.html (reference documentation) -->

          **<Cluster className="org.apache.catalina.ha.tcp.SimpleTcpCluster" channelSendOptions="8">**
            **<Manager className="org.apache.catalina.ha.session.DeltaManager"**
              **expireSessionsOnShutdown="false"**
              **notifyListenersOnReplication="true"/>**
            **<Channel className="org.apache.catalina.tribes.group.GroupChannel">**
              **<Membership className="org.apache.catalina.tribes.membership.McastService"**
                **address="228.0.0.4"**
                **port="45564" frequency="500"**
                **dropTime="3000"/>**
                **<Sender className="org.apache.catalina.tribes.transport.ReplicationTransmitter">**
                  **<Transport className="org.apache.catalina.tribes.transport.nio.PooledParallelSender"/>**
                **</Sender>**
                **<Receiver className="org.apache.catalina.tribes.transport.nio.NioReceiver"**
                  **address="auto" port="4000" autoBind="100"**
                  **selectorTimeout="5000" maxThreads="6"/>**
                **<Interceptor className="org.apache.catalina.tribes.group.interceptors.TcpFailureDetector"/>**
                **<Interceptor className="org.apache.catalina.tribes.group.interceptors.MessageDispatch15Interceptor"/>**
            **</Channel>**
            **<Valve className="org.apache.catalina.ha.tcp.ReplicationValve" filter=""/>**
            **<Valve className="org.apache.catalina.ha.session.JvmRouteBinderValve"/>**
            **<ClusterListener className="org.apache.catalina.ha.session.JvmRouteSessionIDBinderListener"/>**
            **<ClusterListener className="org.apache.catalina.ha.session.ClusterSessionListener"/>**
          **</Cluster>**

      <!-- Use the LockOutRealm to prevent attempts to guess user passwords
           via a brute-force attack -->
      <Realm className="org.apache.catalina.realm.LockOutRealm">
        <!-- This Realm uses the UserDatabase configured in the global JNDI
             resources under the key "UserDatabase".  Any edits
             that are performed against this UserDatabase are immediately
             available for use by the Realm.  -->
        <Realm className="org.apache.catalina.realm.UserDatabaseRealm"
               resourceName="UserDatabase"/>
      </Realm>

      <Host name="localhost"  appBase="webapps"
            unpackWARs="true" autoDeploy="true">
            <Context path="/" docBase="/isp-platform/" />

        <!-- SingleSignOn valve, share authentication between web applications
             Documentation at: /docs/config/valve.html -->
        <!--
        <Valve className="org.apache.catalina.authenticator.SingleSignOn" />
        -->

        <!-- Access log processes all example.
             Documentation at: /docs/config/valve.html
             Note: The pattern used is equivalent to using pattern="common" -->
        <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
               prefix="localhost_access_log." suffix=".txt"
               pattern="%h %l %u %t &quot;%r&quot; %s %b" />

      </Host>
    </Engine>
  </Service>
</Server>

# Configurar balanceador de carga [tutorial](https://www.mulesoft.com/tcat/tomcat-clustering)
1) Instalar 2 instancias de apache server [Download](https://httpd.apache.org/docs/current/platform/windows.html#down)
2) Descargar modulo mod_jk [Download](http://www.apache.org/dist/tomcat/tomcat-connectors/jk/binaries/windows/)
3) Descomprimir y pegar modulo mod_jk.so dentro de la carpeta APACHE_INSTALATION_FOLDER/modules
4) Crear archivo workers.properties
`worker.list= loadbalancer, jkstatus, worker1, worker2
## status worker
worker.jkstatus.type=status
worker.loadbalancer.type=lb

## Set properties for worker1 (ajp13)
worker.worker1.type=ajp13
worker.worker1.host=localhost
worker.worker1.port=8009 
worker.worker1.ping_timeout=1000
worker.worker1.connect_timeout=10000
worker.worker1.prepost_timeout=10000
worker.worker1.socket_timeout=10
worker.worker1.connection_pool_timeout=60
worker.worker1.connection_pool_size=90
worker.worker1.retries=2
worker.worker1.reply_timeout=300000 

## Set properties for worker2 (ajp13)
worker.worker2.type=ajp13
worker.worker2.host=localhost
worker.worker2.port=8010
worker.worker2.ping_timeout=1000
worker.worker2.connect_timeout=10000
worker.worker2.prepost_timeout=10000
worker.worker2.socket_timeout=10
worker.worker2.connection_pool_timeout=60
worker.worker2.connection_pool_size=90
worker.worker2.retries=2
worker.worker2.reply_timeout=300000 

## Associate real workers with virtual LoadBalancer worker
worker.loadbalancer.balance_workers= worker1, worker2`

5) Agregar al final del archivo de apache httpd.conf
`## Load mod_jk module`
`LoadModule jk_module C:/wamp64/bin/apache/apache2.4.33/modules/mod_jk.so`
`# Add the module (activate this lne for Apache 1.3)`
`#AddModule     mod_jk.c`
`# Where to find workers.properties`
`JkWorkersFile C:/Users/Adrian/Desktop/workers.properties`
`# Where to put jk shared memory`
`JkShmFile     C:/wamp64/bin/apache/apache2.4.33/logs/mod_jk.shm`
`# Where to put jk logs`
`JkLogFile     C:/wamp64/bin/apache/apache2.4.33/logs/mod_jk.log`
`# Set the jk log level [debug/error/info]`
`JkLogLevel    debug`
`# Configure monitoring`
`JkMount /jkmanager/* jkstatus`
`# Configure applications`
`JkMount /adrian/* loadbalancer`

6) Agregar dentro de VirtualHost del archivo httpd-vhost.confi
## Virtual Hosts
##
`<VirtualHost *:81>`
  `ServerName localhost`
  `ServerAlias localhost`
  `DocumentRoot "${INSTALL_DIR}/www"`
  **`JkMountCopy on`**
  **`JkMount /* loadbalancer`**
  **`JkMount /jkmanager/* jkstatus`**
  `<Directory "${INSTALL_DIR}/www/">`
    `Options +Indexes +Includes +FollowSymLinks +MultiViews`
    `AllowOverride All`
    `Require local`
  `</Directory>`
`</VirtualHost>`
