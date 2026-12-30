
---
# 📌 Topic 01: Programming Languages & Paradigms

## 1. Core Concept
> **Programming Language:** A formal set of instructions used to communicate with a computer machine to perform a specific or particular task.

Computers only understand electrical signals represented as binary (`0` and `1`). Programming languages act as a bridge between human logic and machine hardware.

### Levels of Programming Languages

1. **Low-Level Language (Machine / Binary Language)**
   * Instructions are written purely using `0`'s and `1`'s.
   * **Pros:** Directly understood by the CPU; fastest execution.
   * **Cons:** Extremely hard for humans to write, read, or debug; machine-dependent.

2. **Mid-Level Language (Assembly Language)**
   * Instructions are written using English-like short keywords called **mnemonics** (e.g., `ADD`, `SUB`, `MOV`).
   * Requires a translator software called an **Assembler** to convert the instruction set into machine-understandable binary.

```mermaid
flowchart LR
    A["Instruction Set<br/>(ADD, SUB, MOV)"] --> B["Assembler<br/>(Translator)"] --> C["Machine<br/>(0s and 1s)"]
```

3. **High-Level Programming Language (HLPL)**
   * Written using human-readable English words and mathematical symbols.
   * Easily understood by developers to write, maintain, and debug code.
   * Uses a **Compiler**, an **Interpreter**, or **both** to convert high-level code into machine-understandable language.

```mermaid
flowchart TD
    A["High-Level Programming Language (HLPL)"] --> B["Compiler / Interpreter"] --> C["Machine Code"]
    A --> D["Procedure-Oriented Programming (POP)<br/>Examples: C, Fortran"]
    A --> E["Object-Oriented Programming (OOP)<br/>Examples: C++, Java, Python, JS, PHP, C#"]
```

### POP vs. OOP Comparison

| Feature | Procedure-Oriented (POP) | Object-Oriented (OOP) |
| :--- | :--- | :--- |
| **Core Focus** | Functions / Procedures (step-by-step actions) | Objects & Data (real-world entities) |
| **Data Security** | Less secure (data moves freely between functions) | Highly secure (data hiding via encapsulation) |
| **Approach** | Top-Down approach | Bottom-Up approach |
| **Examples** | C, Fortran, Pascal | Java, C++, Python, C# |

---

## 🎯 Topic 01 — Mock Interview Q&A Bank

**Q1. What is a programming language in one simple line?**
> It is a set of instructions used to communicate with a machine to perform a specific task.

**Q2. Why can't a computer directly execute High-Level Language code?**
> A computer processor only understands binary (`0`s and `1`s). High-level code must first be translated into machine code using a compiler or an interpreter.

**Q3. What is the difference between an Assembler, a Compiler, and an Interpreter?**
> * **Assembler:** Converts Assembly language (`ADD`, `MOV`) into machine code.
> * **Compiler:** Translates the *entire* high-level source file into intermediate/machine code all at once before execution.
> * **Interpreter:** Translates and executes code *line-by-line* at runtime.

**Q4. Is C an Object-Oriented language? Why do we categorize languages into POP and OOP?**
> No, `C` is a Procedure-Oriented language. We categorize them based on how a program is structured: POP breaks a problem into functions/procedures, whereas OOP organizes software around real-world objects that combine data and behavior.

---
---

# 📌 Topic 02: Introduction to Java & Its Features

## 1. Core Concept & History
* **Definition:** Java is a **High-Level, Object-Oriented, Compiled, and Interpreted** programming language.
* **Created By:** **James Gosling** and his team at **Sun Microsystems** in **1995**.
* **Current Owner:** **Oracle Corporation** (acquired Sun Microsystems in 2010).
* **Core Motto:** **WORA** — *Write Once, Run Anywhere*.

## 2. The 8 Key Features of Java

1. **Simple:**
   * Easy to learn for anyone familiar with `C` or `C++`.
   * Removes complex, error-prone features like explicit pointers, operator overloading, and manual memory deallocation.
2. **Platform Independent:**
   * Java code compiled on one Operating System (e.g., Windows) can run on any other OS (e.g., Linux, macOS) without rewriting or recompiling.
3. **Object-Oriented:**
   * Everything in Java revolves around classes and objects (except primitive data types), supporting Abstraction, Encapsulation, Inheritance, and Polymorphism.
4. **Architecture Neutral:**
   * The memory size of primitive data types stays identical regardless of the underlying CPU or OS architecture (32-bit vs. 64-bit).
   * **Example:** In `C/C++`, `int` takes `2 bytes` on a 32-bit system and `4 bytes` on a 64-bit system. In **Java**, `int` is always **4 bytes** on both.
5. **Portability:**
   * Because Java produces architecture-neutral `.class` bytecode, you can carry that bytecode file to any machine and run it immediately.
6. **Scalability:**
   * Java applications can smoothly scale from small Android apps to massive enterprise banking systems handling millions of requests.
7. **Robust (Strong & Reliable):**
   * Java reduces runtime crashes through two core mechanisms:
     1. **Strong Memory Management:** Automatic **Garbage Collection** frees unused memory.
     2. **Exception Handling:** Structured `try-catch-finally` blocks handle runtime errors gracefully.
8. **Secured:**
   * Unlike C/C++ programs that interact directly with the OS, Java programs run inside a dedicated, isolated sandbox environment called the **JRE** (Java Runtime Environment), preventing unauthorized memory access.

```mermaid
flowchart TB
    subgraph OS ["Operating System (Windows / Linux / Mac)"]
        subgraph JRE ["JRE (Isolated & Secure Runtime Sandbox)"]
            App["Running Java Application"]
        end
    end
```

---

## 🎯 Topic 02 — Mock Interview Q&A Bank

**Q1. Who developed Java, when, and who owns it today?**
> Java was developed in **1995** by **James Gosling** at **Sun Microsystems**. Its current owner is **Oracle**.

**Q2. What does WORA stand for, and what does it mean?**
> **WORA** stands for **Write Once, Run Anywhere**. It means you can write and compile a Java program on one operating system (like Windows) and run the resulting bytecode on any other operating system (like Linux or Mac) without recompiling.

