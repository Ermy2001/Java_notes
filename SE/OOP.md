### Static vs Instance

| Concept           | Static                                                                                      | Instance                                                   |
| :---------------- | :------------------------------------------------------------------------------------------ | :--------------------------------------------------------- |
| **Field**         | Shared by all objects (one copy in memory), belongs to class, can be changed unless `final` | Separate copy per object, allocated when object is created |
| **Field Access**  | `ClassName.fieldName`                                                                       | `ObjectVariable.fieldName`                                 |
| **Method**        | Requires `static` keyword<br>Example: `Integer.parseInt("123")`                             | Called on an object<br>Example: `"hello".toUpperCase()`    |
| **Method Access** | `ClassName.methodName`                                                                      | `ObjectVariable.methodName`                                |

- **Method Overloading:** Declaring a method more than once with a different type or number of arguments.
- **Instantiating:** Creating an object of a class in memory and calling its constructor:
  ```java
  ClassName obj = new ClassName(args);
  ```

### Access Modifiers

| Modifier    | Access                                      |
| :---------- | :------------------------------------------ |
| `public`    | Any class, any package                      |
| `protected` | Same package + subclasses in other packages |
| *(default)* | Same package only (package-private)         |
| `private`   | Same class only                             |

> **Default field values:** `boolean` → `false`, numeric/`char` → `0`, references/`String` → `null`. (Local variables have **no** default value.)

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

### Inheritance

- `extends`: specifies the superclass (parent). **Single inheritance only** (one class).
- Child = subclass; Parent = superclass.
- Every class inherits from `Object` (`equals`, `hashCode`, `toString`, `clone`).
- **Overriding:** subclass defines a method with the same signature as parent:
  - completely different behavior, OR
  - calls `super.method()` and extends functionality.
- **Overloading vs Overriding:** overloading = same class, different params; overriding = subclass redefines parent method.

### Polymorphism & Typing

#### Polymorphism
- **Meaning:** "many forms" — the **same method call** behaves differently depending on the object's **runtime type**.
- Declared (compile-time) type must have a relationship with runtime type (via inheritance + overriding).
- Enables generic code: one declared type (e.g., `Movie`) can hold many runtime types (`Comedy`, `Adventure`, ...).

| Type | Mechanism | Resolved at | Example |
| :--- | :--- | :--- | :--- |
| **Runtime polymorphism** | Overriding | Runtime | `Animal a = new Dog(); a.sound();` |
| **Compile-time polymorphism** | Overloading | Compile-time | `print(int)` vs `print(String)` |

- **Benefits:** simpler code + easy extensibility.

#### Compile-time vs. Runtime Typing

| Concept | Meaning |
| :--- | :--- |
| **Compile-time type** | Declared type: left of `=`, return type, parameter type (or inferred by `var`) |
| **Runtime type** | Actual object created/returned at execution |

- **Assignability rule (inheritance):** A runtime instance can be assigned to its own type, a parent type, or any ancestor up to `java.lang.Object`.
- **Why differ?** Because of polymorphism.

#### `var` & Local Variable Type Inference (LVTI — Java 10+)

- `var`: contextual keyword; compiler infers the **compile-time type**.
- **Benefits:** readability, less boilerplate.
- **Restrictions (local variables only):**
  - ❌ Not for class fields
  - ❌ Not in method signatures (parameters / return type)
  - ❌ Not without assignment
  - ❌ Not assigned `null` literal

```java
var airplane = Movie.getMovie("C", "Airplane"); // inferred as Movie
var plane = new Comedy("Airplane");             // inferred as Comedy
```

#### Checking Runtime Type

**1. `getClass().getSimpleName()`**
```java
if (unknownObject.getClass().getSimpleName() == "Comedy") {
    Comedy c = (Comedy) unknownObject;
    c.watchComedy();
}
```

**2. `instanceof` Operator**
- Left: reference variable — Right: type name (no quotes) → returns `boolean`.
```java
if (unknownObject instanceof Adventure) {
    ((Adventure) unknownObject).watchAdventure();
}
```

**3. Pattern Matching for `instanceof` (Java 16+)**
```java
if (unknownObject instanceof ScienceFiction syfy) {
    syfy.watchScienceFiction(); // auto-typed, no cast needed
}
```

### Inheritance vs. Composition

| Aspect | Inheritance | Composition |
| :--- | :--- | :--- |
| Relationship | **IS A** | **HAS A** |
| Mechanism | `extends` | Pass parts (objects) via constructor |
| Example | `Dog` **is a** `Animal` | `PC` **has a** `Monitor`, `Motherboard`, `ComputerCase` |

- **Design tip:** Don't put attributes that don't fit all subclasses in the parent (e.g., `DigitalProduct` doesn't need `width/height/depth`). Put them in a separate `Dimensions` class and use **HAS A** only where needed.

### Why Composition is Preferred over Inheritance

| Reason | Explanation |
| :--- | :--- |
| **More flexible** | Add/remove parts with less downstream impact |
| **Reuse outside hierarchy** | Share behavior via components instead of forcing parent-child inheritance |
| **Preserves encapsulation** | Inheritance may force subclasses to access parent state/behavior directly |
| **Avoids bloated subclasses** | Hierarchy changes affect all subclasses; a subclass may inherit unneeded functionality |

### Encapsulation & Hiding Parts

- **Encapsulation:** Hiding internal data (`private` fields) and exposing controlled access via public methods; protects object state from invalid changes.
- **"Public interface" (not Java `interface` keyword):** The public members/methods exposed to calling code; everything else is internal/private.
- **Getter / Setter:** `getX()` returns a `private` field; `setX()` sets it (can validate before assigning). Use setters **sparingly** — only when needed.

#### Benefits
- **Black box:** internal changes don't affect outside code.
- **Full control:** class keeps control over its data.
- **Guards rules:** prevents calling code from bypassing constraints.
- **Valid state:** new instances are always initialized with valid data.

#### Composition, Encapsulation & Factory Method

- **Encapsulate how objects & parts are created:**
  - **Composition (`HAS A`):** pass parts via constructor (enforces valid initialization).
  - **Delegation (Hiding parts):** don't expose internal objects via getters — expose high-level methods instead (`car.start()` ✅ vs `car.getEngine().ignite()` ❌).
  - **Factory Method:** hide *which* class is instantiated by using a creation method instead of `new`.

```java
class Car {
    private final Engine engine;                  // 1. hidden part (composition)

    Car(Engine engine) { this.engine = engine; }  // 2. valid init via constructor

    public void start() {                         // 3. high-level public interface
        engine.ignite();                          //    delegates internally (no getEngine())
    }
}

// Factory Method: hides creation logic / picks concrete subclass at runtime
Animal a = AnimalFactory.create("dog");           // instead of: new Dog()
```

- **Why Factory over `new`?**
  - Hides creation logic & can return an interface/superclass based on input.
  - Easy to extend with new subclasses without changing caller code.
  - (`new` always creates one exact class; Factory decides the concrete class at runtime.)
#### Encapsulation Principles
1. Create constructors for valid initialization.
2. Make fields `private`.
3. Use setters sparingly / only as needed.
4. Expose only methods that calling code actually needs.