
Primitive data types are only placeholders in memory for data, but you can only call methods on Wrappers.

| Primitive | Wrapper   | Suffix               | bits | Size / Range (`+` / `-`)           | Default  |
| --------- | --------- | -------------------- | ---- | ---------------------------------- | -------- |
| byte      | Byte      |                      | 8    | -128 to 127                        | 0        |
| short     | Short     |                      | 16   | -32_768 to 32_767                  | 0        |
| int       | Integer   | 100                  | 32   | -2_147_483_648 to 2_147_483_647    | 0        |
| long      | Long      | 100L - 100l          | 64   | -9_223_372_036_854_775_808 to ...  | 0L       |
| float     | Float     | 5.2F - 5.2f - 5f -5F | 32   | 1.4E-45 to 3.4028235E38            | 0.0f     |
| double    | Double    | 5.2 - 5D - 5d        | 64   | 4.9E-324 to 1.7976931348623157E308 | 0.0d     |
| boolean   | Boolean   |                      |      |                                    | false    |
| char      | Character | 'C' – '\uUNICODE'    | 16   | Single character                   | '\u0000' |
|           | String    | "hi"                 |      |                                    | null     |

> **Overflow / Underflow:** data wraps around and continues processing.
_________________________________
### Casting
`bigger data types --> smaller data types` → `(float) (56D) --> 56f`

```java
byte newBy = (Byte.MIN_VALUE / 2);         // compile-time ERROR: possible lossy conversion
byte newBy = (byte) (Byte.MIN_VALUE / 2);  // OK: explicit cast tells Java it'll be a byte
```

### Parsing
`String --> Double & Integer`

```java
int myInt = Integer.parseInt(String);
double myDouble = Double.parseDouble(String);
```

### Arithmetic Result Type
```java
5 / 2 = 2         // int result
5f / 2f = 5.0 / 2 = 2.5   // float & double result
```

### Increment & Compound Assignment

| Operator                          | Example        |
| --------------------------------- | -------------- |
| Postfix Increment                 | `result++;`    |
| Compound Assignment with `+` sign | `result += x;` |

### POJO / Bean / DTO / Record

| Term | Description |
| :--- | :--- |
| **POJO** | Plain Old Java Object — mostly fields + getters/setters, used to hold/pass data |
| **JavaBean** | POJO + extra rules |
| **Entity** | POJO mirroring a DB entity |
| **DTO** | Data Transfer Object — data-only model |

**Record (Java 16+):**
- Immutable data class; fields are `private final`
- Syntax: `record Student(String id, String name) {}`
- Auto-generates: constructor, `toString()`, accessor with same name (`id()`, not `getId()`)
- No setters (immutable by design)

### printf Specifiers

| Specifier | Type | Description |
| :--- | :--- | :--- |
| `%b` | boolean | `false` if `null`, else `true` / `valueOf` |
| `%h` | general | hex of `hashCode()` |
| `%s` | general | `toString()` / `formatTo()` |
| `%c` | char | Unicode character |
| `%d` `%o` `%x` | integral | decimal / octal / hex |
| `%e` `%f` `%g` | floating | scientific / decimal / general |
| `%t` | date/time | date/time conversion |
| `%%` `%n` | misc | literal `%` / platform newline |

```java
System.out.printf("Age = %d, Year = %d%n", age, year);
```

### String Methods

| Method                                     | Description                                    |
| :----------------------------------------- | :--------------------------------------------- |
| `indent(n)`                                | add/remove spaces in multi-line text (JDK 15)  |
| `strip` / `stripLeading` / `stripTrailing` | like `trim`, supports more whitespace (JDK 11) |
| `trim()`                                   | removes leading/trailing whitespace            |
| `toLowerCase()` / `toUpperCase()`          | case conversion                                |
| `concat(s)`                                | same as `+`                                    |
| `join(delim, ...)`                         | join strings with delimiter                    |
| `repeat(n)`                                | repeat string `n` times                        |
| `replace` / `replaceAll` / `replaceFirst`  | replace chars/strings                          |
| `substring` / `subSequence`                | part of string by start/end index              |
|                                            |                                                |

### String vs StringBuilder

| String (Immutable) | StringBuilder (Mutable) |
| :--- | :--- |
| Methods create a **new** object in memory | Methods modify in place and return **self-reference** |
| Better for keys / shared values | Faster for frequent concatenation |