### com.thinking.machines.webservice.annotation
# @Path annotation
@Target({value=TYPE,value=METHOD})  
@Retention(value=RUNTIME)  
public @interface Path

The value of Path annotation is used by the framework to map url-pattern which is produced after concatenating the value of Path annotation applied to a class and its method.

## Element Summary
| Type  | Element and Description | 
| :---: | :---: |
| java.lang.String  | [value](#value)  |

## Element Details
### value
> public java.lang.String value

**Default:**  
""

## Example
