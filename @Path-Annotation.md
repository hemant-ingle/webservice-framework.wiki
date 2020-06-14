### com.thinking.machines.webservice.annotation
# Annotation Type Path
```java
@Target({value=TYPE, value=METHOD})  
@Retention(value=RUNTIME)  
public @interface Path
```
The value of Path annotation is used by the framework to map url-pattern which is produced after concatenating the value of Path annotation applied to a class and its method.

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
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\path.html.
> ### path.html
```html
<!DOCTYPE HTML>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Path</title>
<script>
function Data(value)
{
this.value=value;
}
function sendRequest()
{
var xmlHttpRequest=new XMLHttpRequest();
xmlHttpRequest.onreadystatechange=function(){
if(this.readyState==4 && this.status==200) alert("Response : "+this.responseText);
};
xmlHttpRequest.open("POST","/webservice/service/pathExample/data",true);
xmlHttpRequest.setRequestHeader("Content-type","x-www-form-urlencoded");
var dataInput=document.getElementById("dataInput");
var d=new Data(dataInput.value);
xmlHttpRequest.send(JSON.stringify(d));
}
</script>
</head>
<body>
<h1>@Path annotation Examples</h1>
<form method="POST" action="/webservice/service/pathExample/hello">
<button type="submit">Print Hello</button>
</form>
<br>
<form>
Data <input type="text" id="dataInput" name="data"><br><br>
<button type="button" onclick="sendRequest()">Send Request</button>
</form>
<br>
<form method="POST" action="/webservice/service/pathExample/details">
Print request URI and path of current web application.
<button type="submit">Click me</button>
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
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\WEB-INF\classes\com\thinking\machines\examples\Data.java.
> ### Data.java
```java
package com.thinking.machines.examples;
public class Data implements java.io.Serializable
{
private String value;
public void setValue(String value)
{
this.value=value;
}
public String getValue()
{
return this.value;
}
public String toString()
{
return this.value;
}
}
```
**File location:**  
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\WEB-INF\classes\com\thinking\machines\examples\PathExample.java.
> ### PathExample.java
```java
package com.thinking.machines.examples;
import com.thinking.machines.webservice.annotation.*;
import javax.servlet.*;
import javax.servlet.http.*;
@Path("/pathExample")
public class PathExample
{
@Path("/hello")
public void printHello()
{
System.out.println("Hello");
}
@Path("/data")
public void printData(Data data)
{
System.out.println(data);
}
@Path("/details")
public void printDetails(HttpServletRequest request,ServletContext servletContext)
{
System.out.println("Request URI : "+request.getRequestURI());
System.out.println("Path : "+servletContext.getRealPath("."));
}
}
```
> To compile above code:
```
javac -classpath {path-to-tomcat-directory}\webapps\{web-application-name}\WEB-INF\classes;{path-to-tomcat-directory}\webapps\{web-application-name}\WEB-INF\lib\*;{path-to-tomcat-directory}\lib\*;. *.java
```
Now start tomcat server and open any browser (recommended google-chrome), in the url section type  
```
http://localhost:8080/{web-application-name}/path.html
```
Replace localhost by the IP address of the machine on which tomcat is running and replace 8080 by the port number on which it is listening.