### com.thinking.machines.webservice.annotation
# Annotation Type ResponseType
```java
@Target(value=METHOD)  
@Retention(value=RUNTIME)  
public @interface ResponseType  
```
The value of ResponseType annotation is a string value specifying the type of data contained in the response, the default `"HTML/TEXT"` is used.

The values supported by ResponseType annotation are the following:  

**`"NOTHING"`**  
&nbsp;&nbsp;&nbsp; The response is an empty string("").  

**`"JSON"`**  
&nbsp;&nbsp;&nbsp; The response is a stringified JavaScript object created by parsing the contents of data(result produced by a service) as JSON.  

**`"HTML/TEXT"`**  
&nbsp;&nbsp;&nbsp; The response is a string representing an object(result produced by a service) returned by a service.  

If the return type of a service is void then the value of ResponseType annotation is `"NOTHING"`.  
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
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\responseType.html.
> ### responseType.html
```html
<!DOCTYPE HTML>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Response Type</title>
<script>
function getJSONResponse()
{
var xmlHttpRequest=new XMLHttpRequest();
xmlHttpRequest.onreadystatechange=function(){
if(this.readyState==4 && this.status==200)
{
var responseString=this.responseText;
var responseJSON=JSON.parse(responseString);
alert("Response : "+responseJSON.value);
}
};
xmlHttpRequest.open("POST","/webservice/service/responseTypeExample/getDataAsJSON",true);
xmlHttpRequest.setRequestHeader("Content-type","x-www-form-urlencoded");
xmlHttpRequest.send();
}

function getStringResponse()
{
var xmlHttpRequest=new XMLHttpRequest();
xmlHttpRequest.onreadystatechange=function(){
if(this.readyState==4 && this.status==200)
{
alert("Response : "+this.responseText);
}
};
xmlHttpRequest.open("POST","/webservice/service/responseTypeExample/getDataAsString",true);
xmlHttpRequest.setRequestHeader("Content-type","x-www-form-urlencoded");
xmlHttpRequest.send();
}
</script>
</head>
<body>
<h1>@ResponseType annotation Examples</h1>
<form method="POST" action="/webservice/service/responseTypeExample/hello">
<button type="submit">Hello</button>
</form>
<br>
<form method="POST" action="/webservice/service/responseTypeExample/getString">
<button type="submit">Get a string</button>
</form>
<br>
<form>
<button type="button" onclick="getJSONResponse()">Send request and get response as a JSON</button>
</form>
<br>
<form>
<button type="button" onclick="getStringResponse()">Send request and get response as a string</button>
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
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\WEB-INF\classes\com\thinking\machines\examples\ResponseTypeExample.java.
> ### ResponseTypeExample.java
```java
package com.thinking.machines.examples;
import com.thinking.machines.webservice.annotation.*;
@Path("/responseTypeExample")
public class ResponseTypeExample
{
@Path("/hello")
@ResponseType("HTML/TEXT")
public void printHello()
{
System.out.println("Hello");
}
@Path("/getString")
@ResponseType("HTML/TEXT")
public String getString()
{
return "Cool";
}
@Path("/getDataAsJSON")
@ResponseType("JSON")
public Data getDataAsJSON()
{
Data data=new Data();
data.setValue("God is great");
return data;
}
@Path("/getDataAsString")
@ResponseType("HTML/TEXT")
public Data getDataAsString()
{
Data data=new Data();
data.setValue("God is great");
return data;
}
}
```
> To compile above code:
```
javac -classpath {path-to-tomcat-directory}\webapps\{web-application-name}\WEB-INF\classes;{path-to-tomcat-directory}\webapps\{web-application-name}\WEB-INF\lib\*;{path-to-tomcat-directory}\lib\*;. *.java
```
Now start tomcat server and open any browser (recommended google-chrome), in the url section type  
```
http://localhost:8080/{web-application-name}/responseType.html
```
Replace localhost by the IP address of the machine on which tomcat is running and replace 8080 by the port number on which it is listening.