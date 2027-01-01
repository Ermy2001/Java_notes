### Arrays

- Fixed-size, same-type sequence (any primitive or class), 0-indexed (`0` to `length - 1`).
- `arr.length` is a field (no parentheses).

```java
int[] arr;                   // Declaration (preferred; or int arr[];) — no size
int[] arr = new int[10];     // Instantiation (size required; NO () -> compile error)

int[] a = {1, 2, 3};         // Anonymous array / initializer
int[] b = new int[]{5, 4, 3}; // Equivalent explicit form
```

> **Default values:** When created with `new` (no initializer), array elements get their type's default:
> `int[]` → `0`, `boolean[]` → `false`, `String[]`/objects → `null`.  
> *(Local variables have no default value.)*
### Loops & Print

- **Enhanced for (for-each):** `for (int x : arr) { ... }` — uses colon `:`, not semicolon.
- **Print 1D:** `Arrays.toString(arr)`
- **Print multi-D:** `Arrays.deepToString(arr)`

### `java.util.Arrays` Helpers

```java
Arrays.sort(arr);
Arrays.fill(arr, val);
Arrays.copyOf(arr, len);   // returns a new copy
Arrays.equals(a, b);
```

### Searching

- **Linear / Sequential:** checks elements one by one; inefficient if already sorted.
- **Interval / Binary search:** repeatedly splits intervals in half.
- **`Arrays.binarySearch(arr, key)` rules:**
  - Array **must be sorted**.
  - Elements must be **comparable** (same type).
  - Duplicates → no guarantee which index is returned (not necessarily first).
  - Returns the match index if found, or `-1` if no match.

### Two-Dimensional & Multi-Dimensional Arrays

- **Array of arrays:** `int[][] a = {{1, 2, 3}, {4, 5}};` (inner arrays can have different lengths → jagged).
- **Alternative declaration:** `int[] myArr[];`
- **Partial init (outer size only):** `new int[3][]` → 3 `null` rows; assign inner arrays later.
- **Full init:** `new int[4][4]`.
- **Mixed types/dimensions:** `Object[] multi = new Object[3];` can hold 1D, 2D, 3D arrays.
- **Looping 2D:** outer loop gets `int[] row`, inner loop gets elements.

```java
int[][] a = new int[3][];              // partial init
a[0] = new int[]{10, 20, 30};          // assign row
a[1][1] = 50;                          // access/update element

for (int[] row : a) {                  // outer: inner array
    for (int x : row) { ... }          // inner: elements
}
```

### Reference vs Value Types

- Array variable is a **reference**: `int[] b = a;` → `b` points to the **same** array.
- Array of objects → each element is **also a reference** (extra level of indirection).

### Varargs (Variable Arguments)

- `String... args` is equivalent to `String[] args`.
- Accepts **0, 1, or many** arguments → packed into an array.
- **Rules:** Only **one** varargs per method; must be the **last** parameter.
- Related: `str.split(regex)` → `String[]`, `"x".repeat(n)`, `String.join(delim, arr)`.