**Q3. How is "Architecture Neutral" different from "Platform Independent"?**
> * **Platform Independent** means the compiled `.class` file runs on any OS (Windows, Mac, Linux).
> * **Architecture Neutral** means the language specification itself does not change across hardware architectures—for example, `int` is strictly `4 bytes` on both 32-bit and 64-bit systems.

**Q4. Why is Java called a "Robust" language?**
> Robust means strong and reliable. Java achieves this through **automatic memory management (Garbage Collection)**, **strong compile-time type checking**, **no explicit pointers**, and **built-in Exception Handling**.

**Q5. How does Java ensure security during execution?**
> Java programs do not run directly on top of the Operating System. Instead, they execute inside a secure, isolated environment called the **JRE**, which verifies bytecode and blocks unauthorized access to system memory.

**Q6. Is Java 100% Object-Oriented?**
> Technically, **no**, because Java supports 8 primitive data types (`int`, `char`, `boolean`, etc.) that are not objects. However, for all practical software design purposes, it is treated as an Object-Oriented language.

---
---

# 📌 Topic 03: Java Structure, Source Files & Platform Independence

## 1. Top-Level Structure of Java
Every Java program must wrap its code inside one of three top-level components:
1. `class` *(most common)*
2. `interface`
3. `enum`

## 2. Source File Rules
> **Source File:** A plain text file containing human-readable high-level Java source code.
* Every Java source file **must** be saved with the `.java` extension (e.g., `Demo.java`).

```java
// File Name: Demo.java
class Demo {
    // High-level source code goes here
}
```

## 3. How Platform Independence Works (End-to-End Workflow)
Java is **not** platform-independent because of the JVM alone—it is platform-independent because of the combination of **Bytecode** and **platform-specific JVMs**.

```mermaid
flowchart LR
    OS1["Windows OS"] --> SRC["Demo.java<br/>(Source Code)"]
    SRC -- "1. Compilation (javac)" --> BC["Demo.class<br/>(Platform-Independent Bytecode)"]
    BC -- "2. Interpretation" --> JVM1["Windows JVM"] --> W["Runs on Windows"]
    BC -- "2. Interpretation" --> JVM2["Linux JVM"] --> L["Runs on Linux"]
    BC -- "2. Interpretation" --> JVM3["Mac JVM"] --> M["Runs on Mac"]
```

### Step-by-Step Code Workflow
1. **Write Code:** You write high-level code in `Demo.java`.
2. **Compile (`javac Demo.java`):**
   * The **Java Compiler (`javac`)** checks syntax and semantics.
   * If there are zero errors, it generates a **Class File** named `Demo.class`.
   * Inside `Demo.class` is **Bytecode**—an intermediate, optimized instruction set that neither humans nor the OS CPU can read directly.
3. **Execute (`java Demo`):**
   * You share `Demo.class` with any OS.
   * The local **JVM** on that OS translates the bytecode into native machine code for that specific hardware.

> **🌍 Real-World Analogy:** Think of **Bytecode (`.class`)** as a universal PDF file, and the **JVM** as a PDF Reader app. You create the PDF on Windows and send it to a Mac and an Android phone. The PDF file itself never changes, and each device opens it using its own OS-specific PDF Reader.

---

## 🎯 Topic 03 — Mock Interview Q&A Bank

**Q1. What are the three components used to create a top-level structure in Java?**
> `class`, `interface`, and `enum`.

**Q2. What is Bytecode, and who creates it?**
> Bytecode is an intermediate, platform-independent code generated by the **Java Compiler (`javac`)** after successfully compiling a `.java` source file. It is stored inside a `.class` file.

**Q3. Is the JVM platform-independent or platform-dependent?**
> **Tricky Question! The JVM is platform-dependent.** Windows has its own JVM, Linux has its own JVM, and Mac has its own JVM. Java *code* (Bytecode) is platform-independent precisely because each OS has a custom JVM built to translate that bytecode for its specific hardware.

**Q4. What are the exact commands to compile and run a file named `Demo.java`?**
> * **Compile:** `javac Demo.java` *(requires `.java` extension)*
> * **Execute:** `java Demo` *(uses the class name **without** the `.class` extension)*

**Q5. What happens if you run `java Demo.class` instead of `java Demo`?**
> The JVM will throw a `ClassNotFoundException` or `NoClassDefFoundError` because the `java` command expects a **class name**, not a filename, and looks for a package named `Demo` containing a class named `class`.

---
---

# 📌 Topic 04: JDK, JRE & JVM Internal Architecture

## 1. Visual Architecture Hierarchy

```mermaid
flowchart TB
    subgraph JDK ["Java Development Kit (JDK) — For Developers"]
        Tools["Development Tools<br/>(javac, java, jar, javadoc)"]
        subgraph JRE ["Java Runtime Environment (JRE) — For Running Apps"]
            Libs["Built-in Java Libraries<br/>(String, Math, Collections, etc.)"]
            subgraph JVM ["Java Virtual Machine (JVM) — Execution Engine"]
                CL["Class Loader"]
                INT["Interpreter"]
                JIT["JIT Compiler"]
                GC["Garbage Collector"]
                TS["Thread Scheduler"]
            end
        end
    end
```

## 2. Component Breakdown

### A. JDK (Java Development Kit)
* **Purpose:** Complete software kit needed by programmers to **write, compile, debug, and run** Java applications.
* **Formula:** `JDK = JRE + Development Tools (javac, java, etc.)`

### B. JRE (Java Runtime Environment)
* **Purpose:** Software package needed by end-users only to **run** already-compiled Java applications.
* **Formula:** `JRE = JVM + Java Built-in Libraries`

### C. JVM (Java Virtual Machine)
* **Purpose:** The core engine inside the JRE responsible for loading, verifying, and executing Java bytecode.

#### Key Internal Components of the JVM:
1. **Class Loader:**
   * Responsible for loading `.class` files from secondary storage (**ROM / Hard Disk**) into primary memory (**RAM**) so the program can execute.
   ```mermaid
   flowchart LR
       ROM["ROM / Hard Disk<br/>(Secondary Storage: Demo.class)"] -- "Class Loader Loads Code" --> RAM["RAM<br/>(Primary Execution Memory)"]
   ```
