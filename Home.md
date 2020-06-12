# Webservice Framework
It provides faster and easier way to create web applications.

## Requirements
1. JDK (Java Development Kit).
2. Tomcat.
3. Gson Library.
4. iText Library.

## Installation
1. Download the webservice.jar file.
2. Now put webservice.jar to _{directory-to-tomcat}_/webapps/_{web-application}_/WEB-INF/lib directory with Gson and iText libraries.
3. Add two servlets entries into web.xml.
### web.xml
`<servlet>`
`<servlet-name>TMData</servlet-name>`
`<servlet-class>com.thinking.machines.webservice.service.TMData</servlet-class>`
`<load-on-startup>1</load-on-startup>`
`</servlet>`

`<servlet>`
`<servlet-name>TMService</servlet-name>`
`<servlet-class>com.thinking.machines.webservice.service.TMService</servlet-class>`
`</servlet>`
`<servlet-mapping>`
`<servlet-name>TMService</servlet-name>`
`<url-pattern>/service/*</url-pattern>`
`</servlet-mapping>`

