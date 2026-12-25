
| Concept           | Static                                                                                      | Instance                                                   |
| :---------------- | :------------------------------------------------------------------------------------------ | :--------------------------------------------------------- |
| **Field**         | Shared by all objects (one copy in memory), belongs to class, can be changed unless `final` | Separate copy per object, allocated when object is created |
| **Field Access**  | `ClassName.fieldName`                                                                       | `ObjectVariable.fieldName`                                 |
| **Method**        | Requires `static` keyword<br>Example: `Integer.parseInt("123")`                             | Called on an object<br>Example: `"hello".toUpperCase()`    |
| **Method Access** | `ClassName.methodName`                                                                      | `ObjectVariable.methodName`                                |

- **Method Overloading:** Declaring a method more than once with a different type or number of arguments.
_________________________________________
- **Instantiating:** Creating an object of a class in memory and calling its constructor.
```java
ClassName obj = new ClassName(args);
```
__________________________________