2. **Interpreter:**
   * Reads bytecode instructions line-by-line and converts them into native machine code for immediate execution.
3. **JIT (Just-In-Time) Compiler:**
   * Solves the slowness of line-by-line interpretation.
   * Detects repetitive bytecode blocks (like loops or frequently called methods) and compiles them all at once into fast native machine code to boost runtime performance.
4. **Garbage Collector (GC):**
   * Automatic memory cleaner inside the JVM.
   * Scans **RAM** for unused/unreferenced objects and deletes them automatically to free up memory.
5. **Thread Scheduler:**
   * Decides which thread gets CPU time and in what order when multiple threads are running.

---

## 🎯 Topic 04 — Mock Interview Q&A Bank

**Q1. What is the exact relationship between JDK, JRE, and JVM?**
> * **JVM** executes bytecode.
> * **JRE** = `JVM + Java Libraries` (needed to run Java programs).
> * **JDK** = `JRE + Development Tools` like `javac` (needed to develop and compile Java programs).

**Q2. Can you run a Java program if you only have JRE installed and not JDK?**
> **Yes.** If you already have the compiled `.class` file, the JRE contains the JVM and libraries required to execute it. You only need the JDK if you want to compile `.java` source code.

**Q3. What is the role of the Class Loader, and which memories are involved?**
> The Class Loader loads `.class` bytecode files from **secondary storage (ROM/Hard Disk)** into **primary execution memory (RAM)** when a class is needed.

**Q4. If Java already has `javac`, why does the JVM have a JIT Compiler?**
> `javac` compiles `.java` into **Bytecode**, while the **JIT (Just-In-Time) Compiler** works inside the JVM at runtime to compile frequently executed **Bytecode** directly into **native machine code** so the interpreter doesn't have to re-translate the same lines repeatedly.

**Q5. How does Garbage Collection work in Java, and can we force it?**
> The Garbage Collector is a daemon thread inside the JVM that automatically frees RAM by deleting objects that no longer have any active references. We can *request* it using `System.gc()`, but we cannot *force* it—the JVM decides when to run it.

---
---

# 📌 Topic 05: Class Components & The `main` Method Workflow

## 1. The 5 Components Inside a Class
Inside a Java `class` block `{ ... }`, we can write five types of members:

1. **Variables** *(store data/properties)*
2. **Methods** *(perform actions/operations)*
3. **Constructors** *(initialize newly created objects)*
4. **Initializers** *(static and non-static blocks that run automatically)*
5. **Nested Classes** *(a class declared inside another class)*

```java
class Demo {
    // 1. Variable
    static String course = "Core Java";

    // 2. Initializer Block
    static {
        System.out.println("Static block runs before main!");
    }

    // 3. Constructor
    Demo() {
        System.out.println("Constructor executed");
    }

    // 4. Method (Entry Point)
    public static void main(String[] args) {
        System.out.println("Welcome to " + course);
    }

    // 5. Nested Class
    class InnerDemo {
    }
}
```

## 2. The `main` Method & Execution Workflow
* The `main` method is the **entry point** of execution for any standalone Java application.
* When you run `java Demo`, the JVM specifically looks for the signature `public static void main(String[] args)` to start executing your program.

```mermaid
flowchart LR
    CMD["Command:<br/>java Demo"] --> CL["Class Loader loads<br/>Demo.class into RAM"]
    CL --> MAIN["JVM searches for:<br/>public static void main(String[] args)"]
    MAIN --> EXEC["Executes statements<br/>inside main() top-to-bottom"]
```

### Dissecting the Signature: `public static void main(String[] args)`
* **`public`:** Access modifier so the JVM (which lives outside your class/package) can access and invoke the method.
* **`static`:** Allows the JVM to call `Demo.main()` directly using the class name **without creating an object** of `Demo` first.
* **`void`:** Return type indicating that `main` returns nothing back to the JVM upon completion.
* **`main`:** The exact predefined identifier name recognized by the JVM as the starting point.
* **`String[] args`:** Command-line arguments parameter that accepts an array of `String` inputs passed from the terminal at runtime.

---

## 🎯 Topic 05 — Mock Interview Q&A Bank

**Q1. Name the 5 components we can create inside a Java class.**
> Variables, Methods, Constructors, Initializers (blocks), and Nested Classes.

**Q2. Why must the `main` method be `static`?**
> Because the JVM invokes the `main` method before any objects are created in memory. Making it `static` allows the JVM to call it directly via the class name (`ClassName.main()`) without needing to instantiate the class.

**Q3. Why is the `main` method `public`?**
> Because the JVM is external to our user-defined class. Making `main` `public` ensures the JVM has permission to access and execute it from anywhere.

**Q4. Can we compile a Java class that does NOT have a `main` method?**
> **Yes!** Compilation (`javac`) only checks syntax and rules—it does not require a `main` method. However, if you try to **run** (`java ClassName`) a class without a `main` method, the JVM will throw a runtime error (`Main method not found`).

**Q5. Can we overload the `main` method in Java?**
> **Yes**, we can write multiple `main` methods with different parameter lists in the same class. However, the JVM will **always** start execution strictly from `public static void main(String[] args)`, and any overloaded `main` methods must be called manually from inside it.

**Q6. What happens if we write `static public void main(String... args)` instead of `public static void main(String[] args)`?**
> It works completely fine! Changing the order of `public` and `static` is valid in Java, and using varargs (`String... args`) is also accepted by the JVM as a valid `main` method signature.

---

# 📌 Topic 06: Printing Statements & Console Cursor Flow

## 1. The Three Printing Statements in Java
Java provides three primary printing methods through `System.out` (`PrintStream` object inside the `System` class):

1. `System.out.println(data);` — Prints data and moves the cursor to the **next line**.
2. `System.out.print(data);` — Prints data and keeps the cursor on the **same line**.
3. `System.out.printf(format, args...);` — Prints formatted output using format specifiers (like `%d`, `%s`, `%.2f`).

## 2. `println()` vs. `print()` Visual Cursor Comparison

