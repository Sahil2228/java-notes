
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
