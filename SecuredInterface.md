### com.thinking.machines.webservice.interfaces
# Interface SecuredInterface
```java
public interface SecuredInterface
```
Guidelines for the class whose name will be given as the value of [@Secured annotation](../@Secured-Annotation).

## Method Summary
| Type  | Method | 
| :---: | :---: |
| java.lang.Object  | [ifNotProcessed](#ifNotProcessed)()  |
| boolean | [process](#process)(javax.servlet.http.HttpServletRequest request, javax.servlet.http.HttpSession session, javax.servlet.ServletContext servletContext)  |

## Method Detail
### ifNotProcessed
> public java.lang.Object ifNotProcessed()

&nbsp;&nbsp;&nbsp; **Returns:**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; TODO

### process
> public boolean process(javax.servlet.http.HttpServletRequest request, javax.servlet.http.HttpSession session, javax.servlet.ServletContext servletContext)

&nbsp;&nbsp;&nbsp; **Parameters:**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; request - the request object that is passed to the servlet.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; session - the current session associated with this request.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; servletContext - the context in which the servlet is running.

&nbsp;&nbsp;&nbsp; **Returns:**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; TODO