| Feature | `System.out.println(data);` | `System.out.print(data);` |
| :--- | :--- | :--- |
| **Cursor Movement** | Prints data and moves cursor to the **next line** (`
`). | Prints data and keeps cursor on the **same line**. |
| **Empty Call `()`** | `System.out.println();` → **Compile-Time Success** (prints a blank line). | `System.out.print();` → **Compile-Time Error (CTE)** (requires an argument). |

### Console Grid Visualization

**Case A: Using `println()`**
```java
System.out.println(100);
System.out.println(200);
```
```text
+---+---+---+---+
| 1 | 0 | 0 |   |  <-- Prints 100, cursor drops down
+---+---+---+---+
| 2 | 0 | 0 |   |  <-- Prints 200, cursor drops down
+---+---+---+---+
| _ |   |   |   |  <-- Cursor waits on Line 3
+---+---+---+---+
```

**Case B: Using `print()`**
```java
System.out.print(100);
System.out.print(200);
```
```text
+---+---+---+---+---+---+---+
| 1 | 0 | 0 | 2 | 0 | 0 | _ |  <-- Prints 100, then 200 right next to it; cursor stays on Line 1
+---+---+---+---+---+---+---+
```

## 3. Tricky Output Trace Example (From Notebook)
How to produce this exact console output:
```text
100
200 300
400
500 600
700
```

```java
class PrintTrace {
    public static void main(String[] args) {
        System.out.println(100);          // Prints 100 -> moves to Line 2
        System.out.print(200 + " ");      // Prints "200 " -> stays on Line 2
        System.out.println(300);          // Prints 300 -> moves to Line 3
        System.out.println(400);          // Prints 400 -> moves to Line 4
        System.out.print(500 + " ");      // Prints "500 " -> stays on Line 5
        System.out.println(600);          // Prints 600 -> moves to Line 6
        System.out.println(700);          // Prints 700 -> moves to Line 7
    }
}
```

---

## 🎯 Topic 06 — Mock Interview Q&A Bank

**Q1. What happens if you write `System.out.println();` with no arguments vs `System.out.print();` with no arguments?**
> * `System.out.println();` **compiles and runs successfully**—it simply moves the cursor to a new line (prints an empty line).
> * `System.out.print();` throws a **Compile-Time Error** (`no suitable method found for print(no arguments)`), because `print()` is not overloaded with a zero-argument version.

**Q2. Break down `System.out.println()` — what is each word in Java?**
> * **`System`:** A predefined `final` class in the `java.lang` package.
> * **`out`:** A `public static final` reference variable (object of `PrintStream`) defined inside the `System` class.
> * **`println()`:** An overloaded instance method inside the `PrintStream` class.

**Q3. Can we print text on a new line without using `println()`?**
> **Yes**, by using the escape sequence `
` inside `System.out.print("Hello
World");`.

---
---

# 📌 Topic 07: Java Tokens, Keywords, Identifiers & Literals

## 1. What is a Token?
> **Token:** The smallest individual building block (unit) of any Java program that is meaningful to the compiler.

```mermaid
flowchart TD
    T["Java Tokens"] --> K["1. Keywords<br/>(Predefined reserved words)"]
    T --> I["2. Identifiers<br/>(Programmer-defined names)"]
    T --> L["3. Literals<br/>(Constant data values)"]
    T --> S["4. Separators & Operators<br/>({ }, ( ), ; , +, =)"]
```

---

## 2. Keywords
> **Keywords:** Predefined, reserved words that have a special, fixed meaning understood directly by the Java compiler.

* Java has **50+ keywords** (e.g., `class`, `public`, `static`, `void`, `int`, `if`, `else`, `for`, `return`).
* **Golden Rule:** All keywords in Java **must be written in lowercase**.
* *Trap:* `String` and `System` start with a capital letter—they are **predefined classes**, **NOT** keywords!

---

## 3. Identifiers (Rules vs. Conventions)
> **Identifier:** Any name given by a programmer to identify Java elements such as a **class name**, **variable name**, **method name**, or **package name**.

Every identifier is governed by **Mandatory Rules** (enforced by the compiler) and **Coding Conventions** (industry best practices):

### A. Mandatory Rules (Violation = Compile-Time Error)
1. **Allowed Characters:** Only `A-Z`, `a-z`, `0-9`, `$` (dollar), and `_` (underscore) are allowed. No spaces or other special characters (`@`, `#`, `-`, `%`).
2. **No Leading Digit:** An identifier **cannot start with a digit** (`0-9`). *(e.g., `1num` is invalid; `num1` or `_num` is valid)*.
3. **No Keywords:** You cannot use a reserved keyword as an identifier *(e.g., `int class = 10;` is invalid)*.

### B. Industry Conventions (Violation = Compiles, but bad practice)
*(Note: The Java compiler does NOT check conventions.)*
* **Class / Interface Name:** **UpperCamelCase** (PascalCase) — Every word starts with a capital letter *(e.g., `StudentDetails`, `BankAccount`)*.
* **Variable / Method Name:** **lowerCamelCase** — First word starts lowercase, subsequent words start uppercase *(e.g., `totalBill`, `calculateArea()`)*.
* **Package Name:** All **lowercase** *(e.g., `com.bank.loans`)*.

### Code Breakdown: Keywords vs. Identifiers
```java
class Demo {
    public static void main(String[] args) {
    }
}
```
* **Keywords (5):** `class`, `public`, `static`, `void`
* **Identifiers (4):** `Demo` (class name), `main` (method name), `String` (predefined class name), `args` (variable name)

---

## 4. Literals
> **Literal:** Any constant data value written directly by the programmer inside the program.

```mermaid
flowchart TD
    LIT["Java Literals"] --> NUM["1. Number Literals"]
    LIT --> CHAR["2. Character Literals<br/>Single quotes: 'a', '1', '@'"]
    LIT --> STR["3. String Literals<br/>Double quotes: &quot;ab&quot;, &quot;123@xyz&quot;"]
    LIT --> BOOL["4. Boolean / Reserved Literals<br/>true, false, null"]
    NUM --> INT["Integer Literals<br/>2, 0, -1, 3"]
    NUM --> DEC["Decimal (Floating) Literals<br/>4.8, -8.1"]
```

