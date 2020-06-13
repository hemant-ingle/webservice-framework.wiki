# Webservice Framework
It provides faster and easier way to create web applications.

## Requirements
1. [JDK (Java Development Kit).](https://www.oracle.com/java/technologies/javase-jdk14-downloads.html)
2. [Tomcat.](https://tomcat.apache.org/index.html)
3. [Gson Library.](https://search.maven.org/artifact/com.google.code.gson/gson/2.8.6/jar)
4. [iText Library.](https://github.com/itext/itext7/releases)

## Installation
1. Download the [webservice.jar](https://github.com/hemant-ingle/webservice-framework/blob/master/webservice.jar) file.
2. Now put webservice.jar to _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\WEB-INF\lib directory with Gson and iText libraries.
3. Add two servlets entries in web.xml.
> ### web.xml
```
<servlet>
 <servlet-name>TMData</servlet-name>
 <servlet-class>com.thinking.machines.webservice.service.TMData</servlet-class>
 <load-on-startup>1</load-on-startup>
</servlet>

<servlet>
 <servlet-name>TMService</servlet-name>
 <servlet-class>com.thinking.machines.webservice.service.TMService</servlet-class>
</servlet>
<servlet-mapping>
 <servlet-name>TMService</servlet-name>
 <url-pattern>/service/*</url-pattern>
</servlet-mapping>
```

## Tool
### ServiceTool 
Utility software that generates two PDF files Services.pdf and Errors.pdf. Services.pdf file contains the URL-pattern and the name of their mapped service and Errors.pdf file contains URL-pattern and the name of their multiple mapped services.

### Usage
```
java -classpath {path-to-tomcat-directory}\lib\*;{path-to-tomcat-directory}\webapps\{web-application-name}\WEB-INF\lib\*;{path-to-tomcat-directory}\webapps\{web-application-name}\WEB-INF\classes;. com.thinking.machines.serviceTool.Main {path-to-directory}
```
* _{path-to-directory}_ is optional. By default, the value of _{path-to-directory}_ is current directory.