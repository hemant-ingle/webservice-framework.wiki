### com.thinking.machines.webservice.annotation
# Annotation Type RequestForward
```java
@Target(value=METHOD)  
@Retention(value=RUNTIME)  
public @interface RequestForward  
```
Forwards the request to another resource (servlet, JSP, HTML page, or service) provided by the value of RequestForward annotation.

## Element Summary
| Type  | Element | 
| :---: | :---: |
| java.lang.String  | [value](#value)  |

## Element Detail
### value
> public java.lang.String value

&nbsp;&nbsp;&nbsp; **Default:**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ""

## Example
**File location:**  
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\requestForward.html.
> ### requestForward.html
```html
<!DOCTYPE HTML>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Request Forward</title>
</head>
<body>
<h1>@RequestForward Example</h1>
<form method="POST" action="/webservice/service/requestForwardExample/forwardRequest">
<button type="submit">Forward Request</button>
</form>
</body>
</html>
```
**File location:**  
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\index.html.
> ### index.html
```html
<!DOCTYPE HTML>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Index</title>
</head>
<body>
<h1>God is great</h1>
</body>
</html>
```
**File location:**  
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\WEB-INF\classes\serviceConfiguration.conf.
> ### serviceConfiguration.conf
```json
{"packages":["com.thinking.machines.examples"]}
```
**File location:**  
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\WEB-INF\classes\com\thinking\machines\examples\RequestForwardExample.java.
> ### RequestForwardExample.java
```java
package com.thinking.machines.examples;
import com.thinking.machines.webservice.annotation.*;
@Path("/requestForwardExample")
public class RequestForwardExample
{
@Path("/forwardRequest")
@RequestForward("/index.html")
public void forwardRequest()
{
System.out.println("request is forwarded to /index.html");
}
}
```
> To compile above code:
```
javac -classpath {path-to-tomcat-directory}\webapps\{web-application-name}\WEB-INF\classes;{path-to-tomcat-directory}\webapps\{web-application-name}\WEB-INF\lib\*;{path-to-tomcat-directory}\lib\*;. *.java
```
Now start tomcat server and open any browser (recommended google-chrome), in the url section type  
```
http://localhost:8080/{web-application-name}/requestForward.html
```
Replace localhost by the IP address of the machine on which tomcat is running and replace 8080 by the port number on which it is listening.