---

## 🎯 Topic 07 — Mock Interview Q&A Bank

**Q1. What is the difference between a Rule and a Convention for Java identifiers?**
> * **Rules** are strictly enforced by the Java compiler; breaking a rule causes a **Compile-Time Error**.
> * **Conventions** are standard naming guidelines followed by developers for readability; breaking a convention will still compile and run without errors.

**Q2. Are `true`, `false`, and `null` keywords in Java?**
> Technically, in the Java Language Specification, `true`, `false`, and `null` are **reserved literals** (not keywords), though they cannot be used as identifiers just like keywords.

**Q3. Is `String` a keyword in Java?**
> **No.** `String` is a predefined class in the `java.lang` package, which is why it starts with a capital `S`. All Java keywords are strictly lowercase.

**Q4. Which of these identifiers are valid in Java: `_salary`, `$amount`, `99acres`, `student_age`, `total-bill`?**
> * `_salary`, `$amount`, and `student_age` are **valid**.
> * `99acres` is **invalid** (starts with a digit).
> * `total-bill` is **invalid** (hyphen `-` is not an allowed character; only `_` and `$` are permitted).

---
---

# 📌 Topic 08: Comments in Java

## 1. Core Concept
> **Comment:** Non-executable descriptive text written inside source code to explain logic and make programs easier to read. The Java compiler **completely ignores** comments during compilation.

### Types of Comments
1. **Single-Line Comment (`//`):** Ignores everything from `//` to the end of that line.
2. **Multi-Line Comment (`/* ... */`):** Ignores everything written between `/*` and `*/` across multiple lines.
3. **Documentation Comment (`/** ... */`):** Used to generate HTML API documentation via the `javadoc` tool.

```java
class CommentDemo {
    public static void main(String[] args) {
        // Single-line comment: Declaring age
        int age = 21;

        /* Multi-line comment:
           The compiler skips this entire block
           during bytecode generation. */
        System.out.println(age);
    }
}
```

---

## 🎯 Topic 08 — Mock Interview Q&A Bank

**Q1. Do comments increase the size of the `.class` bytecode file or slow down program execution?**
> **No.** The compiler strips out all comments completely during compilation, so they never exist in the `.class` bytecode file and have zero impact on runtime performance.

**Q2. Can we nest a multi-line comment inside another multi-line comment (`/* outer /* inner */ */`)?**
> **No.** The first closing `*/` ends the comment block, leaving the remaining `*/` exposed, which causes a **Compile-Time Error**.

---
---

# 📌 Topic 09: Variables & Data Types (Primitive vs. Non-Primitive)

## 1. Variables & Their 6 Characteristics
> **Variable:** A named block of memory created in RAM to store data temporarily during program execution.

1. We can store or fetch data using the **variable's name**.
2. A variable can store **only one value at a time** (assigning a new value overwrites the old one).
3. Data stored in a variable is **temporary** (cleared from RAM once execution finishes).
4. Every variable has a **lifespan** (lifetime in memory).
5. Every variable has a **scope** (visibility area where it can be accessed).
6. To declare any variable, we **must** specify a **data type**.

### Three Ways to Write Variable Statements
1. **Declaration Statement:** Creates an empty container in memory.
   ```java
   int a;
   int x, y, z;
   ```
2. **Initialization Statement:** Assigns a value/expression/variable to an already declared variable.
   ```java
   a = 10;
   x = 30;
   y = x;
   ```
3. **Declaration & Initialization Together:**
   ```java
   int a = 10;
   int x = 10, y = 20, z = x + y;
   ```

---

## 2. Data Types Classification

> **Data Type:** Defines what type of container should be created in memory and how much space (bytes) it requires.

```mermaid
flowchart TD
    DT["Java Data Types"] --> PRIM["1. Primitive Data Types (8)<br/>Stores single value directly in a single memory block"]
    DT --> NONPRIM["2. Non-Primitive Data Types<br/>Stores reference/address of multi-valued memory blocks"]
    PRIM --> P1["Integer: byte, short, int, long"]
    PRIM --> P2["Floating-Point: float, double"]
    PRIM --> P3["Character: char"]
    PRIM --> P4["Boolean: boolean"]
    NONPRIM --> NP1["Class (String, Book, Scanner, etc.)"]
    NONPRIM --> NP2["Array (int[], String[])"]
    NONPRIM --> NP3["Interface & Enum"]
```

### Complete Table of the 8 Primitive Data Types

| Category | Data Type | Size | Default Value *(Global)* | Example Literal |
| :--- | :--- | :--- | :--- | :--- |
| **Integer** | `byte` | 1 byte (8 bits) | `0` | `byte b = 100;` |
| **Integer** | `short` | 2 bytes (16 bits) | `0` | `short s = 3000;` |
| **Integer** | `int` | 4 bytes (32 bits) | `0` | `int a = 50000;` |
| **Integer** | `long` | 8 bytes (64 bits) | `0L` *(or `0`)* | `long phone = 9876543210L;` |
| **Decimal** | `float` | 4 bytes (32 bits) | `0.0f` | `float price = 99.5f;` |
| **Decimal** | `double` | 8 bytes (64 bits) | `0.0d` *(or `0.0`)* | `double pi = 3.14159;` |
| **Character** | `char` | 2 bytes (16 bits) | `' '` *(null char/space)* | `char grade = 'A';` |
| **Boolean** | `boolean` | 1 bit *(JVM dependent)* | `false` | `boolean isPass = true;` |

---

## 3. Non-Primitive Data Types & Reference Memory Model
> **Non-Primitive Data:** Multi-valued or complex data that cannot fit inside a single primitive block. Every class created in Java (predefined like `String` or user-defined like `Book`) acts as a **non-primitive data type**.

```java
class Book {
    String title;
}

class Main {
    public static void main(String[] args) {
        Book b1;            // Non-primitive variable created (holds null initially)
        b1 = new Book();    // Holds memory reference (address) of the Book object
    }
}
```

```mermaid
flowchart LR
    B1["Reference Variable: b1<br/>(Stack Memory)"] -- "Stores Reference / Address" --> OBJ["Book Object<br/>(Heap Memory)"]
```

