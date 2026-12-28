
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
## OOP

### Access Modifiers

| Modifier | Access |
| :--- | :--- |
| `public` | Any class, any package |
| `protected` | Same package + subclasses in other packages |
| *(default)* | Same package only (package-private) |
| `private` | Same class only |

> **Default field values:** `boolean` → `false`, numeric/`char` → `0`, references/`String` → `null`. (Local variables have **no** default value.)

### Encapsulation & Getters / Setters

- **Encapsulation:** hiding internal data (`private` fields) and exposing controlled access via public methods; protects object state from invalid changes.
- **Getter:** returns a `private` field value (`getX()`).
- **Setter:** sets a `private` field value (`setX()`), can validate data before assigning.
- **Purpose:** control and protect access to private fields.

### Constructors

- **Default constructor:** auto-generated **only** if no constructors are declared (no-args).
- If any constructor is declared → default constructor is **not** provided.
- **Overloading:** multiple constructors with different number, type, or order of parameters.

#### `this` vs `super` (Keywords)

| Keyword | Refers to | Notes |
| :--- | :--- | :--- |
| `this` | Current object/instance | Required when parameter name == field name (`this.x = x`); optional in getters; **not allowed** in `static` context |
| `super` | Parent class members | `super.method()` calls overridden parent method |

#### `this()` vs `super()` (Constructor Calls)

| Call | Calls | Notes |
| :--- | :--- | :--- |
| `this(args)` | Another constructor in the **same** class | Constructor chaining; reduces duplicate code |
| `super(args)` | Constructor of the **parent** class | Initializes parent fields |

**Rules:**
- Both `this()` and `super()` must be the **first statement** in a constructor.
- A constructor can use `this()` **or** `super()`, **never both**.
- If `super()` is omitted, compiler inserts default `super()` (no-args). If parent has no no-args constructor → must explicitly call `super(args)`.

### Inheritance & Polymorphism

- `extends`: specifies the superclass (parent). **Single inheritance only** (one class).
- Child = subclass; Parent = superclass.
- Every class inherits from `Object` (`equals`, `hashCode`, `toString`, `clone`).
- **Overriding:** subclass defines a method with the same signature as parent:
  - completely different behavior, OR
  - calls `super.method()` and extends functionality.
- **Overloading vs Overriding:** overloading = same class, different params; overriding = subclass redefines parent method.

#### Polymorphism
> **Meaning:** "many forms" — the **same method call** behaves differently depending on the **actual object** at runtime.

- **Runtime polymorphism (Overriding):**
  ```java
  Animal a = new Dog(); // parent reference -> child object
  a.sound();            // calls Dog's sound() ("woof"), not Animal's
  ```
- **Compile-time polymorphism (Overloading):** same method name, different parameters.
- **Benefits:** simpler code + easy extensibility (add new subclasses without changing caller code).

