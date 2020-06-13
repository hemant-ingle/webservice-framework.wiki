### com.thinking.machines.webservice.annotation
# @<annotation-name> annotation
@Target(value=METHOD)  
@Retention(value=RUNTIME)  
public @interface RequestFile  

<annotaion-description>

## Example
**Path:**  
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\requestFile.html.
> ### requestFile.html
```html
<!DOCTYPE HTML>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Request File</title>
</head>
<body>
<h1>@RequestFile Examples</h1>
<form method="POST" enctype="multipart/form-data" action="/webservice/service/requestFileExample/getFiles">
<h3>Upload a single file</h3>
<input type="file" name="fn1"><br><br>
<button type="submit">Upload</button>
</form>
<form method="POST" enctype="multipart/form-data" action="/webservice/service/requestFileExample/getFiles">
<h3>Upload multiple files</h3>
<input type="file" name="fn2" multiple><br><br>
<button type="submit">Upload</button>
</form>
</body>
</html>
```
**Path:**  
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\WEB-INF\classes\serviceConfiguration.conf.
> ### serviceConfiguration.conf
```json
{"packages":["com.thinking.machines.examples"]}
```
**Path:**  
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
**Path:**  
&nbsp; _{path-to-tomcat-directory}_\webapps\\_{web-application-name}_\WEB-INF\classes\com\thinking\machines\examples\RequestFileExample.java.
> ### RequestFileExample.java
```java
package com.thinking.machines.examples;
import com.thinking.machines.webservice.annotation.*;
import java.io.*;
@Path("/requestFileExample")
public class RequestFileExample
{
@Path("/getFiles")
@RequestFile
@ResponseType("HTML/TEXT")
public String requestFile(File[] f)
{
String s="Number Of file(s) : "+f.length+"\n";
for(int i=0;i<f.length;i++) s=s+f[i].toPath()+"\n";
return s;
}
}
```
> To compile above code:
```
javac -classpath {path-to-tomcat-directory}\webapps\{web-application-name}\WEB-INF\classes;{path-to-tomcat-directory}\webapps\{web-application-name}\WEB-INF\lib\*;{path-to-tomcat-directory}\lib\*;. *.java
```
Now start tomcat server and open any browser (recommended google-chrome), in the url section type  
```
http://localhost:8080/{web-application-name}/requestFile.html
```
Replace localhost by the IP address of the machine on which tomcat is running and replace 8080 by the port number on which it is listening.