---

## 4. Types of Variables (Primitive, Non-Primitive & Local)

1. **Primitive Variable:** Created using a primitive data type (`int`, `char`, `boolean`) to store actual primitive values directly.
2. **Non-Primitive Variable (Reference Variable):** Created using a non-primitive data type (`Book`, `String`, `int[]`) to store the **memory reference (address)** of an object or array.
3. **Local Variable:** Any variable declared inside a **method block**, **initializer block**, or any block **other than directly inside the class body**.

### The 3 Strict Rules of Local Variables
1. **Mandatory Initialization:** You **cannot** use a local variable without assigning a value first *(no default values are given by the JVM; causes Compile-Time Error)*.
2. **Block-Scoped Only:** You can only access a local variable inside the `{ ... }` block where it is declared.
3. **No Duplicate Names:** You cannot declare two local variables with the same name inside the same scope.

---

## 🎯 Topic 09 — Mock Interview Q&A Bank

**Q1. What is the fundamental memory difference between a Primitive variable and a Non-Primitive variable?**
> * A **Primitive variable** stores the **actual data value** directly inside its memory block.
> * A **Non-Primitive variable** stores the **memory address (reference)** pointing to an object or array located in Heap memory (or `null` if no object is assigned).

**Q2. Why do we need to add `f` at the end of a `float` value (`float x = 10.5f;`), while `d` is optional for `double`?**
> In Java, any decimal literal like `10.5` is treated as a `double` (8 bytes) by default. Trying to put an 8-byte `double` into a 4-byte `float` without the `f` suffix causes a Compile-Time Error (`possible lossy conversion from double to float`).

**Q3. Why is `char` 2 bytes in Java instead of 1 byte like in C/C++?**
> Because Java uses **Unicode** (UTF-16) instead of ASCII to support international characters across all world languages, which requires 2 bytes (16 bits).

**Q4. Can we use a local variable without initializing it? What happens?**
> **No.** Unlike global variables, local variables do not receive default values from the JVM. If you try to print or use an uninitialized local variable, the compiler throws an error: `variable might not have been initialized`.

**Q5. How many non-primitive data types exist in Java?**
> There is **no fixed count**. Every `class`, `interface`, `enum`, and `array`—whether built-in (like `String`, `Scanner`) or created by you (like `class Book`)—is a non-primitive data type.

---
---

# 📌 Topic 10: Operators & `+` Operator Overloading Rules

## 1. Core Concept & Characteristics
> **Operator:** A predefined symbol understood by the Java compiler that performs a specific operation on one or more operands.

### 3 Core Characteristics of Operators
1. **Every operator returns a result** (which has both a **Data Type** and a **Data Value**).
   ```text
         10  +  2
             │
       ┌─────┴─────┐
       ▼           ▼
   Type: int    Data: 12
   ```
2. **Precedence:** Determines which operator is evaluated first when multiple operators appear in one expression (e.g., `*` and `/` execute before `+` and `-`).
3. **Associativity:** Determines the evaluation direction (`Left-to-Right` or `Right-to-Left`) when two operators have the **same precedence**.

---

## 2. Classification of Operators

```mermaid
flowchart TD
    OP["Java Operators"] --> BY_OP["Based on Number of Operands"]
    OP --> BY_TASK["Based on Task Performed"]
    BY_OP --> U["Unary (1 operand): ++, --, !"]
    BY_OP --> B["Binary (2 operands): +, -, *, ==, &&"]
    BY_OP --> T["Ternary (3 operands): condition ? exp1 : exp2"]
    BY_TASK --> T1["Arithmetic (+, -, *, /, %)"]
    BY_TASK --> T2["Relational (<, >, <=, >=, ==, !=)"]
    BY_TASK --> T3["Logical (&&, ||, !)"]
    BY_TASK --> T4["Increment / Decrement (++, --)"]
    BY_TASK --> T5["Assignment & Compound (=, +=, -=, *=, /=, %=)"]
    BY_TASK --> T6["Bitwise (&, |, ^, ~, <<, >>)"]
```

---

## 3. Arithmetic Operators & Type Promotion Chain
The 5 arithmetic operators are:
1. `+` *(Addition / String Concatenation)*
2. `-` *(Subtraction)*
3. `*` *(Multiplication)*
4. `/` *(Division — returns Quotient)*
5. `%` *(Modulo — returns Remainder)*

### Implicit Type Promotion Rule for Arithmetic Operations
When performing arithmetic on different numeric types, Java automatically promotes the smaller type to the larger type following this hierarchy:
```text
byte  <  short  <  int  <  long  <  float  <  double
         ▲
         │
        char (promotes to int via ASCII/Unicode value)
```
*(Note: Any operation involving `byte`, `short`, or `char` automatically promotes the result to at least `int`.)*

---

## 4. Deep Dive: The `+` Operator (Addition vs. Concatenation)
The `+` operator is the **only overloaded operator in Java**—it performs **Numeric Addition** when both operands are numbers/characters, and **String Concatenation** if **either** operand is a `String`.

### Complete Evaluation Matrix (From Notebook)

| Expression | Operation Type | Result Type | Output Value | Reason |
| :--- | :--- | :--- | :--- | :--- |
| `4 + 9` | Addition | `int` | `13` | `int + int` → `int` |
| `4.9 + 8` | Addition | `double` | `12.9` | `double + int` → promoted to `double` |
| `'a' + 3` | Addition (ASCII) | `int` | `100` | `'a'` ASCII is `97` → `97 + 3 = 100` |
| `'a' + 'b'` | Addition (ASCII) | `int` | `195` | `97 + 98 = 195` (`char + char` → `int`) |
| `true + 9` | **Invalid** | **CTE** | **Error** | Booleans cannot participate in arithmetic |
| `"abc" + 9` | Concatenation | `String` | `"abc9"` | One operand is `String` → joins values |
| `"xyz" + "PQR"` | Concatenation | `String` | `"xyzPQR"` | `String + String` → `String` |

---

## 🎯 Topic 10 — Mock Interview Q&A Bank

