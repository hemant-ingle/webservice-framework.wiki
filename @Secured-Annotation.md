### com.thinking.machines.webservice.annotation
# Annotation Type Secured
```java
@Target(value=METHOD)  
@Retention(value=RUNTIME)  
public @interface Secured  
```
The value of Secured annotation is the name of the class that implements [SecuredInterface](../SecuredInterface). If the [process](../SecuredInterface#process)(javax.servlet.http.HttpServletRequest request, javax.servlet.http.HttpSession session, javax.servlet.ServletContext servletContext) method returns true then the service is processed. Otherwise, the action depends on the [ifNotProcessed](../SecuredInterface#ifNotProcessed)() method.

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
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\secured.html.
> ### secured.html
```html
<!DOCTYPE HTML>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Secured</title>
<script>
function Data(value)
{
this.value=value;
}
function sendRequest()
{
var xmlHttpRequest=new XMLHttpRequest();
xmlHttpRequest.open("POST","/webservice/service/helper/setData",true);
xmlHttpRequest.setRequestHeader("Content-type","x-www-form-urlencoded");
var d=new Data("Unsecured");
var checkBoxId=document.getElementById("checkBoxId");
if(checkBoxId.checked) d=new Data("Secured");
xmlHttpRequest.send(JSON.stringify(d));
}
window.addEventListener("load",sendRequest);
</script>
</head>
<body>
<h1>@Secured Example</h1>
<form method="POST" action="/webservice/service/securedExample/secured">
<input type="checkbox" id="checkBoxId" name="secure" onchange="sendRequest()"> Secured<br><br>
<button type="submit">Login</button>
</form>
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
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\WEB-INF\classes\com\thinking\machines\examples\Helper.java.
> ### Helper.java
```java
package com.thinking.machines.examples;
import javax.servlet.http.*;
import com.thinking.machines.webservice.annotation.*;
@Path("/helper")
public class Helper
{
@Path("/setData")
@ResponseType("NOTHING")
public void setAttribute(Data data,HttpSession session)
{
session.setAttribute("securedData",data);
}
}
```
**File location:**  
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\WEB-INF\classes\com\thinking\machines\examples\ProcessChecker.java.
> ### ProcessChecker.java
```java
package com.thinking.machines.examples;
import com.thinking.machines.webservice.interfaces.*;
import javax.servlet.*;
import javax.servlet.http.*;
import com.thinking.machines.webservice.annotation.*;
public class ProcessChecker implements SecuredInterface
{
public boolean process(HttpServletRequest request,HttpSession session,ServletContext servletContext)
{
Data data=(Data)session.getAttribute("securedData");
if(data!=null && data.getValue().equals("Secured")) return true;
return false;
}
@ResponseType("HTML/TEXT")
public Object ifNotProcessed()
{
return "Unsecured Data";
}
}
```
**File location:**  
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\WEB-INF\classes\com\thinking\machines\examples\SecuredExample.java.
> ### SecuredExample.java
```java
package com.thinking.machines.examples;
import com.thinking.machines.webservice.annotation.*;
@Path("/securedExample")
public class SecuredExample
{
@Path("/secured")
@Secured("com.thinking.machines.examples.ProcessChecker")
@ResponseType("HTML/TEXT")
public String process()
{
return "Secured Data";
}
}
```
> To compile above code:
```
javac -classpath {path-to-tomcat-directory}\webapps\{web-application-name}\WEB-INF\classes;{path-to-tomcat-directory}\webapps\{web-application-name}\WEB-INF\lib\*;{path-to-tomcat-directory}\lib\*;. *.java
```
Now start tomcat server and open any browser (recommended google-chrome), in the url section type  
```
http://localhost:8080/{web-application-name}/secured.html
```
Replace localhost by the IP address of the machine on which tomcat is running and replace 8080 by the port number on which it is listening.