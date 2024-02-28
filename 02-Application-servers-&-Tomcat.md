### TODO
```
contextpath
webapps/ROOT
server.xml
manager for deployment 
manager and reload 
manager needs to have setup resource in server.xml for user auth because login is depending to tomcat custom database 
logs/catalina.log logs/localhost.log - everything is here when the server does not behave properly or not running
bin/ scripts that can be used to start or shutdown catalina/tomcat, here we can put also custom script setenv.bat to set java options before tomcat start for eg. JAVA_HOME 
jsp pages can be put into webapps/ROOT and the page will be reloaded with new changes with no restart or rebuild of project
unpackwar brings benefit for faster application execution and quick gui responses, less delay
java.lang.NoClassDefFoundError, java.lang.ClassNotFoundException 
just check war archive if everything is in place, sometimes something might be missing - some jars, classess whatever. Check against project build gradle folder 


```

### Tomcat, configuration files, server.xml, catalina.properties
```
catalina.properties ... it is used to set some env variables such as DB_URL, DB_SERVICE, DB_USER, DB_PASSWORD
server.xml ... contains config stuffs for app server including jndi with name and its properties (db url, password etc), can use catalina env variables to access specific url etc.

Very good example how works jndi, server.xml, context.xml 
https://www.digitalocean.com/community/tutorials/tomcat-datasource-jndi-example-java

server.xml

<Resource name="jdbc/MyDB" 
      global="jdbc/MyDB" 
      auth="Container" 
      type="javax.sql.DataSource" 
      driverClassName="com.mysql.jdbc.Driver" 
      url="jdbc:mysql://localhost:3306/UserDB" 
      username="${DB_USER}" 
      password="${DB_PASSWORD}" 
      
      maxActive="100" 
      maxIdle="20" 
      minIdle="5" 
      maxWait="10000"/>

context.xml
<ResourceLink name="jdbc/MyLocalDB"
                global="jdbc/MyDB"
                auth="Container"
                type="javax.sql.DataSource" />

java

ctx = new InitialContext();
DataSource ds = (DataSource) ctx.lookup("java:/comp/env/jdbc/MyLocalDB");
			
```

### Tomcat, server.xml, context.xml, web.xml
```
Tomcat web application has a bunch of configs called deployment descriptors which can be separated in two groups: server-dependent (context.xml) and server-independent (web.xml).

server.xml - stores on server side and describe the general configuration of Tomcat server. This file is the only one for a one Tomcat server.

context.xml - can be stored on server side (conf/) or be embedded in a web app (META-INF/). This file contains server-dependent configuration like DataSources provided by Tomcat server.

web.xml - can be stored on server side (conf/) or be embedded in a web app (WEB-INF/). This file contains server-independent configuration like servlet mappings.

https://stackoverflow.com/questions/11559689/difference-between-context-xml-and-server-xml
```

### Tomcat docBase, server.xml
```

The docBase attribute 
It is a path to the WAR file or exploded deployment directory. It is relative to the webapps directory, although an absolute path can be used.

Good illustrative guide
https://octopus.com/blog/defining-tomcat-context-paths

<Host name="localhost"  appBase="webapps"
      unpackWARs="false" autoDeploy="false" deployOnStartup="false">
      <Context path="/mydemo/version1" docBase="demo#v1.war"/>
      ...
<context docBase="your-gui">

<Resource name="yourJNDIname" 
      auth="Container" 
      type="javax.sql.DataSource" 
      driverClassName="com.mysql.jdbc.Driver" 
      url="jdbc:mysql://localhost:3306/UserDB" 
      username="${DB_USER}" 
      password="${DB_PASSWORD}" 
      
      maxActive="100" 
      maxIdle="20" 
      minIdle="5" 
      maxWait="10000"/>

</context>

</Host>


```