**Q1. Does Java support Operator Overloading?**
> User-defined operator overloading is **not supported** in Java. However, Java internally overloads the **`+` operator** to perform both numeric addition and `String` concatenation.

**Q2. What will `System.out.println('A' + 'B');` print, and why?**
> It prints **`131`** (an `int`), NOT `"AB"`. Because single quotes denote `char` literals, Java converts `'A'` (`65`) and `'B'` (`66`) to their ASCII/Unicode integer values and adds them together.

**Q3. What is the difference between `10 + 20 + "Java"` and `"Java" + 10 + 20`?**
> Expressions evaluate **Left-to-Right**:
> * `10 + 20 + "Java"` → First `10 + 20` adds to `30`, then `30 + "Java"` concatenates to **`"30Java"`**.
> * `"Java" + 10 + 20` → First `"Java" + 10` becomes `"Java10"` (a `String`), then `"Java10" + 20` concatenates to **`"Java1020"`**.

**Q4. What is the difference between the `/` operator and the `%` operator?**
> * `/` (Division) gives the **quotient** *(e.g., `17 / 5 = 3`)*.
> * `%` (Modulo) gives the **remainder** *(e.g., `17 % 5 = 2`)*.

---
---

# 📌 Topic 11: Practical Java Programs (Arithmetic & Formula Lab)

Below are clean, interview-ready solutions for all 5 practice problems written on your final notebook page.

## Program 1: Rectangle Area & Perimeter
* **Formulas:**
  * $	ext{Area} = 	ext{length} 	imes 	ext{breadth}$
  * $	ext{Perimeter} = 2 	imes (	ext{length} + 	ext{breadth})$

```java
class RectangleCalculation {
    public static void main(String[] args) {
        double length = 12.5;
        double breadth = 8.0;

        double area = length * breadth;
        double perimeter = 2 * (length + breadth);

        System.out.println("Area of Rectangle: " + area);
        System.out.println("Perimeter of Rectangle: " + perimeter);
    }
}
```

## Program 2: Area of a Circle
* **Formula:** $	ext{Area} = \pi 	imes r^2$

```java
class CircleCalculation {
    public static void main(String[] args) {
        double radius = 7.0;
        final double PI = 3.14159;

        double area = PI * radius * radius;

        System.out.println("Area of Circle: " + area);
    }
}
```

## Program 3: Temperature Conversion (Celsius to Fahrenheit)
* **Formula:** $F = (C 	imes rac{9}{5}) + 32$ *(Note: Use `9.0 / 5` so Java performs decimal division instead of integer division `9 / 5 = 1`!)*

```java
class TemperatureConversion {
    public static void main(String[] args) {
        double celsius = 37.0;
        double fahrenheit = (celsius * 9.0 / 5) + 32;

        System.out.println(celsius + "°C in Fahrenheit is: " + fahrenheit + "°F");
    }
}
```

## Program 4: Simple Interest Calculation
* **Formula:** $	ext{Simple Interest} = rac{P 	imes R 	imes T}{100}$

```java
class SimpleInterest {
    public static void main(String[] args) {
        double principal = 10000.0;
        double rateOfInterest = 7.5;
        int timePeriodYears = 3;

        double simpleInterest = (principal * rateOfInterest * timePeriodYears) / 100;

        System.out.println("Simple Interest: " + simpleInterest);
    }
}
```

## Program 5: Shopping Bill (Discount + GST Calculation)
* **Logic:**
  1. Sum prices of 3 products.
  2. Deduct **20% discount**.
  3. Add **18% GST** on the **discounted price** to compute the final total bill.

```java
class ShoppingBill {
    public static void main(String[] args) {
        double product1 = 1200.0;
        double product2 = 850.0;
        double product3 = 450.0;

        double totalMRP = product1 + product2 + product3;
        double discount = totalMRP * 0.20;               // 20% discount
        double discountedPrice = totalMRP - discount;

        double gst = discountedPrice * 0.18;             // 18% GST on discounted price
        double finalBill = discountedPrice + gst;

        System.out.println("Total MRP        : " + totalMRP);
        System.out.println("Discount (20%)   : -" + discount);
        System.out.println("Discounted Price : " + discountedPrice);
        System.out.println("GST (18%)        : +" + gst);
        System.out.println("Final Total Bill : " + finalBill);
    }
}
```

---

## 🎯 Topic 11 — Mock Interview Q&A Bank

**Q1. In the Celsius-to-Fahrenheit program, why must we write `(celsius * 9.0 / 5) + 32` instead of `(celsius * 9 / 5) + 32`?**
> In Java, `9 / 5` divides two `int` values, which truncates the decimal and evaluates to **`1`** instead of `1.8`! Writing `9.0 / 5` forces floating-point division (`1.8`), giving the accurate temperature.

**Q2. Why did we use `double` instead of `int` for the Shopping Bill calculation?**
> Percentage calculations like `20%` (`0.20`) and `18%` (`0.18`) produce decimal values. Using `double` prevents fractional rupees/cents from being lost during calculation.

---
# 📌 Topic 12: Assignment & Relational Operators

## 1. Assignment Operator (`=`)
> **Assignment Operator:** A binary operator used to assign (store) the right-hand side value, variable, or expression result into the left-hand side variable.

* **Syntax:**
  ```java
  variable = value / variable / expression;
  ```
* **Associativity:** **Right-to-Left** (the right side is completely evaluated first, and then stored in the left-side variable).
* **Rule:** The left-hand side **must** always be a variable (you cannot write `10 = a;`, which causes a Compile-Time Error).

```java
int a = 10;          // Assigning a literal value
int b = a;           // Assigning another variable's value
int c = a + b * 2;   // Evaluating expression (10 + 20 = 30) and assigning to c
```

---

## 2. Relational Operators (`<`, `>`, `>=`, `<=`, `==`, `!=`)
> **Relational Operators:** Binary operators used to compare two operands and check their relationship.

### Key Rules & Characteristics
1. All relational operators are **binary operators** (require 2 operands).
2. Every relational operator **always returns a `boolean` result** (`true` or `false`).
3. **Ordering Operators (`<`, `>`, `<=`, `>=`):**
   * Work **only** on numeric types (`byte`, `short`, `int`, `long`, `float`, `double`) and `char` (using ASCII/Unicode values).
   * **Cannot** be applied to `boolean` or `String` types (causes Compile-Time Error).
