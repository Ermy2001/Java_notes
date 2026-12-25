
Primitive data types are only placeholders in memory for data, but you can only call methods on Wrappers.

| Primitive | Wrapper   | Suffix               | bits | Size / Range (`+` / `-`)           |
| --------- | --------- | -------------------- | ---- | ---------------------------------- |
| byte      | Byte      |                      | 8    | -128 to 127                        |
| short     | Short     |                      | 16   | -32_768 to 32_767                  |
| int       | Integer   | 100                  | 32   | -2_147_483_648 to 2_147_483_647    |
| long      | Long      | 100L - 100l          | 64   | -9_223_372_036_854_775_808 to ...  |
| float     | Float     | 5.2F - 5.2f - 5f -5F | 32   | 1.4E-45 to 3.4028235E38            |
| double    | Double    | 5.2 - 5D - 5d        | 64   | 4.9E-324 to 1.7976931348623157E308 |
| boolean   | Boolean   |                      |      |                                    |
| char      | Character | 'C' – '\uUNICODE'    | 16   | Single character                   |
|           | String    | "hi"                 |      |                                    |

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
