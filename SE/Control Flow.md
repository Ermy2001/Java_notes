`CMD> java -version`
## Ternary Operation
`variable = (condition) ? valueIfTrue : valueIfFalse;`       *(معادل `if ? then : else`)*
___________________________
## switch (Old vs New)

| Old `switch` | New `switch` (Java 14+) |
| :--- | :--- |
| <pre>switch( value ) {<br>  case x:<br>    // Code for value == x<br>    break;<br>  case y: case z:<br>    // Code for value == y or z<br>    break;<br>  default:<br>    // Code for value not equal to x, y, or z<br>}</pre> | <pre>switch( value ) {<br>  case x -> // Code for value == x ;<br>  case y, z -> // Code for value == y or z ;<br>  case q -> {<br>    // Code for value == q ;<br>    // yield something;<br>  }<br>  default -> // Code for value not equal other;<br>}</pre> |

> **Note:** `yield` is like `return` in the new `switch`, but it must be inside `{ }` curly brackets.
____________________________
## Loops

```java
for ( init ; condition ; increment ) { /* statements */ }

while ( expression ) { /* statements */ }

do { /* statements */ } while ( expression );
```
## Exception Handling

```java
try {
    // risky statements
} catch (Exception e) {
    // handle exception
    }
```