4. **Equality Operators (`==`, `!=`):**
   * Work on **all** primitive types (including `boolean`) as well as non-primitive references (like `String`).

### Complete Evaluation Matrix (From Notebook)

| Expression | Evaluation / Conversion | Result | Reason |
| :--- | :--- | :--- | :--- |
| `10 > 5` | `10 > 5` | `true` | `10` is greater than `5` |
| `5 > 15` | `5 > 15` | `false` | `5` is not greater than `15` |
| `'a' > 10` | `97 > 10` | `true` | `'a'` converts to ASCII `97` |
| `'a' > 'a'` | `97 > 97` | `false` | `97` is equal to `97`, not strictly greater |
| `true > false` | **Invalid** | **CTE** | Ordering (`>`) cannot be used on `boolean` |
| `"Hi" > "Hi"` | **Invalid** | **CTE** | Ordering (`>`) cannot be used on `String` |
| `10 == 10` | `10 == 10` | `true` | Both values are equal |
| `9 != 8` | `9 != 8` | `true` | `9` is not equal to `8` |
| `'a' == 97` | `97 == 97` | `true` | `'a'` ASCII value equals `97` |
| `true == false` | `true == false` | `false` | Equality (`==`) works on `boolean` |
| `false == false` | `false == false` | `true` | Both boolean operands are `false` |
| `"Hi" == "Hi"` | Reference match | `true` | Both point to the same String literal in SCP |

---

## 🎯 Topic 12 — Mock Interview Q&A Bank

**Q1. What is the difference between `=` and `==` in Java?**
> * `=` is the **Assignment Operator**, which stores the right-side value into the left-side variable.
> * `==` is the **Relational Equality Operator**, which compares two operands and returns `true` or `false`.

**Q2. Why does `'a' > 10` compile and return `true`, whereas `"Hi" > "Hi"` gives a Compile-Time Error?**
> In Java, `char` is treated as an unsigned 16-bit integer (Unicode/ASCII), so `'a'` is promoted to `97` and compared numerically (`97 > 10`). `String` is a non-primitive object, and relational ordering operators (`>`, `<`, `>=`, `<=`) do not support objects or booleans.

**Q3. What happens if you write `int x = 10; if (x = 20)` in Java?**
> In C/C++, this compiles because non-zero integers act as true. In **Java**, this throws a **Compile-Time Error** (`incompatible types: int cannot be converted to boolean`) because `=` returns `20` (`int`), and `if()` strictly requires a `boolean` condition.

**Q4. Can we chain relational operators like `10 < 20 < 30` in Java?**
> **No.** Java evaluates `10 < 20` first, which produces a `boolean` (`true`). Then it tries to evaluate `true < 30`, causing a **Compile-Time Error** because `<` cannot compare a `boolean` with an `int`.

---
---

# 📌 Topic 13: Conditional (Ternary) Operator (`? :`)

## 1. Core Concept & Syntax
> **Conditional Operator (`? :`):** The **only ternary operator** in Java (takes 3 operands). It acts as a compact one-line `if-else` statement to make a decision based on a boolean condition.

### Syntax
```java
datatype result = (Condition) ? Expression_If_True : Expression_If_False;
//                 Operand 1        Operand 2            Operand 3
```

## 2. Execution Workflow Visualization

```mermaid
flowchart TD
    COND["Evaluate Operand 1:<br/>Condition (must be boolean)"]
    COND -- "If true" --> OP2["Execute & Return Operand 2<br/>(val / var / exp)"]
    COND -- "If false" --> OP3["Execute & Return Operand 3<br/>(val / var / exp)"]
    OP2 --> RES["Store / Return Final Result"]
    OP3 --> RES
```

## 3. Code Example (From Notebook)
```java
class WeatherDecision {
    public static void main(String[] args) {
        boolean isRaining = true;

        String res = isRaining ? "Take the Umbrella" : "Take the sunglasses";

        System.out.println(res); // Output: Take the Umbrella
    }
}
```

### Bonus Practical Example: Finding the Largest of Two Numbers
```java
class MaxOfTwo {
    public static void main(String[] args) {
        int a = 25, b = 40;
        int max = (a > b) ? a : b;
        System.out.println("Greater number is: " + max); // Output: 40
    }
}
```

### Important Rules for the Ternary Operator
1. **Operand 1** must strictly evaluate to a **`boolean`** (`true` or `false`).
2. **Operands 2 and 3** must return compatible data types that can be stored in the target variable (or both can be passed directly inside `System.out.println(...)`).
3. **Standalone Restriction:** Unlike `if-else`, you cannot write a ternary expression as a standalone statement without assigning its returned value or passing it to a method (e.g., `a > b ? a : b;` alone is a Compile-Time Error).

---

## 🎯 Topic 13 — Mock Interview Q&A Bank

**Q1. Why is `? :` called a Ternary Operator?**
> Because it operates on **three operands**: the boolean condition (`OP1`), the true-case value/expression (`OP2`), and the false-case value/expression (`OP3`).

**Q2. Can we write `System.out.println(10 > 5 ? "Hello" : 100);` where Operand 2 is `String` and Operand 3 is `int`?**
> **Yes**, when used directly inside `System.out.println()`, Java resolves the common supertype (`Object`) because `println(Object)` accepts anything. However, if you try to assign it to a `String` variable (`String s = 10 > 5 ? "Hello" : 100;`), it will cause a **Compile-Time Error**.

**Q3. Can we nest ternary operators to find the largest of 3 numbers (`a`, `b`, `c`)?**
> **Yes:**
> `int max = (a > b) ? ((a > c) ? a : c) : ((b > c) ? b : c);`
> *(However, in real-world projects, standard `if-else` is preferred over deeply nested ternaries for better code readability.)*

**Q4. When should you prefer the Ternary Operator over an `if-else` block?**
> Use the ternary operator when you simply need to **choose between two values and assign/return a result** cleanly in one line. Use `if-else` when you need to execute **multiple statements** or complex logic blocks.

