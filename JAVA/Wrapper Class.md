---
tags:
  - java
  - core-java
  - oop
  - datatypes
created: 2026-12-21
topic: Wrapper Classes in Java
---
# Wrapper Classes in Java

> [!abstract] Definition
> A **Wrapper Class** in Java is a built-in class (in the `java.lang` package) that wraps or converts a **primitive data type** (like `int`, `char`, `double`) into a **Java Object**.

---

## 1. Why Do We Need Wrapper Classes?

Java is not 100% object-oriented because it supports 8 primitive data types for performance. However, many core Java features **only work with objects**:

- **Collections & Generics:** Data structures like [[ArrayList]], `HashMap`, and `HashSet` cannot store primitives (`ArrayList<int>` throws a compile-time error; you must use `ArrayList<Integer>`).
- **Null Representation:** Primitives cannot hold `null` (`int a = null` is invalid), whereas wrapper objects can (`Integer a = null`), which is essential for database fields and optional values.
- **Built-in Utility Methods:** Wrapper classes provide helpful static methods for parsing and type conversion (e.g., `Integer.parseInt("123")`, `Character.isDigit('5')`).
- **Multithreading & Serialization:** Synchronization locks and object serialization require objects rather than raw primitives.

---

## 2. Primitive Types vs. Wrapper Classes

| Primitive Type | Wrapper Class | Superclass | Default Value (Primitive) | Default Value (Wrapper) |
| :--- | :--- | :--- | :--- | :--- |
| `byte` | `Byte` | `Number` | `0` | `null` |
| `short` | `Short` | `Number` | `0` | `null` |
| `int` | `Integer` | `Number` | `0` | `null` |
| `long` | `Long` | `Number` | `0L` | `null` |
| `float` | `Float` | `Number` | `0.0f` | `null` |
| `double` | `Double` | `Number` | `0.0d` | `null` |
| `char` | `Character` | `Object` | `'\u0000'` | `null` |
| `boolean` | `Boolean` | `Object` | `false` | `null` |

> [!note] Class Hierarchy
> Numeric wrapper classes (`Byte`, `Short`, `Integer`, `Long`, `Float`, `Double`) extend the abstract `Number` class, while `Character` and `Boolean` directly extend `Object`.

---

## 3. Architecture & Conversion Diagram

```mermaid
flowchart LR
    subgraph Primitive["Primitive World (Stack Memory)"]
        P["int num = 10"]
    end

    subgraph ObjectWorld["Object World (Heap Memory)"]
        W["Integer obj = 10"]
        C["Collections / Generics<br/>ArrayList&lt;Integer&gt;"]
    end

    P -- "Autoboxing<br/>(Integer.valueOf(num))" --> W
    W -- "Unboxing<br/>(obj.intValue())" --> P
    W <--> C

    style Primitive fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style ObjectWorld fill:#1e293b,stroke:#a855f7,stroke-width:2px,color:#f8fafc
```

---

## 4. Autoboxing and Unboxing

Introduced in **Java 5**, the compiler automatically converts between primitives and wrapper objects behind the scenes.

### A. Autoboxing (`Primitive → Wrapper Object`)
Automatic conversion of a primitive value into an object of its corresponding wrapper class.

```java
int num = 42;

// Autoboxing: Compiler converts this to Integer.valueOf(num)
Integer boxedNum = num;

System.out.println("Boxed Object: " + boxedNum); // Output: 42
```

### B. Unboxing (`Wrapper Object → Primitive`)
Automatic conversion of a wrapper object back into its corresponding primitive type.

```java
Integer boxedNum = 99;

// Unboxing: Compiler converts this to boxedNum.intValue()
int unboxedNum = boxedNum;

System.out.println("Unboxed Primitive: " + unboxedNum); // Output: 99
```

---

## 5. Practical Code Examples

### Example 1: Using Collections (`ArrayList`)
```java
import java.util.ArrayList;

public class WrapperCollectionDemo {
    public static void main(String[] args) {
        // ArrayList<int> list = new ArrayList<>(); // ❌ Compile-time error!
        ArrayList<Integer> scores = new ArrayList<>(); // ✅ Requires Wrapper Class

        // Autoboxing happens automatically when adding int literals
        scores.add(85);
        scores.add(92);

        // Unboxing happens automatically when assigning to int
        int firstScore = scores.get(0);
        System.out.println("First Score: " + firstScore); // Output: 85
    }
}
```

### Example 2: Utility Methods & Type Casting
```java
public class WrapperUtilityDemo {
    public static void main(String[] args) {
        String priceText = "250";

        // 1. String -> Primitive int
        int pricePrimitive = Integer.parseInt(priceText);

        // 2. String -> Integer Object
        Integer priceObject = Integer.valueOf(priceText);

        // 3. Primitive/Object -> String
        String backToString = Integer.toString(pricePrimitive);

        // 4. Character checks
        char ch = 'A';
        System.out.println("Is Letter? " + Character.isLetter(ch)); // true
        System.out.println("Total: " + (pricePrimitive + 50));      // 300
    }
}
```

---

## 6. Common Interview Traps & Best Practices

> [!warning] Trap 1: `NullPointerException` during Unboxing
> If a wrapper reference is `null` and Java attempts to unbox it into a primitive, it throws a `NullPointerException` at runtime.
> ```java
> Integer count = null;
> int value = count; // ❌ Throws NullPointerException!
> ```

> [!warning] Trap 2: Comparing Wrapper Objects (`==` vs `.equals()`)
> - `==` compares **memory addresses (references)**, not values.
> - Java caches `Integer` objects in the range **`-128` to `127`**. Inside this range, `==` returns `true`, but outside it, `==` returns `false`.
> ```java
> Integer a = 100, b = 100;
> System.out.println(a == b);      // true (Cached in Integer Pool)
>
> Integer x = 200, y = 200;
> System.out.println(x == y);      // false (Two separate objects on Heap)
> System.out.println(x.equals(y)); // ✅ true (Always use .equals() for values)
> ```

> [!tip] Performance Tip
> Wrapper objects take more memory than primitives (an `int` takes **4 bytes**, whereas an `Integer` object takes **16 bytes** on a 64-bit JVM). Prefer primitives inside heavy loops and mathematical computations.

---

## Related Notes
- [[Primitive Data Types]]
- [[Type Casting]]
- [[Collections Framework]]
Wrapper-Classes-in-Java.md
Displaying Wrapper-Classes-in-Java.md.