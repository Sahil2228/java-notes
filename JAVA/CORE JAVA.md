
---
# 📌 Topic 01: Programming Languages & Paradigms

## 1. Core Concept
> **Programming Language:** A formal set of instructions used to communicate with a computer machine to perform a specific task.

### Why Do Computers Need Programming Languages?
At the hardware level, computers do **not** understand English words or math symbols. A CPU only understands electrical signals—voltage **ON (`1`)** and voltage **OFF (`0`)**—known as **Binary**.

Programming languages act as a **bridge between human logic and machine hardware**, allowing us to write readable instructions that get translated into binary (`0`s and `1`s).

```mermaid
flowchart LR
    H["Human Logic<br/>(Readable Code)"] --> T["Translator<br/>(Assembler / Compiler / Interpreter)"]
    T --> M["Machine Hardware<br/>(Binary: 0s and 1s)"]
```

---

## 2. Levels of Programming Languages

### 1. Low-Level Language (Machine / Binary Language)
* Instructions are written purely using `0`'s and `1`'s.
* **Translator:** None required.
* **Pros:** Directly understood by the CPU; fastest execution.
* **Cons:** Extremely hard for humans to write, read, or debug; **machine-dependent** (code written for one CPU architecture will not run on another).

### 2. Mid-Level Language (Assembly Language)
* Instructions are written using short, English-like keywords called **mnemonics** (e.g., `ADD`, `SUB`, `MOV`).
* Requires a translator software called an **Assembler** to convert the instruction set into machine-understandable binary.
* **Pros:** Much easier to read than raw `0`s and `1`s; fast execution with direct hardware control.
* **Cons:** Still **machine-dependent** (tied to a specific CPU family).

```mermaid
flowchart LR
    A["Instruction Set<br/>(ADD, SUB, MOV)"] --> B["Assembler<br/>(Translator)"] --> C["Machine<br/>(0s and 1s)"]
```

### 3. High-Level Programming Language (HLPL)
* Written using human-readable English keywords and mathematical symbols.
* Easily understood by developers to write, maintain, and debug code, and generally **portable** across machines.
* Uses a **Compiler**, an **Interpreter**, or **both** to convert high-level code into machine-understandable language.

```mermaid
flowchart TD
    A["High-Level Programming Language (HLPL)"] --> B["Compiler / Interpreter"] --> C["Machine Code"]
    A --> D["Procedure-Oriented Programming (POP)<br/>Examples: C, Fortran, Pascal"]
    A --> E["Object-Oriented Programming (OOP)<br/>Examples: Java, C++, Python, JS, PHP, C#"]
```

### Quick Comparison: Language Levels

| Feature | Low-Level (Machine) | Mid-Level (Assembly) | High-Level (Java, C, Python) |
| :--- | :--- | :--- | :--- |
| **Written With** | `0`s and `1`s | Mnemonics (`ADD`, `SUB`, `MOV`) | English words & math symbols |
| **Translator** | None | **Assembler** | **Compiler**, **Interpreter**, or **both** |
| **Readability** | Very poor | Moderate | High |
| **Portability** | Machine-dependent | Machine-dependent | Portable |
| **Speed** | Fastest | Very fast | Fast (with translation step) |

---

## 3. Language Translators: Assembler vs. Compiler vs. Interpreter

| Feature | Assembler | Compiler | Interpreter |
| :--- | :--- | :--- | :--- |
| **Translates** | Assembly language $\rightarrow$ Machine code | Entire high-level file at once $\rightarrow$ Intermediate / Machine code | High-level / Bytecode **line-by-line** at runtime |
| **Error Reporting** | Reports assembly syntax errors | Lists all syntax errors after scanning the full file | Stops immediately at the first line with an error |
| **Output** | Machine code | Produces a separate compiled file (e.g., `.class`, `.exe`) | No separate machine-code file created |
| **Examples** | NASM, MASM | C (`gcc`), C++, Java (`javac`) | Python, Java JVM Interpreter |

> **Java Note:** Java uses **both** a **Compiler (`javac`)** and an **Interpreter** (inside the JVM), giving it both portability and high speed.

---

## 4. Programming Paradigms: POP vs. OOP

A **Programming Paradigm** is the style or approach used to structure a program.

### 1. Procedure-Oriented Programming (POP)
* Organizes a program around **functions / procedures** (step-by-step actions).
* Follows a **Top-Down** approach: start with the main task and break it into smaller functions.
* **Limitation:** Data moves freely between functions, so any function can accidentally modify shared data (**less secure**).

### 2. Object-Oriented Programming (OOP)
* Organizes a program around **real-world entities (Objects)** that combine **data** and **behavior (functions)** together.
* Follows a **Bottom-Up** approach: design individual entity blueprints first, then connect them to build the application.
* **Advantage:** Data is protected inside objects (**high security** via encapsulation/data hiding) and easier to scale for large applications.

```mermaid
flowchart LR
    subgraph POP ["POP: Shared Data Exposed"]
        GD["Data"] <--> F1["Function 1"]
        GD <--> F2["Function 2"]
    end

    subgraph OOP ["OOP: Data + Behavior Bundled"]
        O1["Object 1<br/>(Protected Data + Methods)"] <--> O2["Object 2<br/>(Protected Data + Methods)"]
    end
```

### POP vs. OOP Comparison

| Feature | Procedure-Oriented (POP) | Object-Oriented (OOP) |
| :--- | :--- | :--- |
| **Core Focus** | Functions / Procedures (step-by-step actions) | Objects & Data (real-world entities) |
| **Data Security** | Less secure (data moves freely between functions) | Highly secure (data hiding via encapsulation) |
| **Approach** | **Top-Down** approach | **Bottom-Up** approach |
| **Scalability** | Harder to manage in large projects | Ideal for large, real-world software |
| **Examples** | C, Fortran, Pascal | Java, C++, Python, C#, JS, PHP |

---

## 🎯 Interview Questions & Answers

**Q1. What is a programming language in one simple line?**
> It is a formal set of instructions used to communicate with a computer machine to perform a specific task.

**Q2. Why can't a computer directly execute High-Level Language code?**
> A computer processor only understands binary (`0`s and `1`s). High-level code is written in human-readable syntax, so it must first be translated into machine code using a compiler, an interpreter, or both.

**Q3. What is the difference between an Assembler, a Compiler, and an Interpreter?**
> * **Assembler:** Converts Assembly language (`ADD`, `MOV`) into binary machine code.
> * **Compiler:** Translates the *entire* high-level source file at once before execution.
> * **Interpreter:** Translates and executes code *line-by-line* at runtime.

**Q4. Is Java a compiled language or an interpreted language?**
> Java is **both**. The Java compiler (`javac`) compiles `.java` source code into `.class` bytecode, and the JVM interprets (and JIT-compiles) that bytecode into native machine code at runtime.

**Q5. Is C an Object-Oriented language? Why do we categorize languages into POP and OOP?**
> No, `C` is a Procedure-Oriented language. We categorize them based on how a program is structured: POP breaks a problem into functions/procedures, whereas OOP organizes software around real-world objects that combine data and behavior.

**Q6. Why is OOP considered more secure and scalable than POP?**
> In POP, data is exposed across functions, making accidental modification easy as code grows. In OOP, data is wrapped inside objects and hidden from unauthorized access, making large applications safer and easier to maintain.

**Q7. What is the difference between Top-Down (POP) and Bottom-Up (OOP) design?**
> * **Top-Down:** Starts with the overall main task and breaks it down into smaller functions.
> * **Bottom-Up:** Starts by designing individual entity components (objects/classes) and combines them to build the full system.
# 📌 Topic 02: Introduction to Java & Its Features

## 1. Core Concept & History
* **Definition:** Java is a **High-Level, Object-Oriented, Compiled, and Interpreted** programming language.
* **Created By:** **James Gosling** and his team at **Sun Microsystems** in **1995** (originally named *Oak*).
* **Current Owner:** **Oracle Corporation** (acquired Sun Microsystems in **2010**).
* **Core Motto:** **WORA** — *Write Once, Run Anywhere*.

### What Does WORA Mean?
In languages like `C`/`C++`, compiling code on Windows creates a Windows-only `.exe` file that will not run on Linux or macOS. In **Java**, you write and compile your code **once** into **Bytecode (`.class`)**, and that exact same bytecode runs on Windows, Linux, or macOS without rewriting or recompiling.

```mermaid
flowchart LR
    SRC["Java Code (.java)<br/>Write Once"] -->|"Compile (javac)"| BC["Bytecode (.class)<br/>Platform Independent"]
    BC --> WIN["Windows JVM"]
    BC --> LIN["Linux JVM"]
    BC --> MAC["macOS JVM"]
```

---

## 2. The 8 Key Features of Java

1. **Simple:**
   * Easy to learn for anyone familiar with `C` or `C++`.
   * Removes complex, error-prone features like **explicit pointers**, **user-defined operator overloading**, and **manual memory deallocation**.

2. **Platform Independent:**
   * Java code compiled on one Operating System (e.g., Windows) can run on any other OS (e.g., Linux, macOS) without rewriting or recompiling.

3. **Object-Oriented:**
   * Everything in Java revolves around classes and objects (except primitive data types), supporting Encapsulation, Inheritance, Polymorphism, and Abstraction.

4. **Architecture Neutral:**
   * The memory size of primitive data types stays identical regardless of the underlying CPU or OS architecture (32-bit vs. 64-bit).
   * **Example:** In `C/C++`, `int` takes `2 bytes` on older/16-bit systems and `4 bytes` on 32/64-bit systems. In **Java**, `int` is **always 4 bytes** everywhere.

5. **Portability:**
   * Because Java produces architecture-neutral `.class` bytecode, you can carry that bytecode file to any machine and run it immediately with predictable behavior.

6. **Scalability:**
   * Java applications scale smoothly from small mobile/Android apps to massive enterprise banking systems handling millions of requests.

7. **Robust (Strong & Reliable):**
   * Java reduces runtime crashes through built-in safety mechanisms:
     * **Automatic Memory Management:** **Garbage Collection** frees unused memory automatically (preventing memory leaks).
     * **Exception Handling:** Handles runtime errors gracefully so the program does not crash abruptly.
     * **Strong Type Checking & No Explicit Pointers:** Prevents illegal memory corruption.

8. **Secured:**
   * Unlike `C/C++` programs that interact directly with the OS, Java programs run inside a dedicated, isolated sandbox environment called the **JRE (Java Runtime Environment)**, preventing unauthorized memory access.

```mermaid
flowchart TB
    subgraph OS ["Operating System (Windows / Linux / Mac)"]
        subgraph JRE ["JRE (Isolated & Secure Runtime Sandbox)"]
            App["Running Java Application<br/>(Bytecode Verified • No Direct Raw RAM Access)"]
        end
    end
```

### Additional Java Buzzwords (Often Asked in Interviews)
* **Multithreaded:** Supports running multiple tasks concurrently inside one program.
* **High Performance:** The JVM's **JIT (Just-In-Time) Compiler** speeds up execution by compiling frequently used bytecode directly into native machine code.
* **Distributed:** Built with networking support for server-to-server and web applications.

---

## 3. Key Comparisons (Interview Clarity)

### Platform Independent vs. Architecture Neutral vs. Portable

| Feature | Meaning | Example |
| :--- | :--- | :--- |
| **Platform Independent** | Compiled `.class` file runs on any OS (Windows, Mac, Linux). | Compile on Windows $\rightarrow$ Run `.class` on Linux. |
| **Architecture Neutral** | Language specs & data type sizes never change across CPU hardware. | `int` is strictly **4 bytes** on both 32-bit and 64-bit systems. |
| **Portable** | Because it is both platform-independent and architecture-neutral, bytecode can be carried anywhere and run immediately. | Moving a compiled `.jar`/`.class` to any server with zero changes. |

### `C / C++` vs. `Java`

| Feature | C / C++ | Java |
| :--- | :--- | :--- |
| **Platform** | Platform-dependent (OS-specific `.exe`) | **Platform-independent** (`.class` bytecode) |
| **Pointers** | Explicit pointers (`*ptr`) | **No explicit pointers** |
| **Memory Cleanup** | Manual (`free`, `delete`) | **Automatic** (Garbage Collector) |
| **`int` Size** | Hardware-dependent (2 or 4 bytes) | **Always 4 bytes** (Architecture Neutral) |
| **Execution Environment** | Directly on the OS | Inside the **JRE** sandbox |

---

## 4. Common Misconceptions

* **"The JVM is platform-independent."** $\rightarrow$ **False!** Java *Bytecode* is platform-independent; the **JVM is platform-dependent** (Windows needs a Windows JVM; Linux needs a Linux JVM).
* **"Java is 100% Object-Oriented."** $\rightarrow$ **Technically False!** Java has 8 primitive types (`int`, `char`, `boolean`, etc.) that are not objects, plus `static` members. However, in practice, it is treated as an Object-Oriented language.
* **"Java has no memory references."** $\rightarrow$ Java uses safe **object references** internally; it only removed dangerous **explicit pointer arithmetic** (`*ptr++`).

---

## 🎯 Interview Questions & Answers

**Q1. Who developed Java, when, and who owns it today?**
> Java was developed in **1995** by **James Gosling** at **Sun Microsystems**. Its current owner is **Oracle Corporation** (acquired Sun in 2010).

**Q2. What does WORA stand for, and what does it mean?**
> **WORA** stands for **Write Once, Run Anywhere**. It means you can write and compile a Java program once on one operating system (like Windows) and run the resulting `.class` bytecode on any other operating system (like Linux or macOS) without recompiling.

**Q3. How is "Architecture Neutral" different from "Platform Independent"?**
> * **Platform Independent** means the compiled `.class` file runs on any OS (Windows, Mac, Linux).
> * **Architecture Neutral** means the language specification itself does not change across hardware architectures—for example, `int` is strictly `4 bytes` on both 32-bit and 64-bit systems.

**Q4. Why is Java called a "Robust" language?**
> Robust means strong and reliable. Java achieves this through **automatic memory management (Garbage Collection)**, **strong compile-time type checking**, **no explicit pointers**, and **built-in Exception Handling**.

**Q5. How does Java ensure security during execution?**
> Java programs do not run directly on top of the Operating System. Instead, they execute inside an isolated sandbox environment called the **JRE**, where bytecode is verified before execution and unauthorized access to raw OS memory is blocked.

**Q6. Is Java 100% Object-Oriented?**
> Technically, **no**, because Java supports 8 primitive data types (`int`, `char`, `boolean`, etc.) that are not objects, and `static` members that work without objects. For practical software design, however, it is treated as an Object-Oriented language.

**Q7. Why did Java remove explicit pointers from C/C++?**
> Explicit pointers allow direct memory manipulation, which frequently leads to security vulnerabilities, memory leaks, and program crashes. Removing them makes Java both **simpler** and **more secure/robust**.
# 📌 Topic 03: Java Structure, Source Files & Platform Independence

## 1. Top-Level Structure of Java
Every Java program must wrap its code inside one of three top-level components:
1. **`class`** *(most common)*
2. **`interface`**
3. **`enum`**

### Order of Elements in a Java File
Inside a `.java` source file, sections follow a fixed order:
1. `package` statement *(optional — max 1, must be the first line)*
2. `import` statements *(optional — any number)*
3. Top-level component (`class`, `interface`, or `enum`)

```mermaid
flowchart TD
    F["Java Source File (.java)"] --> P["1. package statement (Optional, always first)"]
    P --> I["2. import statements (Optional)"]
    I --> T["3. class / interface / enum (Mandatory)"]
```

---

## 2. Source File Rules
> **Source File:** A plain text file containing human-readable high-level Java source code.

* Every Java source file **must** be saved with the **`.java`** extension (e.g., `Demo.java`).
* **Public Class Naming Rule:** A `.java` file can contain **at most ONE `public` class**, and the filename **must strictly match** that `public` class name (case-sensitive).
* **No `public` Class Rule:** If no class in the file is `public`, the filename does not have to match the class name.
* **Multiple Classes Rule:** A single `.java` file can contain multiple non-`public` classes. When compiled, `javac` creates **one `.class` file for every class** in the file.

| Code Inside `Sample.java` | Valid? | `.class` File(s) Generated |
| :--- | :--- | :--- |
| `public class Sample { }` | ✅ Valid | `Sample.class` |
| `public class Demo { }` | ❌ Compile-Time Error (`Demo` must be in `Demo.java`) | None |
| `class A { } class B { }` *(no `public`)* | ✅ Valid | `A.class`, `B.class` |
| `public class Sample { } public class Extra { }` | ❌ Compile-Time Error (only 1 `public` class allowed) | None |

---

## 3. How Platform Independence Works (End-to-End Workflow)
Java is **not** platform-independent because of the JVM alone—it is platform-independent because of the combination of **Bytecode** and **platform-specific JVMs**.

```mermaid
flowchart LR
    OS1["Windows OS"] --> SRC["Demo.java<br/>(Source Code)"]
    SRC -- "1. Compilation (javac)" --> BC["Demo.class<br/>(Platform-Independent Bytecode)"]
    BC -- "2. Execution (java)" --> JVM1["Windows JVM"] --> W["Runs on Windows"]
    BC -- "2. Execution (java)" --> JVM2["Linux JVM"] --> L["Runs on Linux"]
    BC -- "2. Execution (java)" --> JVM3["Mac JVM"] --> M["Runs on Mac"]
```

### Step-by-Step Code Workflow
1. **Write Code:** Save human-readable Java code in `Demo.java`.
2. **Compile (`javac Demo.java`):**
   * The **Java Compiler (`javac`)** checks syntax and language rules.
   * If there are zero errors, it generates a **Class File** named `Demo.class`.
   * Inside `Demo.class` is **Bytecode**—an intermediate, optimized instruction set that neither humans nor the OS CPU can read directly.
3. **Execute (`java Demo`):**
   * Share `Demo.class` with any OS.
   * The local **JVM** on that OS translates the bytecode into native machine code for that specific hardware.

> **Real-World Analogy:**
> Think of **Bytecode (`.class`)** as a universal **PDF file**, and the **JVM** as a **PDF Reader app**. You create the PDF on Windows and send it to a Mac and an Android phone. The PDF file itself never changes (**platform-independent**), and each device opens it using its own OS-specific PDF Reader (**platform-dependent**).

---

## 4. Compilation vs. Execution Commands

| Step | Command | What You Pass | Result |
| :--- | :--- | :--- | :--- |
| **Compile** | `javac Demo.java` | Filename **with `.java`** | Generates `Demo.class` bytecode |
| **Execute** | `java Demo` | Class name **without `.class`** | JVM loads `Demo.class` and runs the program |

---

## 5. Practical Implementation in Eclipse

Your Eclipse project (`JavaBaiscs`) demonstrates the standard `package` + `public class` file structure where `public class Demo` is saved in `Demo.java`.

* **Package:** `Basics`
* **File:** `Demo.java`

```java
package Basics; // Package declaration comes first

// File name MUST be Demo.java because class Demo is public
public class Demo {

	public static void main(String[] args) {
		System.out.println("Hello World!!");

	}

}
```

### Output
```text
Hello World!!
```

* **How Eclipse Handles This:** When you save `Demo.java`, Eclipse automatically runs `javac` behind the scenes to create `Demo.class` inside `bin/Basics/`, and when you click Run, it invokes the JVM with `java Basics.Demo`.

---

## 6. Common Mistakes & Traps

1. **Running `java Demo.class` instead of `java Demo`:** Fails with `ClassNotFoundException` / `NoClassDefFoundError` because `java` expects a class name, not a filename.
2. **Mismatching `public class` name and filename:** Saving `public class Test` inside `Demo.java` causes a Compile-Time Error.
3. **Writing `import` before `package`:** Causes a Compile-Time Error (`package` must always be first).
4. **Assuming a class without `main()` won't compile:** `javac` compiles any valid `.java` file into `.class` bytecode even without `main()`; `main()` is only required when executing (`java ClassName`).

---

## 🎯 Interview Questions & Answers

**Q1. What are the three components used to create a top-level structure in Java?**
> `class`, `interface`, and `enum`.

**Q2. What is Bytecode, and who creates it?**
> Bytecode is an intermediate, platform-independent code generated by the **Java Compiler (`javac`)** after successfully compiling a `.java` source file. It is stored inside a `.class` file.

**Q3. Is the JVM platform-independent or platform-dependent?**
> **The JVM is platform-dependent.** Windows has its own JVM, Linux has its own JVM, and Mac has its own JVM. Java *code* (Bytecode) is platform-independent precisely because each OS has a custom JVM built to translate that bytecode for its specific hardware.

**Q4. What are the exact commands to compile and run a file named `Demo.java`?**
> * **Compile:** `javac Demo.java` *(requires `.java` extension)*
> * **Execute:** `java Demo` *(uses the class name **without** the `.class` extension)*

**Q5. What happens if you run `java Demo.class` instead of `java Demo`?**
> The JVM throws a `ClassNotFoundException` or `NoClassDefFoundError` because the `java` command expects a **class name**, not a filename, and looks for a package named `Demo` containing a class named `class`.

**Q6. Can a `.java` file have a name different from the class name inside it?**
> **Yes, only if the class is NOT `public`.** If a class is declared `public`, the `.java` filename must strictly match that `public` class name.

**Q7. If a single `.java` file contains 3 classes, how many `.class` files are created after compilation?**
> **3 `.class` files**—the Java compiler generates one `.class` bytecode file for each class defined in the `.java` file.
# 📌 Topic 04: JDK, JRE & JVM Internal Architecture

## 1. Visual Architecture Hierarchy

Think of **JDK, JRE, and JVM** as three nested boxes—each outer box adds more tools on top of the inner one:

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

---

## 2. Component Breakdown

### A. JDK (Java Development Kit)
* **Purpose:** Complete software kit needed by programmers to **write, compile, debug, and run** Java applications.
* **Formula:** `JDK = JRE + Development Tools (javac, java, jar, javadoc)`
* **Who needs it?** Java **Developers**.

### B. JRE (Java Runtime Environment)
* **Purpose:** Software package needed by end-users only to **run** already-compiled Java applications. It provides the isolated sandbox environment where Java runs.
* **Formula:** `JRE = JVM + Java Built-in Libraries`
* **Who needs it?** **End-users** running `.class` / `.jar` programs (no compiler `javac` included).

### C. JVM (Java Virtual Machine)
* **Purpose:** The core engine inside the JRE responsible for loading, verifying, and executing Java bytecode.
* **Why "Virtual"?** It has no physical hardware of its own—it is a software-based virtual machine running on top of your OS that makes Java feel like it is running on a universal CPU.

### Quick Comparison: JDK vs. JRE vs. JVM

| Feature | JVM | JRE | JDK |
| :--- | :--- | :--- | :--- |
| **Full Form** | Java Virtual Machine | Java Runtime Environment | Java Development Kit |
| **Formula** | Core execution engine | `JVM + Built-in Libraries` | `JRE + Development Tools (javac, etc.)` |
| **Main Role** | Executes `.class` bytecode | Provides runtime environment to **run** Java apps | Tools to **develop, compile & run** Java apps |
| **Can Compile `.java`?** | ❌ No | ❌ No | ✅ Yes (via `javac`) |
| **Platform Dependency** | Platform-dependent | Platform-dependent | Platform-dependent |

---

## 3. Key Internal Components of the JVM

### 1. Class Loader
* Responsible for locating and loading `.class` bytecode files from secondary storage (**ROM / Hard Disk**) into primary memory (**RAM**) when a program needs them.
* Internally performs three steps: **Loading** (reads `.class` bytes into RAM) $\rightarrow$ **Linking/Verification** (checks bytecode safety & prepares static memory) $\rightarrow$ **Initialization** (runs static initializers).

```mermaid
flowchart LR
    ROM["ROM / Hard Disk<br/>(Secondary Storage: Demo.class)"] -- "Class Loader Loads Code" --> RAM["RAM<br/>(Primary Execution Memory)"]
```

### 2. Interpreter
* Reads bytecode instructions **line-by-line** and translates them into native machine code for immediate execution.
* **Advantage:** Starts executing quickly without waiting to translate the entire program.
* **Drawback:** If a loop runs 1,000 times, the interpreter alone translates the same lines 1,000 times—which slows execution.

### 3. JIT (Just-In-Time) Compiler
* Solves the slowness of line-by-line interpretation!
* Monitors execution and detects **frequently executed ("hot") bytecode blocks** (such as loops or repeatedly called methods).
* Compiles those repetitive blocks **once** into fast **native machine code** so the CPU executes them directly from that point forward, boosting runtime performance.

```mermaid
flowchart LR
    BC["Bytecode (.class)"] --> INT["Interpreter<br/>(Line-by-Line Execution)"]
    BC -->|"Repeated / Hot Code"| JIT["JIT Compiler<br/>(Compiles Block Once)"]
    INT --> CPU["Native Machine Code (CPU)"]
    JIT --> CPU
```

### 4. Garbage Collector (GC)
* Automatic memory cleaner running inside the JVM.
* Scans **RAM (Heap memory)** for unused/unreferenced objects and deletes them automatically to free up memory—preventing memory leaks.

### 5. Thread Scheduler
* Decides which thread gets CPU time and in what order when multiple threads are running concurrently.

---

## 4. Common Misconceptions

* **"You must install the full JDK on a client machine just to run a Java app."** $\rightarrow$ **False!** If the `.class` or `.jar` file is already compiled, only the **JRE** (runtime) is needed.
* **"`javac` and the JIT compiler do the same job."** $\rightarrow$ **False!** `javac` compiles `.java` source code $\rightarrow$ **Bytecode** (`.class`) before running. The **JIT** compiles hot **Bytecode** $\rightarrow$ **Native Machine Code** at runtime.
* **"Calling `System.gc()` forces immediate memory cleanup."** $\rightarrow$ **False!** It only *requests* Garbage Collection; the JVM decides when to actually run it.

---

## 🎯 Interview Questions & Answers

**Q1. What is the exact relationship between JDK, JRE, and JVM?**
> * **JVM** is the core engine that executes bytecode.
> * **JRE** = `JVM + Java Libraries` (needed to **run** Java programs).
> * **JDK** = `JRE + Development Tools` like `javac` (needed to **develop and compile** Java programs).

**Q2. Can you run a Java program if you only have JRE installed and not JDK?**
> **Yes.** If you already have the compiled `.class` file, the JRE contains the JVM and libraries required to execute it. You only need the JDK if you want to compile `.java` source code.

**Q3. What is the role of the Class Loader, and which memories are involved?**
> The Class Loader loads `.class` bytecode files from **secondary storage (ROM/Hard Disk)** into **primary execution memory (RAM)** when a class is needed, and verifies that the bytecode is valid and safe.

**Q4. If Java already has `javac`, why does the JVM have a JIT Compiler?**
> `javac` compiles `.java` into **Bytecode** at compile time, while the **JIT (Just-In-Time) Compiler** works inside the JVM at runtime to compile frequently executed **Bytecode** (like loops) directly into **native machine code** so the interpreter does not have to re-translate the same instructions repeatedly.

**Q5. How does Garbage Collection work in Java, and can we force it?**
> The Garbage Collector is an automatic background (daemon) thread inside the JVM that frees RAM by deleting objects that no longer have any active references. We can *request* it using `System.gc()`, but we cannot *force* it—the JVM decides when to run it.

**Q6. Why is the JVM called a "Virtual" Machine?**
> Because it is a software abstraction rather than a physical hardware CPU. It mimics a computer inside your OS, reads universal bytecode, and translates it into commands for the real physical processor underneath.
# 📌 Topic 05: Class Components & The `main` Method Workflow

## 1. The 5 Components Inside a Class
Inside a Java `class` block `{ ... }`, we can write five types of members:

1. **Variables** *(store data / properties)*
2. **Methods** *(perform actions / operations)*
3. **Constructors** *(initialize newly created objects)*
4. **Initializers** *(static and non-static blocks that run automatically)*
5. **Nested Classes** *(a class declared inside another class)*

> *Note:* Executable statements (like `System.out.println(...)`) **cannot** be written directly inside a `class` body—they must live inside a **method**, **constructor**, or **initializer block**.

### Example Showing All 5 Components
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

---

## 2. The `main` Method & Execution Workflow
* The `main` method is the **entry point** of execution for any standalone Java application.
* When you run `java Demo`, the JVM specifically looks for the exact signature `public static void main(String[] args)` to start executing your program.

```mermaid
flowchart LR
    CMD["Command:<br/>java Demo"] --> CL["Class Loader loads<br/>Demo.class into RAM"]
    CL --> MAIN["JVM searches for:<br/>public static void main(String[] args)"]
    MAIN --> EXEC["Executes statements<br/>inside main() top-to-bottom"]
```

---

## 3. Dissecting the Signature: `public static void main(String[] args)`

Every single word in `main()` has a specific reason for being there:

| Keyword / Part | Role & Reason | What Happens If Missing / Changed? |
| :--- | :--- | :--- |
| **`public`** | Access modifier so the **JVM** (which lives outside your class/package) can access and invoke `main()`. | If `private` or omitted: Compiles, but **JVM throws runtime error** (`Main method not found`). |
| **`static`** | Allows the JVM to call `Demo.main()` directly using the class name **without creating an object** of `Demo` first. | If omitted: Compiles, but **JVM throws runtime error** (`Main method is not static`). |
| **`void`** | Return type telling the compiler/JVM that `main()` returns **nothing** back to the JVM when it finishes. | If changed (e.g., `int`): Compiles, but **JVM rejects it** as the entry point. |
| **`main`** | Exact predefined identifier name recognized by the JVM as the starting point. | Any other name (e.g., `start()`) is treated as a normal method; **JVM won't start there**. |
| **`String[] args`** | Command-line arguments parameter—receives any text inputs typed in the terminal when launching the program. | If removed (`main()`): Compiles as an overloaded method, but **JVM won't use it as entry point**. |

---

## 4. Valid vs. Invalid `main()` Variations (Interview Favorite)

| `main` Signature | Valid Entry Point? | Reason |
| :--- | :---: | :--- |
| `public static void main(String[] args)` | ✅ Yes | Standard Java signature |
| `static public void main(String[] args)` | ✅ Yes | Order of `public` and `static` can be swapped |
| `public static void main(String args[])` | ✅ Yes | `[]` can be placed after `args` |
| `public static void main(String... args)` | ✅ Yes | Varargs (`String...`) is valid in Java |
| `public static final void main(String[] args)` | ✅ Yes | `final` modifier is allowed on `main` |
| `private static void main(String[] args)` | ❌ Runtime Error | Not `public`—JVM cannot access it |
| `public void main(String[] args)` | ❌ Runtime Error | Missing `static`—JVM cannot call without an object |
| `public static int main(String[] args)` | ❌ Runtime Error | Return type must strictly be `void` |

---

## 5. Practical Implementation in Eclipse

### Existing Project Example (`Basics/Demo.java`)
Your Eclipse project shows the clean standard `main()` entry point:

* **Package:** `Basics`
* **File:** `Demo.java`

```java
package Basics;

public class Demo {

	// JVM starts program execution from this exact method
	public static void main(String[] args) {
		System.out.println("Hello World!!");

	}

}
```
* **Output:**
```text
Hello World!!
```

### Understanding `String[] args` (Command-Line Arguments)
If you pass extra words after the class name in the terminal (e.g., `java Greet Sahil`), the JVM puts `"Sahil"` into `args[0]`:

* **Package:** `basics` *(Additional conceptual example)*
* **File:** `Greet.java`

```java
package basics;

public class Greet {
	public static void main(String[] args) {
		// Prints the first word passed from the command line
		System.out.println("Hello, " + args[0]);
	}
}
```
* **Run Command:** `java basics.Greet Sahil`
* **Output:**
```text
Hello, Sahil
```
*(Note: If you run it without passing any word, accessing `args[0]` throws `ArrayIndexOutOfBoundsException` because `args` is empty.)*

---

## 6. Common Mistakes & Traps

1. **Thinking a class without `main()` will not compile:**
   * `javac` only checks syntax—classes without `main()` compile completely fine. `main()` is only required when you try to **run** (`java ClassName`) that class.
2. **Writing `System.out.println(...)` directly inside the class body (outside `main()` or a block):**
   * Causes a Compile-Time Error (`<identifier> expected`). Executable statements must be inside a method, constructor, or initializer block.
3. **Confusing `args` as a Java keyword:**
   * `args` is just a variable name (identifier). Writing `String[] inputs` works identically!

---

## 🎯 Interview Questions & Answers

**Q1. Name the 5 components we can create inside a Java class.**
> Variables, Methods, Constructors, Initializers (static and non-static blocks), and Nested Classes.

**Q2. Why must the `main` method be `static`?**
> Because the JVM invokes `main()` before any objects are created in memory. Making it `static` allows the JVM to call it directly via the class name (`ClassName.main()`) without instantiating the class first.

**Q3. Why is the `main` method `public`?**
> Because the JVM is external to our user-defined class. Making `main` `public` ensures the JVM has permission to access and execute it from anywhere.

**Q4. Can we compile a Java class that does NOT have a `main` method?**
> **Yes!** Compilation (`javac`) only checks syntax and rules—it does not require a `main` method. However, if you try to **run** (`java ClassName`) a class without `main()`, the JVM will throw a runtime error (`Main method not found`).

**Q5. Can we overload the `main` method in Java?**
> **Yes**, we can write multiple `main` methods with different parameter lists in the same class. However, the JVM will **always** start execution strictly from `public static void main(String[] args)`, and any overloaded `main` methods must be called manually from inside it.

**Q6. What happens if we write `static public void main(String... args)` instead of `public static void main(String[] args)`?**
> It works completely fine! Swapping `public` and `static` is valid in Java, and using varargs (`String... args`) is also accepted by the JVM as a valid `main` signature.

**Q7. Can we change the parameter name `args` to something else, like `String[] data`?**
> **Yes!** `args` is just an identifier, not a keyword. Any valid identifier name works.
# 📌 Topic 06: Printing Statements & Console Cursor Flow

## 1. The Three Printing Statements in Java
Java provides three primary printing methods through `System.out` (a `PrintStream` object connected to your console/terminal):

1. **`System.out.println(data);`** — Prints data and moves the cursor to the **next line**.
2. **`System.out.print(data);`** — Prints data and keeps the cursor on the **same line**.
3. **`System.out.printf(format, args...);`** — Prints **formatted** output using format specifiers (`%d` for integers, `%s` for strings, `%.2f` for 2-decimal floating-point numbers).

### Quick Breakdown of `System.out.println()`
* **`System`** $\rightarrow$ A predefined `final` class in the `java.lang` package.
* **`out`** $\rightarrow$ A `public static final` reference variable inside `System` pointing to the console output stream (`PrintStream`).
* **`println()`** $\rightarrow$ A method on that `PrintStream` object that prints data and adds a newline.

---

## 2. `println()` vs. `print()` Comparison

| Feature | `System.out.println(data);` | `System.out.print(data);` |
| :--- | :--- | :--- |
| **Cursor Movement** | Prints data and moves cursor to the **next line** (`\n`) | Prints data and keeps cursor on the **same line** |
| **Empty Call `()`** | `System.out.println();` $\rightarrow$ **Valid** (prints a blank line / moves cursor down) | `System.out.print();` $\rightarrow$ **Compile-Time Error (CTE)** (requires an argument) |

---

## 3. Console Cursor Visualization

### Case A: Using `println()`
```java
System.out.println(100);
System.out.println(200);
```
```text
+---+---+---+---+
| 1 | 0 | 0 |   |  <-- Prints 100, cursor drops to Line 2
+---+---+---+---+
| 2 | 0 | 0 |   |  <-- Prints 200, cursor drops to Line 3
+---+---+---+---+
| _ |   |   |   |  <-- Cursor waits on Line 3
+---+---+---+---+
```

### Case B: Using `print()`
```java
System.out.print(100);
System.out.print(200);
```
```text
+---+---+---+---+---+---+---+
| 1 | 0 | 0 | 2 | 0 | 0 | _ |  <-- Prints 100, then 200 right next to it; cursor stays on Line 1
+---+---+---+---+---+---+---+
```

```mermaid
flowchart LR
    P1["System.out.println(data)"] -->|"Prints data"| N1["Moves cursor to NEW line"]
    P2["System.out.print(data)"] -->|"Prints data"| N2["Keeps cursor on SAME line"]
```

---

## 4. Practical Trace & Escape Sequences

### 4.1 Tricky Output Trace Example
Goal: Print this exact pattern on the console:
```text
100
200 300
400
500 600
700
```

* **Package:** `basics` *(Conceptual Example)*
* **File:** `PrintTrace.java`

```java
package basics;

public class PrintTrace {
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

### 4.2 Useful Escape Sequences & `printf()`
Escape sequences start with a backslash `\` inside quotes to format console output:

| Escape Sequence | Meaning | Example | Output |
| :--- | :--- | :--- | :--- |
| `\n` | New line | `System.out.print("Hi\nJava");` | `Hi` *(line 1)*, `Java` *(line 2)* |
| `\t` | Tab space | `System.out.println("A\tB");` | `A    B` |
| `\"` | Double quote | `System.out.println("\"Java\"");` | `"Java"` |
| `\\` | Backslash | `System.out.println("C:\\Java");` | `C:\Java` |

**Quick `printf()` Example:**
```java
String name = "Sahil";
double score = 92.456;
System.out.printf("Student: %s | Score: %.2f\n", name, score);
// Output: Student: Sahil | Score: 92.46
```

---

## 5. Common Mistakes & Traps

1. **Calling `System.out.print();` with empty parentheses:**
   * Causes a Compile-Time Error (`no suitable method found for print(no arguments)`). Use `System.out.println();` to print an empty line.
2. **Forgetting spaces between `print()` calls:**
   * `System.out.print(200); System.out.print(300);` prints `200300` instead of `200 300`. Always include `" "` when spacing is needed.
3. **Writing `system.out.println()` with lowercase `s`:**
   * Java is case-sensitive. `System` is a predefined class, so it **must** start with capital `S`.

---

## 🎯 Interview Questions & Answers

**Q1. What happens if you write `System.out.println();` with no arguments vs. `System.out.print();` with no arguments?**
> * `System.out.println();` **compiles and runs successfully**—it prints an empty line (moves the cursor to the next line).
> * `System.out.print();` throws a **Compile-Time Error**, because `print()` requires an argument (there is no zero-argument version of `print()`).

**Q2. Break down `System.out.println()` — what is each word in Java?**
> * **`System`:** A predefined `final` class in the `java.lang` package.
> * **`out`:** A `public static final` reference variable (of type `PrintStream`) inside the `System` class.
> * **`println()`:** An overloaded instance method inside the `PrintStream` class.

**Q3. Can we print text on a new line without using `println()`?**
> **Yes**, by using the newline escape sequence `\n` inside `System.out.print("Hello\nWorld");` (or `%n` inside `printf()`).

**Q4. How is `printf()` different from `println()`?**
> `println()` prints the value as-is and automatically moves to the next line. `printf()` lets you control exact formatting (such as rounding decimals with `%.2f` or aligning columns) and does **not** move to a new line unless `\n` or `%n` is included.
# 📌 Topic 07: Java Tokens, Keywords, Identifiers & Literals

## 1. What is a Token?
> **Token:** The smallest individual building block (unit) of any Java program that has meaning to the compiler.

Every line of Java code is broken down by the compiler into tokens:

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

* Java has **50+ reserved keywords** (such as `class`, `public`, `static`, `void`, `int`, `if`, `else`, `for`, `return`).
* **Golden Rule:** All keywords in Java are strictly **lowercase**.
* **Unused Reserved Keywords:** `const` and `goto` are reserved keywords in Java even though they are not used—so you cannot use them as variable or class names.
* **Classic Trap:** `String` and `System` start with a capital letter—they are **predefined classes**, **NOT keywords**!

---

## 3. Identifiers (Rules vs. Conventions)
> **Identifier:** Any name given by a programmer to identify Java elements such as a **class name**, **variable name**, **method name**, or **package name**.

Every identifier is governed by **Mandatory Rules** (enforced by the compiler) and **Coding Conventions** (industry best practices):

### A. Mandatory Rules (Violation = Compile-Time Error)
1. **Allowed Characters:** Only `A-Z`, `a-z`, `0-9`, `$` (dollar), and `_` (underscore) are allowed. Spaces and all other special symbols (`@`, `#`, `-`, `%`) are illegal.
2. **No Leading Digit:** An identifier **cannot start with a digit** (`0-9`). *(e.g., `1num` is invalid; `num1` or `_num` is valid)*.
3. **No Keywords:** You cannot use a reserved keyword or reserved literal (`true`, `false`, `null`) as an identifier *(e.g., `int class = 10;` is invalid)*.
4. **Case-Sensitive:** `age`, `Age`, and `AGE` are treated as three different identifiers.

### B. Industry Conventions (Violation = Compiles, but bad practice)
*(The Java compiler does **not** enforce conventions, but every professional team follows them.)*
* **Class / Interface Name:** **UpperCamelCase** (PascalCase) — Every word starts with a capital letter *(e.g., `StudentDetails`, `BankAccount`)*.
* **Variable / Method Name:** **lowerCamelCase** — First word starts lowercase, subsequent words start uppercase *(e.g., `totalBill`, `calculateArea()`)*.
* **Package Name:** All **lowercase** *(e.g., `com.bank.loans`)*.
* **Constants (`static final`):** All **UPPERCASE_WITH_UNDERSCORES** *(e.g., `MAX_LIMIT`, `PI`)*.

### Identifier Validation Examples

| Identifier | Valid? | Reason |
| :--- | :---: | :--- |
| `studentAge` | ✅ Valid | Follows rules & lowerCamelCase convention |
| `_salary` / `$amount` | ✅ Valid | `_` and `$` are allowed as starting characters |
| `user2` | ✅ Valid | Digits are allowed after the first character |
| `99acres` | ❌ Invalid | Starts with a digit (`9`) |
| `total-bill` | ❌ Invalid | Hyphen `-` is not allowed |
| `my age` | ❌ Invalid | Spaces are not allowed |
| `public` / `true` | ❌ Invalid | Reserved keyword / reserved literal |

### Code Breakdown: Keywords vs. Identifiers
```java
class Demo {
    public static void main(String[] args) {
    }
}
```
* **Keywords (4 unique / 4 total):** `class`, `public`, `static`, `void`
* **Identifiers (4):** `Demo` (class name), `main` (method name), `String` (predefined class name), `args` (variable name)
* **Separators:** `{`, `}`, `(`, `)`, `[`, `]`

---

## 4. Literals
> **Literal:** Any fixed/constant data value written directly inside the program by the programmer.

```mermaid
flowchart TD
    LIT["Java Literals"] --> NUM["1. Number Literals"]
    LIT --> CHAR["2. Character Literals<br/>Single quotes: 'a', '1', '@'"]
    LIT --> STR["3. String Literals<br/>Double quotes: &quot;ab&quot;, &quot;123@xyz&quot;"]
    LIT --> BOOL["4. Boolean / Null Literals<br/>true, false, null"]
    NUM --> INT["Integer Literals<br/>2, 0, -1, 100L, 10_000"]
    NUM --> DEC["Decimal (Floating) Literals<br/>4.8, -8.1, 3.14f"]
```

### Key Literal Rules
* **Integer literals** (`10`, `-5`) are treated as `int` by default; add `L` (`10000000000L`) for `long`. Underscores (`1_00_000`) can be used between digits for readability.
* **Decimal literals** (`4.8`, `3.14`) are treated as `double` by default; add `f` (`3.14f`) for `float`.
* **Character literals** must hold **exactly one** character inside **single quotes** (`'a'`, `'7'`, `'@'`).
* **String literals** hold zero or more characters inside **double quotes** (`""`, `"Java"`, `"123@xyz"`).

---

## 5. Separators & Operators (Brief Overview)
* **Separators (Punctuators):** Symbols used to group and separate code structures: `{ }` (blocks), `( )` (methods/conditions), `[ ]` (arrays), `;` (statement terminator), `,` (comma), `.` (member access).
* **Operators:** Symbols that perform operations on data (`+`, `-`, `*`, `=`, `==`, etc.).

---

## 🎯 Interview Questions & Answers

**Q1. What is a Token in Java?**
> A token is the smallest individual unit of a Java program recognized by the compiler—such as keywords, identifiers, literals, operators, and separators.

**Q2. What is the difference between a Rule and a Convention for Java identifiers?**
> * **Rules** are strictly enforced by the compiler; breaking a rule causes a **Compile-Time Error**.
> * **Conventions** are standard naming guidelines followed by developers for readability; breaking a convention still compiles and runs without errors.

**Q3. Are `true`, `false`, and `null` keywords in Java?**
> Technically, in the Java Language Specification, `true`, `false`, and `null` are **reserved literals** (not keywords), though just like keywords, they **cannot** be used as identifiers.

**Q4. Is `String` a keyword in Java?**
> **No.** `String` is a predefined class in the `java.lang` package, which is why it starts with a capital `S`. All Java keywords are strictly lowercase.

**Q5. Which of these identifiers are valid in Java: `_salary`, `$amount`, `99acres`, `student_age`, `total-bill`, `_`?**
> * `_salary`, `$amount`, and `student_age` are **valid**.
> * `99acres` is **invalid** (starts with a digit).
> * `total-bill` is **invalid** (hyphen `-` is not permitted).
> * **Trap (`_` alone):** Starting in **Java 9**, a single underscore `_` by itself is a **keyword** and is invalid as an identifier (though `_salary` is valid!).
# 📌 Topic 08: Comments in Java

## 1. Core Concept
> **Comment:** Non-executable descriptive text written inside source code to explain logic, document behavior, or temporarily disable lines during testing.

* The Java compiler (`javac`) **completely ignores** all comments during compilation.
* Comments are **never** included in the `.class` bytecode file, so they add **zero size** to the compiled file and have **zero impact** on runtime performance.

---

## 2. The 3 Types of Comments in Java

| Type | Syntax | Purpose |
| :--- | :--- | :--- |
| **1. Single-Line Comment** | `// comment text` | Ignores everything from `//` to the end of that single line. |
| **2. Multi-Line Comment** | `/* ... */` | Ignores everything between `/*` and `*/` across one or multiple lines. |
| **3. Documentation Comment** | `/** ... */` | Used above classes/methods to generate HTML API documentation via the `javadoc` tool. |

### Example in Code
* **Package:** `basics` *(Conceptual Example)*
* **File:** `CommentDemo.java`

```java
package basics;

/**
 * Demonstrates all three types of comments in Java.
 */
public class CommentDemo {
	public static void main(String[] args) {
		// Single-line comment: Storing student age
		int age = 21;

		/* Multi-line comment:
		   The compiler skips this entire block
		   during bytecode generation. */
		System.out.println("Age: " + age);
	}
}
```
* **Output:**
```text
Age: 21
```

---

## 3. Common Mistakes & Tricky Cases

1. **Nesting Multi-Line Comments (`/* outer /* inner */ */`):**
   * **Invalid!** The first closing `*/` ends the comment block immediately, leaving the outer `*/` exposed—which causes a **Compile-Time Error**.
2. **Comment Symbols Inside String Quotes (`"/* Hello */"`):**
   * Inside double quotes `"..."`, `//` and `/* ... */` are treated as **normal text**, NOT comments!
   * `System.out.println("// Java");` prints `// Java`.
3. **Writing Bad / Redundant Comments:**
   * Avoid commenting obvious syntax (`// increment i by 1` above `i++;`). Good comments explain **why** a rule exists (`// Discount applies only after Rs. 1000`).

---

## 🎯 Interview Questions & Answers

**Q1. Do comments increase the size of the `.class` bytecode file or slow down program execution?**
> **No.** The compiler strips out all comments completely during compilation, so they do not exist in the `.class` bytecode file and have zero effect on execution speed.

**Q2. Can we nest a multi-line comment inside another multi-line comment (`/* outer /* inner */ */`)?**
> **No.** Multi-line comments cannot be nested in Java because the compiler closes the comment at the very first `*/` it finds, causing a Compile-Time Error on the remaining `*/`.

**Q3. Can we put a single-line comment `//` inside a multi-line comment `/* ... */`?**
> **Yes!** Everything inside `/* ... */` is ignored until `*/` appears, so `//` inside a multi-line comment is harmless.

**Q4. What is the difference between `/* ... */` and `/** ... */`?**
> `/* ... */` is a regular multi-line comment ignored by both the compiler and `javadoc`. `/** ... */` is a **Documentation Comment** ignored by the compiler (`javac`), but read by the **`javadoc` tool** to generate official API documentation pages.
# 📌 Topic 09: Variables & Data Types (Primitive vs. Non-Primitive)

## 1. Variables & Their 6 Characteristics
> **Variable:** A named block of memory created in RAM to store data temporarily during program execution.

1. We can store or fetch data using the **variable's name**.
2. A variable can store **only one value at a time** (assigning a new value overwrites the old one).
3. Data stored in a variable is **temporary** (cleared from RAM once execution finishes).
4. Every variable has a **lifespan** (how long it stays alive in memory).
5. Every variable has a **scope** (the `{ ... }` area where it is visible and accessible).
6. To declare any variable in Java, we **must** specify a **data type** (Java is **statically typed**).

### Three Ways to Write Variable Statements
1. **Declaration Statement:** Creates an empty container in memory.
   ```java
   int a;
   int x, y, z;
   ```
2. **Initialization Statement:** Assigns a value, variable, or expression to an already declared variable.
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
> **Data Type:** Defines what kind of container is created in memory, what values it can hold, and how many bytes of RAM it occupies.

```mermaid
flowchart TD
    DT["Java Data Types"] --> PRIM["1. Primitive Data Types (8)<br/>Stores a single value directly in its own memory block"]
    DT --> NONPRIM["2. Non-Primitive Data Types<br/>Stores reference/address of an object or array"]
    PRIM --> P1["Integer: byte, short, int, long"]
    PRIM --> P2["Floating-Point: float, double"]
    PRIM --> P3["Character: char"]
    PRIM --> P4["Boolean: boolean"]
    NONPRIM --> NP1["Class (String, Book, Scanner, etc.)"]
    NONPRIM --> NP2["Array (int[], String[])"]
    NONPRIM --> NP3["Interface & Enum"]
```

---

## 3. The 8 Primitive Data Types

| Category | Data Type | Size | Value Range | Default *(Global)* | Example Literal |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Integer** | `byte` | 1 byte (8 bits) | `-128` to `127` | `0` | `byte b = 100;` |
| **Integer** | `short` | 2 bytes (16 bits) | `-32,768` to `32,767` | `0` | `short s = 3000;` |
| **Integer** | `int` | 4 bytes (32 bits) | $-2^{31}$ to $2^{31}-1$ *(approx $\pm 2.14 \times 10^9$)* | `0` | `int a = 50000;` |
| **Integer** | `long` | 8 bytes (64 bits) | $-2^{63}$ to $2^{63}-1$ | `0L` | `long phone = 9876543210L;` |
| **Decimal** | `float` | 4 bytes (32 bits) | ~6–7 decimal digits precision | `0.0f` | `float price = 99.5f;` |
| **Decimal** | `double` | 8 bytes (64 bits) | ~15 decimal digits precision | `0.0d` | `double pi = 3.14159;` |
| **Character** | `char` | 2 bytes (16 bits) | `0` to `65,535` (Unicode) | `'\u0000'` *(null char)* | `char grade = 'A';` |
| **Boolean** | `boolean` | 1 bit *(JVM dependent)* | `true` or `false` | `false` | `boolean isPass = true;` |

> **Why `L` on `long` and `f` on `float`?**
> * Any whole number literal (`9876543210`) is treated as an `int` by default—adding `L` tells Java it is a `long`.
> * Any decimal literal (`99.5`) is treated as a `double` (8 bytes) by default—adding `f` makes it a 4-byte `float` so it fits without a compile error.

---

## 4. Non-Primitive Data Types & Reference Memory Model
> **Non-Primitive Data:** Complex or multi-valued data (such as a `Book` having title, author, and price, or a `String`). Every `class`, `interface`, `enum`, and array in Java acts as a **non-primitive data type**.

* **Primitive Variable:** Stores the **actual value** directly inside its memory block (`int a = 10;`).
* **Non-Primitive (Reference) Variable:** Stores the **memory address (reference)** pointing to an object in Heap memory—or `null` if no object is assigned yet.

```mermaid
flowchart LR
    subgraph STACK ["Stack Memory"]
        A["Primitive: int a = 10<br/>(Holds actual value 10)"]
        B1["Reference: Book b1 = 0x1<br/>(Holds memory address 0x1)"]
    end
    subgraph HEAP ["Heap Memory"]
        OBJ["Book Object (0x1)<br/>title, author, price"]
    end
    B1 -- "Points to" --> OBJ
```

### Primitive vs. Non-Primitive Comparison

| Feature | Primitive Data Types | Non-Primitive Data Types |
| :--- | :--- | :--- |
| **Count** | Fixed (**8 types**) | Unlimited (built-in + programmer-defined) |
| **Starts With** | Always **lowercase** (`int`, `char`) | Classes/Interfaces start with **Uppercase** (`String`, `Book`) |
| **What Variable Stores** | Actual data value | Memory reference (address) of an object, or `null` |
| **Can Hold `null`?** | ❌ No | ✅ Yes (`Book b1 = null;`) |
| **Default Value (Global)** | `0` / `0.0` / `false` / `'\u0000'` | `null` |

---

## 5. Local Variables vs. Global Variables

1. **Global Variables (Class-Level):** Declared directly inside a class body (outside methods). They automatically get **default values** from the JVM if not initialized.
2. **Local Variables:** Declared inside a **method** (like `main()`), **constructor**, or `{ ... }` block.

### The 3 Strict Rules of Local Variables
1. **Mandatory Initialization:** You **cannot** use or print a local variable without assigning a value first *(no default values are given by the JVM; causes Compile-Time Error)*.
2. **Block-Scoped Only:** Accessible only inside the `{ ... }` block where they are declared.
3. **No Duplicate Names:** You cannot declare two local variables with the same name in the same scope.

---

## 6. Practical Implementation in Eclipse

Your Eclipse project (`JavaBaiscs`) demonstrates non-primitive reference variables (`String` and `Book` holding `null`) inside package `Variable`.

* **Package:** `Variable`
* **File:** `Demo.java`

```java
package Variable;

public class Demo {

	public static void main(String[] args) {

		// Non-primitive String reference variable
		String s = "Sheela";
		System.out.println(s);

		// Non-primitive Book reference variable initialized to null (no object created yet)
		Book b1 = null;
		System.out.println(b1);

	}
}
```
* **Output:**
```text
Sheela
null
```
* **Key Learning:** A non-primitive variable like `Book b1` can hold `null` (meaning it points to no object yet), whereas writing `int x = null;` causes a Compile-Time Error because primitives cannot hold `null`.

---

## 7. Common Mistakes & Traps

1. **Using an uninitialized local variable:**
   ```java
   int x;
   System.out.println(x); // ❌ CTE: variable x might not have been initialized
   ```
2. **Forgetting `f` on `float`:**
   * `float f = 10.5;` $\rightarrow$ ❌ CTE (`possible lossy conversion from double to float`). Fix: `float f = 10.5f;`.
3. **Assigning a value outside `byte` range:**
   * `byte b = 128;` $\rightarrow$ ❌ CTE (`128` exceeds max `byte` value `127`).
4. **Using `1` or `0` for `boolean`:**
   * `boolean flag = 1;` $\rightarrow$ ❌ CTE! Unlike C/C++, Java booleans strictly accept `true` or `false`.

---

## 🎯 Interview Questions & Answers

**Q1. What is the fundamental memory difference between a Primitive variable and a Non-Primitive variable?**
> * A **Primitive variable** stores the **actual data value** directly inside its memory block.
> * A **Non-Primitive (Reference) variable** stores the **memory address (reference)** pointing to an object in Heap memory (or `null` if no object is assigned).

**Q2. Why do we need to add `f` at the end of a `float` value (`float x = 10.5f;`), while `d` is optional for `double`?**
> In Java, any decimal literal like `10.5` is treated as a `double` (8 bytes) by default. Assigning an 8-byte `double` directly into a 4-byte `float` without `f` causes a Compile-Time Error (`possible lossy conversion from double to float`).

**Q3. Why is `char` 2 bytes in Java instead of 1 byte like in C/C++?**
> Because Java uses **Unicode** (supporting international characters and symbols across world languages) rather than 1-byte ASCII, requiring **2 bytes** (`0` to `65,535`).

**Q4. Can we use a local variable without initializing it? What happens?**
> **No.** Local variables do not receive default values from the JVM. Using an uninitialized local variable causes a **Compile-Time Error** (`variable might not have been initialized`).

**Q5. How many primitive and non-primitive data types exist in Java?**
> There are strictly **8 primitive data types** (`byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`). There is **no fixed count** for non-primitive types—every `class`, `interface`, `enum`, and array is a non-primitive data type.

**Q6. Can a primitive variable store `null`?**
> **No.** Only non-primitive (reference) variables can hold `null`.
# 📌 Topic 10: Operators & `+` Operator Overloading Rules

## 1. Core Concept & Characteristics
> **Operator:** A predefined symbol understood by the Java compiler that performs a specific operation on one or more operands (values or variables).

### 3 Core Characteristics of Operators
1. **Every operator returns a result** (having both a **Data Type** and a **Data Value**):
   ```text
         10  +  2
             │
       ┌─────┴─────┐
       ▼           ▼
   Type: int    Data: 12
   ```
2. **Precedence:** Decides *which* operator executes first when multiple operators appear in one expression (e.g., `*`, `/`, `%` execute before `+` and `-`).
3. **Associativity:** Decides the direction of evaluation (`Left-to-Right` or `Right-to-Left`) when two operators have the **same precedence**.

---

## 2. Classification of Operators

```mermaid
flowchart TD
    OP["Java Operators"] --> BY_OP["Based on Number of Operands"]
    OP --> BY_TASK["Based on Task Performed"]
    BY_OP --> U["Unary (1 operand): ++, --, !"]
    BY_OP --> B["Binary (2 operands): +, -, *, /, %, ==, &&"]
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
1. **`+`** *(Addition / String Concatenation)*
2. **`-`** *(Subtraction)*
3. **`*`** *(Multiplication)*
4. **`/`** *(Division — returns **Quotient**)*
5. **`%`** *(Modulo — returns **Remainder**)*

### Division (`/`) & Modulo (`%`) Important Rules
* **Integer Division (`int / int`):** Truncates the decimal part (`17 / 5 = 3`).
* **Floating-Point Division:** If either operand is `float`/`double`, decimals are kept (`17.0 / 5 = 3.4`).
* **Divide by Zero Trap:**
  * Integer `10 / 0` $\rightarrow$ Throws **`ArithmeticException: / by zero`** at runtime.
  * Floating-point `10.0 / 0` $\rightarrow$ Prints **`Infinity`** (no exception!).

### Implicit Type Promotion Rule
When performing arithmetic on mixed numeric types, Java promotes the smaller type to the larger type following this chain:

```text
byte  <  short  <  int  <  long  <  float  <  double
         ▲
         │
        char (promotes to int via ASCII/Unicode value)
```

> **Crucial Rule:** Any arithmetic operation involving `byte`, `short`, or `char` automatically promotes the result to **at least `int`**!
> *(Example: `byte a = 10, b = 20; byte c = a + b;` $\rightarrow$ ❌ CTE because `a + b` returns an `int`!)*

---

## 4. Deep Dive: The `+` Operator (Addition vs. Concatenation)
The `+` operator is the **only overloaded operator in Java**:
* **Numeric Addition:** When both operands are numbers or `char`.
* **String Concatenation (Joining):** When **at least ONE** operand is a `String`.

### Complete Evaluation Matrix

| Expression | Operation Type | Result Type | Output Value | Reason |
| :--- | :--- | :--- | :--- | :--- |
| `4 + 9` | Addition | `int` | `13` | `int + int` $\rightarrow$ `int` |
| `4.9 + 8` | Addition | `double` | `12.9` | `double + int` $\rightarrow$ promoted to `double` |
| `'a' + 3` | Addition (ASCII) | `int` | `100` | `'a'` ASCII is `97` $\rightarrow$ `97 + 3 = 100` |
| `'a' + 'b'` | Addition (ASCII) | `int` | `195` | `97 + 98 = 195` (`char + char` $\rightarrow$ `int`) |
| `true + 9` | **Invalid** | **CTE** | **Error** | Booleans cannot participate in arithmetic |
| `"abc" + 9` | Concatenation | `String` | `"abc9"` | One operand is `String` $\rightarrow$ joins text |
| `"xyz" + "PQR"` | Concatenation | `String` | `"xyzPQR"` | `String + String` $\rightarrow$ `String` |

### Left-to-Right Precedence Trap with `String`
```java
System.out.println(10 + 20 + "Java");  // Output: "30Java"   (10+20 = 30 first, then + "Java")
System.out.println("Java" + 10 + 20);  // Output: "Java1020" ("Java"+10 = "Java10" first, then + 20)
System.out.println("Java" + (10 + 20));// Output: "Java30"   (Parentheses execute first!)
```

---

## 5. Unary (`++`, `--`) & Compound Assignment (`+=`, `-=`) Quick Guide

### A. Pre vs. Post Increment/Decrement
* **Pre (`++a` / `--a`):** Change the value **first**, then use the updated value in the expression.
* **Post (`a++` / `a--`):** Use the **current** value in the expression first, then change the value afterward.

```java
int a = 5;
int x = a++; // x gets 5, then 'a' becomes 6
int y = ++a; // 'a' becomes 7 first, then y gets 7
```

### B. Compound Assignment Operators (`+=`, `-=`, `*=`, `/=`, `%=`)
* Shorthand for modifying a variable (`x += 5;` is equivalent to `x = (type of x)(x + 5);`).
* **Interview Bonus:** Compound operators automatically perform **implicit narrowing**!
  ```java
  byte b = 10;
  // b = b + 5; // ❌ CTE: b + 5 is int
  b += 5;       // ✅ Valid! Implicitly casts back to byte (15)
  ```

---

## 6. Practical Implementation in Eclipse

### Example 1: `+` Operator Overloading & Precedence (`Operator/Addition.java`)
* **Package:** `Operator`
* **File:** `Addition.java`

```java
package Operator;

public class Addition {
	public static void main(String[] args) {

		double res = 5.7 + 8; // double + int -> promoted to double
		System.out.println("Result is :" + res);

		System.out.println('a' + 7);   // char + int -> 97 + 7 = 104
		System.out.println('a' + "9"); // char + String -> concatenation ("a9")

		int a = 40;
		int b = 60;

		// Notice parentheses around (a + b) and (a - b) so addition/subtraction happens before concatenation!
		System.out.println("addition of " + a + " and " + b + " is " + (a + b));
		System.out.println("subtraction of " + a + " and " + b + " is " + (a - b));

		// '*' has higher precedence than '+', so a * b executes before concatenation automatically
		System.out.println("multiplication of " + a + " and " + b + " is " + a * b);
	}
}
```
* **Output:**
```text
Result is :13.7
104
a9
addition of 40 and 60 is 100
subtraction of 40 and 60 is -20
multiplication of 40 and 60 is 2400
```

### Example 2: Division `/` vs. Modulo `%` (`Operator/Test.java`)
* **Package:** `Operator`
* **File:** `Test.java`

```java
package Operator;

public class Test {

	public static void main(String[] args) {
		int a = 20;
		double b = 6;

		System.out.println(a / b); // Quotient (int / double -> double)
		System.out.println(a % b); // Remainder (20 % 6.0 -> 2.0)

	}
}
```
* **Output:**
```text
3.3333333333333335
2.0
```

---

## 🎯 Interview Questions & Answers

**Q1. Does Java support Operator Overloading?**
> User-defined operator overloading is **not supported** in Java. However, Java internally overloads the **`+` operator** to perform both numeric addition and `String` concatenation.

**Q2. What will `System.out.println('A' + 'B');` print, and why?**
> It prints **`131`** (an `int`), NOT `"AB"`. Because single quotes denote `char` literals, Java converts `'A'` (`65`) and `'B'` (`66`) to their ASCII/Unicode integer values and adds them together.

**Q3. What is the difference between `10 + 20 + "Java"` and `"Java" + 10 + 20`?**
> Expressions evaluate **Left-to-Right** when operators share the same precedence:
> * `10 + 20 + "Java"` $\rightarrow$ First `10 + 20` adds to `30`, then `30 + "Java"` concatenates to **`"30Java"`**.
> * `"Java" + 10 + 20` $\rightarrow$ First `"Java" + 10` becomes `"Java10"` (a `String`), then `"Java10" + 20` concatenates to **`"Java1020"`**.

**Q4. What is the difference between the `/` operator and the `%` operator?**
> * `/` (Division) gives the **quotient** *(e.g., `17 / 5 = 3`)*.
> * `%` (Modulo) gives the **remainder** *(e.g., `17 % 5 = 2`)*.

**Q5. Why does `byte b = 10; b = b + 1;` fail to compile, while `b += 1;` and `b++;` compile fine?**
> In `b = b + 1;`, `b + 1` promotes `byte` to `int`, which cannot fit back into `byte` without casting. Both `b += 1` and `b++` perform an **automatic implicit cast** back to `byte`.

**Q6. What happens when you execute `10 / 0` vs. `10.0 / 0` in Java?**
> * `10 / 0` (integer division by zero) throws **`ArithmeticException: / by zero`** at runtime.
> * `10.0 / 0` (floating-point division by zero) does **not** throw an exception—it evaluates to **`Infinity`**.
# 📌 Topic 11: Practical Java Programs (Arithmetic & Formula Lab)

This lab applies **Variables**, **Data Types (`int`, `double`)**, and **Arithmetic Operators (`+`, `-`, `*`, `/`, `%`)** to solve classic real-world calculation problems.

---

## Program 1: Rectangle Area & Perimeter
* **Formulas:**
  * $\text{Area} = \text{length} \times \text{breadth}$
  * $\text{Perimeter} = 2 \times (\text{length} + \text{breadth})$

* **Package:** `Operator`
* **File:** `Rectangle.java`

```java
package Operator;

public class Rectangle {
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
* **Output:**
```text
Area of Rectangle: 100.0
Perimeter of Rectangle: 41.0
```
* **Key Point:** Parentheses in `2 * (length + breadth)` are mandatory because `*` has higher precedence than `+`. Without parentheses, `2 * length + breadth` would produce the wrong answer.

---

## Program 2: Area of a Circle
* **Formula:** $\text{Area} = \pi \times r^2$

* **Package:** `Operator`
* **File:** `Circle.java`

```java
package Operator;

public class Circle {
	public static void main(String[] args) {
		double radius = 5.0;
		final double PI = 3.14159; // 'final' makes PI a constant that cannot be modified

		double area = PI * radius * radius;

		System.out.println("Radius of Circle: " + radius);
		System.out.println("Area of Circle  : " + area);
	}
}
```
* **Output:**
```text
Radius of Circle: 5.0
Area of Circle  : 78.53975
```

---

## Program 3: Temperature Conversion (Celsius to Fahrenheit)
* **Formula:** $F = \left(C \times \frac{9}{5}\right) + 32$

* **Package:** `Operator`
* **File:** `TemperatureConversion.java`

```java
package Operator;

public class TemperatureConversion {
	public static void main(String[] args) {
		double celsius = 37.0;

		// Use 9.0 / 5 (not 9 / 5) so Java performs decimal division (1.8) instead of integer division (1)
		double fahrenheit = (celsius * 9.0 / 5) + 32;

		System.out.println(celsius + "°C in Fahrenheit is: " + fahrenheit + "°F");
	}
}
```
* **Output:**
```text
37.0°C in Fahrenheit is: 98.6°F
```

> **Classic Beginner Bug (`9 / 5` vs. `9.0 / 5`):**
> If you write `celsius * (9 / 5) + 32`, Java evaluates `9 / 5` first as `int / int = 1` (losing `.8`!), giving the wrong result `69.0°F` instead of `98.6°F`. Always make at least one operand a `double` (`9.0`).

---

## Program 4: Simple Interest Calculation
* **Formula:** $\text{Simple Interest} = \frac{P \times R \times T}{100}$

* **Package:** `Operator`
* **File:** `SimpleInterest.java`

```java
package Operator;

public class SimpleInterest {
	public static void main(String[] args) {
		double principal = 10000.0;
		double rateOfInterest = 7.5;
		int timePeriodYears = 3;

		double simpleInterest = (principal * rateOfInterest * timePeriodYears) / 100;

		System.out.println("Simple Interest: " + simpleInterest);
	}
}
```
* **Output:**
```text
Simple Interest: 2250.0
```

---

## Program 5: Shopping Bill (Discount + GST Calculation)
* **Business Logic:**
  1. Sum the prices of 3 products (**Total MRP**).
  2. Deduct a **20% discount** from Total MRP.
  3. Add **18% GST** on top of the **discounted price** to get the final bill.

```mermaid
flowchart LR
    MRP["Total MRP<br/>(2500.0)"] -->|"- 20% Discount (-500.0)"| DISC["Discounted Price<br/>(2000.0)"]
    DISC -->|"+ 18% GST (+360.0)"| FINAL["Final Bill<br/>(2360.0)"]
```

* **Package:** `Operator`
* **File:** `ShoppingBill.java`

```java
package Operator;

public class ShoppingBill {
	public static void main(String[] args) {
		double product1 = 1200.0;
		double product2 = 850.0;
		double product3 = 450.0;

		double totalMRP = product1 + product2 + product3;
		double discount = totalMRP * 0.20;           // 20% discount
		double discountedPrice = totalMRP - discount;

		double gst = discountedPrice * 0.18;         // 18% GST added to discounted price
		double finalBill = discountedPrice + gst;

		System.out.println("Total MRP        : " + totalMRP);
		System.out.println("Discount (20%)   : -" + discount);
		System.out.println("Discounted Price : " + discountedPrice);
		System.out.println("GST (18%)        : +" + gst);
		System.out.println("Final Total Bill : " + finalBill);
	}
}
```
* **Output:**
```text
Total MRP        : 2500.0
Discount (20%)   : -500.0
Discounted Price : 2000.0
GST (18%)        : +360.0
Final Total Bill : 2360.0
```

---

## Program 6 (Interview Classic): Swap Two Numbers Without a Third Variable
* **Package:** `Operator`
* **File:** `SwapNumber.java` *(From your Eclipse project)*

```java
package Operator;

public class SwapNumber {
	public static void main(String[] args) {
		int a = 10;
		int b = 20;

		System.out.println("Original a is: " + a + " and Original b is: " + b);

		a = a + b; // 10 + 20 = 30
		b = a - b; // 30 - 20 = 10
		a = a - b; // 30 - 10 = 20

		System.out.println("Swapped a is: " + a + " and Swapped b is: " + b);
	}
}
```
* **Output:**
```text
Original a is: 10 and Original b is: 20
Swapped a is: 20 and Swapped b is: 10
```

---

## 🎯 Interview Questions & Answers

**Q1. In the Celsius-to-Fahrenheit program, why must we write `(celsius * 9.0 / 5) + 32` instead of `celsius * (9 / 5) + 32`?**
> In Java, `9 / 5` divides two `int` values, which truncates the decimal part and evaluates to **`1`** instead of `1.8`. Using `9.0 / 5` promotes the calculation to `double` (`1.8`), giving the accurate temperature.

**Q2. Why did we use `double` instead of `int` for the Shopping Bill and Simple Interest calculations?**
> Percentage calculations like `20%` (`0.20`), `18%` (`0.18`), and interest rates like `7.5%` produce decimal values. Using `int` would truncate fractional amounts and give inaccurate totals.

**Q3. In the Shopping Bill calculation, is GST applied on Total MRP or Discounted Price?**
> Real-world billing applies GST on the **discounted selling price** (after subtracting the discount), not on the original MRP. Also remember GST is **added** (`+`), not subtracted.

**Q4. How can you swap two integers `a` and `b` without using a temporary third variable?**
> Using arithmetic `+` and `-`:
> ```java
> a = a + b;
> b = a - b;
> a = a - b;
> ```
---
# 📌 Topic 12: Assignment & Relational Operators

## 1. Assignment Operator (`=`)
> **Assignment Operator:** A binary operator used to store (assign) the right-hand side value, variable, or expression result into the left-hand side variable.

* **Syntax:**
  ```java
  variable = value / variable / expression;
  ```
* **Associativity:** **Right-to-Left** — Java evaluates everything on the right side first, then stores the result in the left-side variable.
* **Mandatory Rule:** The left-hand side **must** always be a variable (`10 = a;` causes a Compile-Time Error).

```java
int a = 10;          // Assigning a literal value
int b = a;           // Assigning another variable's value
int c = a + b * 2;   // Evaluates right side (10 + 20 = 30), then stores in c
```

### Chained Assignment Trap (Right-to-Left)
```java
int x, y, z;
x = y = z = 50;      // ✅ Valid: z gets 50 -> y gets 50 -> x gets 50

// int p = q = 50;   // ❌ CTE: q is not declared yet!
```

---

## 2. Relational Operators (`<`, `>`, `>=`, `<=`, `==`, `!=`)
> **Relational Operators:** Binary operators used to compare two operands and check the relationship between them.

### Key Rules & Characteristics
1. All 6 relational operators are **binary operators** (require 2 operands).
2. Every relational operator **always returns a `boolean`** result (`true` or `false`).
3. **Ordering Operators (`<`, `>`, `<=`, `>=`):**
   * Work **only** on numeric types (`byte`, `short`, `int`, `long`, `float`, `double`) and `char` (compared via their ASCII/Unicode numeric value).
   * **Cannot** be applied to `boolean` or `String` (causes a Compile-Time Error).
4. **Equality Operators (`==`, `!=`):**
   * Work on **all** primitive types (including `boolean`) as well as non-primitive references (like `String`).

```mermaid
flowchart TD
    REL["Relational Operators (Always return boolean)"] --> ORD["Ordering: &lt;, &gt;, &lt;=, &gt;=<br/>Numbers &amp; char ONLY<br/>(❌ boolean / String)"]
    REL --> EQ["Equality: ==, !=<br/>All primitives (including boolean)<br/>&amp; object references"]
```

### Complete Evaluation Matrix

| Expression | Evaluation / Conversion | Result | Reason |
| :--- | :--- | :---: | :--- |
| `10 > 5` | `10 > 5` | `true` | `10` is greater than `5` |
| `5 > 15` | `5 > 15` | `false` | `5` is not greater than `15` |
| `'a' > 10` | `97 > 10` | `true` | `'a'` promotes to ASCII `97` |
| `'a' > 'a'` | `97 > 97` | `false` | `97` is equal to `97`, not strictly greater |
| `true > false` | **Invalid** | **CTE** | Ordering (`>`) cannot be used on `boolean` |
| `"Hi" > "Hi"` | **Invalid** | **CTE** | Ordering (`>`) cannot be used on `String` |
| `10 == 10` | `10 == 10` | `true` | Both values are equal |
| `10 == 10.0` | `10.0 == 10.0` | `true` | `int` widens to `double` before comparison |
| `9 != 8` | `9 != 8` | `true` | `9` is not equal to `8` |
| `'a' == 97` | `97 == 97` | `true` | `'a'` ASCII value equals `97` |
| `true == false` | `true == false` | `false` | Equality (`==`) works on `boolean` |
| `false == false` | `false == false` | `true` | Both boolean operands are `false` |
| `"Hi" == "Hi"` | Reference match | `true` | Both point to the same String literal |

---

## 3. Practical Implementation in Eclipse

Your Eclipse project demonstrates relational comparisons (`>=`) in `Demo.java` to check whether a mobile phone fits inside a customer's budget:

* **Package:** *(default package)*
* **File:** `Demo.java`

```java
// Relational Operator
public class Demo {
	public static void main(String[] args) {
		int price1 = 15000; // Mobile 1
		int budget = 10000;
		int price2 = 8000;  // Mobile 2

		System.out.println(budget >= price1); // 10000 >= 15000 -> false
		System.out.println(budget >= price2); // 10000 >= 8000  -> true
	}
}
```
* **Output:**
```text
false
true
```

---

## 4. Common Mistakes & Traps

1. **Confusing `=` (Assignment) with `==` (Equality):**
   * Writing `if (x = 20)` in `C/C++` compiles, but in **Java** it throws a **Compile-Time Error** (`int cannot be converted to boolean`).
2. **Chaining relational operators like `10 < 20 < 30`:**
   * Java evaluates `10 < 20` $\rightarrow$ `true`, and then tries `true < 30` $\rightarrow$ **Compile-Time Error**! Use logical `&&` instead: `(10 < 20 && 20 < 30)`.
3. **Floating-point precision trap (`0.1 + 0.2 == 0.3`):**
   * In binary floating-point arithmetic, `0.1 + 0.2` is `0.30000000000000004`, so `0.1 + 0.2 == 0.3` evaluates to **`false`**!

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between `=` and `==` in Java?**
> * `=` is the **Assignment Operator**, which assigns the right-side value into the left-side variable.
> * `==` is the **Relational Equality Operator**, which compares two operands and returns a `boolean` (`true` or `false`).

**Q2. Why does `'a' > 10` compile and return `true`, whereas `"Hi" > "Hi"` gives a Compile-Time Error?**
> In Java, `char` is stored as a 16-bit Unicode integer, so `'a'` is promoted to `97` and compared numerically (`97 > 10`). `String` is a non-primitive object, and ordering operators (`<`, `>`, `<=`, `>=`) cannot compare objects or booleans.

**Q3. What happens if you write `int x = 10; if (x = 20)` in Java?**
> It throws a **Compile-Time Error** (`incompatible types: int cannot be converted to boolean`) because `x = 20` evaluates to the `int` value `20`, whereas `if(...)` strictly requires a `boolean`.

**Q4. Can we chain relational operators like `10 < 20 < 30` in Java?**
> **No.** Java evaluates `10 < 20` first (producing `true`), and then tries to evaluate `true < 30`, causing a **Compile-Time Error** because `<` cannot compare a `boolean` with an `int`.

**Q5. What is the output of `System.out.println('a' == 97.0);`?**
> **`true`**. Both `'a'` (`97`) and `97.0` promote to `double` (`97.0 == 97.0`), which is `true`.

# 📌 Topic 13: Conditional (Ternary) Operator (`? :`)

## 1. Core Concept & Syntax
> **Conditional Operator (`? :`):** The **only ternary operator** in Java (operates on **3 operands**). It works as a compact one-line decision-maker that chooses between two values based on a `boolean` condition.

### Syntax
```java
datatype result = (Condition) ? Expression_If_True : Expression_If_False;
//                 Operand 1        Operand 2            Operand 3
```

---

## 2. Execution Workflow

```mermaid
flowchart TD
    COND["Evaluate Operand 1:<br/>Condition (must be boolean)"]
    COND -- "true" --> OP2["Evaluate & Return Operand 2<br/>(value / variable / expression)"]
    COND -- "false" --> OP3["Evaluate & Return Operand 3<br/>(value / variable / expression)"]
    OP2 --> RES["Store or Print Result"]
    OP3 --> RES
```

---

## 3. Important Rules
1. **Operand 1** must strictly evaluate to a **`boolean`** (`true` or `false`).
2. **Only one branch executes:** If Operand 1 is `true`, **only Operand 2** runs (Operand 3 is skipped); if `false`, **only Operand 3** runs.
3. **Operands 2 and 3 must return a value:** Neither branch can be a `void` method call (e.g., `System.out.println(...)` inside `? :` causes a Compile-Time Error).
4. **Cannot stand alone:** A ternary expression **must** return its result into a variable, `return` statement, or method argument like `System.out.println(...)`. Writing `a > b ? a : b;` alone is a Compile-Time Error.
5. **Type Compatibility:** If assigning to a variable (`int x = ...`), both Operand 2 and Operand 3 must be compatible with that variable's data type.

---

## 4. Code Examples & Practical Implementation

### Example 1: Weather Decision
```java
public class WeatherDecision {
	public static void main(String[] args) {
		boolean isRaining = true;

		String res = isRaining ? "Take the Umbrella" : "Take the sunglasses";

		System.out.println(res); // Output: Take the Umbrella
	}
}
```

### Example 2: Largest of Two Numbers
```java
public class MaxOfTwo {
	public static void main(String[] args) {
		int a = 25, b = 40;
		int max = (a > b) ? a : b;
		System.out.println("Greater number is: " + max); // Output: 40
	}
}
```

### Example 3: Nested Ternary — Smallest of Three Numbers (From Eclipse Project)
* **Package:** *(default package)*
* **File:** `SmallestNum.java`

```java
public class SmallestNum {
	public static void main(String[] args) {
		int a = 10, b = 30, c = 8;

		// Nested ternary formatted for readability:
		// If a < b -> compare a with c; else -> compare b with c
		int smallest = (a < b) ? ((a < c) ? a : c) : ((b < c) ? b : c);
		System.out.println(smallest); // Output: 8
	}
}
```

---

## 5. Common Mistakes & Traps

1. **Writing `System.out.println()` inside Operand 2 or Operand 3:**
   ```java
   // ❌ Compile-Time Error: println() returns void, not a value!
   // (a > b) ? System.out.println(a) : System.out.println(b);
   ```
   **Fix:** Wrap the ternary *inside* `System.out.println(...)`:
   ```java
   System.out.println((a > b) ? a : b); // ✅ Valid!
   ```
2. **Swapped variable bug in nested ternary:**
   * Always trace `(a > b) ? ((a > c) ? a : c) : ((b > c) ? b : c)` carefully—a common mistake is accidentally writing `b` instead of `c` in the first inner branch!
3. **Forgetting parentheses in complex expressions:**
   * The ternary operator has very low precedence, so wrap `(a > b)` and nested ternaries in parentheses for clarity and safety.

---

## 🎯 Interview Questions & Answers

**Q1. Why is `? :` called a Ternary Operator?**
> Because it is the only operator in Java that takes **three operands**: the boolean condition (`Operand 1`), the true-result expression (`Operand 2`), and the false-result expression (`Operand 3`).

**Q2. Can we write `System.out.println(10 > 5 ? "Hello" : 100);` where Operand 2 is `String` and Operand 3 is `int`?**
> **Yes!** Inside `System.out.println(...)`, Java resolves the common supertype (`Object`) and prints `"Hello"`. However, assigning it to a `String` variable (`String s = 10 > 5 ? "Hello" : 100;`) throws a **Compile-Time Error** because `100` is not a `String`.

**Q3. Can we nest ternary operators to find the largest of 3 numbers (`a`, `b`, `c`)?**
> **Yes:**
> `int max = (a > b) ? ((a > c) ? a : c) : ((b > c) ? b : c);`
> *(However, in real projects, `if-else` is preferred over deeply nested ternaries for readability.)*

**Q4. When should you use the Ternary Operator instead of an `if-else` block?**
> Use the ternary operator when you simply need to **pick one of two values and assign or return it** cleanly in a single line. Use `if-else` when you need to run **multiple statements** or complex logic blocks.

**Q5. What is the output of `int x = 5; int y = (x > 10) ? ++x : x++;` and what is `x` afterward?**
> `x > 10` is `false`, so **only `x++`** executes (`++x` is skipped!). `y` gets **`5`** (post-increment returns old value), and `x` becomes **`6`**.

# 📌 Topic 14: Variable Scope & Shadowing Rules

## 1. Core Concept: Scope & Lifetime
* **Scope:** The region (`{ ... }` block) of a program where a variable is visible and can be accessed.
* **Lifetime:** How long a variable stays alive in memory before being destroyed.

### The 2 Golden Rules of Scope
1. **No Duplicate Names in the Same Scope:** You **cannot** declare two variables with the **same name** inside the same `{ ... }` scope (or an outer enclosing local scope)—doing so throws a **Compile-Time Error (`variable is already defined`)**.
2. **Variable Shadowing (Local vs. Global):** A **local variable** inside a method *can* have the exact same name as a **global (class-level) variable**. Inside that method, the local variable hides (**shadows**) the global variable.

---

## 2. Visual Scope Hierarchy

```mermaid
flowchart TB
    subgraph CLASS ["Class Scope: public class Book"]
        G["static int a = 0; (Global Scope — accessible everywhere in class)"]
        subgraph MAIN ["Method Scope: main()"]
            L1["int a = 10; (Local Scope — shadows global 'a' inside main)"]
            subgraph INNER ["Inner Block Scope { ... }"]
                L2["int b = 40; (Exists ONLY inside this inner block)"]
            end
        end
    end
```

---

## 3. Practical Implementation in Eclipse (`Variable/Book.java`)

Your Eclipse project demonstrates global scope, local shadowing, and inner block scope in `Variable/Book.java`:

* **Package:** `Variable`
* **File:** `Book.java`

```java
package Variable;

public class Book {
	// Global (Static / Class-level) variable -> default value is 0
	static int a;

	public static void main(String[] args) {

		int a = 10; // Local variable 'a' shadows global 'a'
		System.out.println(a);      // Output: 10 (Local variable gets priority)
		System.out.println(Book.a); // Output: 0  (Access global variable using ClassName.var)

		{ // Inner Block Scope Starts
			int b = 40;
			System.out.println(a);  // Output: 10 ('a' is still visible inside inner block)
			System.out.println(b);  // Output: 40 ('b' is inside its own block)
		} // Inner Block Scope Ends -> 'b' is destroyed!

		// System.out.println(b);   // ❌ CTE: cannot find symbol 'b' (outside its block scope)
	}
}
```
* **Output:**
```text
10
0
10
40
```

---

## 4. Scope Rules Summary Table

| Variable Location | Scope (Where Accessible) | Shadowing Allowed? | Duplicate Name in Same/Nested Local Block? |
| :--- | :--- | :--- | :--- |
| **Global (Class Body)** | Throughout the entire class | Can be shadowed by a local variable | ❌ Not allowed twice in class body |
| **Method Local (`main`)** | From declaration line until the method's closing `}` | Shadows global variable of same name | ❌ Cannot re-declare inside inner `{ }` block |
| **Inner Block (`{ ... }`)** | Only inside that specific `{ ... }` block | Can share name with a global variable | ✅ Sequential separate `{ }` blocks can reuse the name |

---

## 5. Common Mistakes & Traps

1. **Declaring a variable in an inner block with the same name as an outer local variable:**
   ```java
   int a = 10;
   {
       // int a = 20; // ❌ CTE: variable a is already defined in method main
   }
   ```
   *(Shadowing only works between **Global** and **Local** variables—NOT between two nested local blocks!)*
2. **Accessing a block variable after `}` closes:**
   * Once `{ int b = 40; }` ends, `b` no longer exists. Trying to print `b` afterward causes a Compile-Time Error.
3. **Forgetting `ClassName.` when accessing a shadowed `static` variable:**
   * Writing `a = 50;` inside `main()` updates the **local** `a`, not the global `Book.a`.

---

## 🎯 Interview Questions & Answers

**Q1. Why does `public static class Book` at the top level cause a Compile-Time Error?**
> Top-level classes in Java **cannot** be declared `static` (only nested/inner classes inside another class can be `static`). A top-level class can only use `public`, `default` (package-private), `final`, or `abstract`.

**Q2. If a global variable and a local variable have the exact same name `a`, which one gets printed when you write `System.out.println(a)`?**
> The **local variable** gets printed because local scope always takes priority inside the method. To access the shadowed `static` global variable inside the same method, use `ClassName.a` (e.g., `Book.a`).

**Q3. Can we declare a variable with the same name `b` in two separate sequential `{ ... }` blocks inside `main()`?**
> **Yes!** Once the first `{ int b = 40; }` block closes, `b` is destroyed from memory, so declaring `int b = 50;` in a second separate `{ ... }` block afterward is completely valid.

**Q4. Can an inner `{ ... }` block shadow a local variable declared in the enclosing method?**
> **No.** Java does **not** allow a local block to declare a variable with the same name as an active local variable in the outer enclosing method—that throws a Compile-Time Error (`variable is already defined`).
# 📌 Topic 15: Logical Operators (`&&`, `||`, `!`) & Short-Circuiting

## 1. Core Concept
> **Logical Operators:** Operators used to combine or invert `boolean` conditions (usually relational expressions) to make compound decisions. Every logical operator **always returns a `boolean`** (`true` or `false`).

### The 3 Logical Operators in Java
1. **Logical AND (`&&`)** — Binary operator (`true` only if **all** conditions are `true`)
2. **Logical OR (`||`)** — Binary operator (`true` if **at least one** condition is `true`)
3. **Logical NOT (`!`)** — Unary operator (inverts `true` $\leftrightarrow$ `false`)

> **Precedence Order:** `!` (highest) $\rightarrow$ `&&` $\rightarrow$ `||` (lowest)

---

## 2. Logical AND (`&&`) & Short-Circuiting
* Returns `true` **only when BOTH conditions are `true`**.
* If **any one condition is `false`**, the entire result is `false`.
* **Short-Circuit Rule (`&&`):** If Condition 1 ($C_1$) is `false`, Java **does NOT evaluate** Condition 2 ($C_2$) at all—because `false && anything` is guaranteed to be `false` (`X` = skipped).

### Truth Table (`&&`)

| Condition 1 ($C_1$) | Condition 2 ($C_2$) | Final Result ($R$) | Evaluation Note |
| :---: | :---: | :---: | :--- |
| `true` (`T`) | `true` (`T`) | **`true` (`T`)** | Both must be checked |
| `true` (`T`) | `false` (`F`) | **`false` (`F`)** | $C_1$ is true, so $C_2$ is checked |
| `false` (`F`) | `X` *(Skipped)* | **`false` (`F`)** | **Short-circuited!** $C_2$ is ignored |

```mermaid
flowchart LR
    C1["Evaluate C1"] -->|"false"| F["Return false immediately<br/>(C2 SKIPPED!)"]
    C1 -->|"true"| C2["Evaluate C2"] --> R["Return result of C2"]
```

### Code Examples

#### Example 1: Largest of 3 Numbers using `&&` and Ternary Operator
```java
public class LargestOfThree {
	public static void main(String[] args) {
		int a = 10, b = 20, c = 30;

		String res = (a > b && a > c) ? (a + " is greater") :
		             (b > c)          ? (b + " is greater") : (c + " is greater");

		System.out.println(res); // Output: 30 is greater
	}
}
```

#### Example 2: Mobile Purchase Filter (Budget + Brand + Color)
```java
public class MobilePurchase {
	public static void main(String[] args) {
		// Customer Requirements
		int budget = 10000;
		String brandExpected = "Poco";
		String colorExpected = "Black";

		// Available Mobile Details
		int priceOfMobile = 7000;
		String brandOfMobile = "Poco";
		String colorOfMobile = "Blue";

		// Note: Use .equals() to compare String text content accurately
		String res = (priceOfMobile <= budget &&
		              brandOfMobile.equals(brandExpected) &&
		              colorOfMobile.equals(colorExpected))
		              ? "Eligible to buy" : "Not eligible to buy";

		System.out.println(res); // Output: Not eligible to buy (Color is Blue, not Black)
	}
}
```

---

## 3. Logical OR (`||`) & Short-Circuiting
* Returns `true` if **AT LEAST ONE condition is `true`**.
* Returns `false` **only when ALL conditions are `false`**.
* **Short-Circuit Rule (`||`):** If Condition 1 ($C_1$) is `true`, Java **does NOT evaluate** Condition 2 ($C_2$) at all—because `true || anything` is guaranteed to be `true` (`X` = skipped).

### Truth Table (`||`)

| Condition 1 ($C_1$) | Condition 2 ($C_2$) | Final Result ($R$) | Evaluation Note |
| :---: | :---: | :---: | :--- |
| `true` (`T`) | `X` *(Skipped)* | **`true` (`T`)** | **Short-circuited!** $C_2$ is ignored |
| `false` (`F`) | `true` (`T`) | **`true` (`T`)** | $C_1$ is false, so $C_2$ is checked |
| `false` (`F`) | `false` (`F`) | **`false` (`F`)** | Both are false |

```mermaid
flowchart LR
    C1["Evaluate C1"] -->|"true"| T["Return true immediately<br/>(C2 SKIPPED!)"]
    C1 -->|"false"| C2["Evaluate C2"] --> R["Return result of C2"]
```

### Code Example: Color Preference
```java
public class ColorChoice {
	public static void main(String[] args) {
		String color1 = "Black";
		String color2 = "Red";
		String availableColor = "Red";

		String res = (availableColor.equals(color1) || availableColor.equals(color2))
		             ? "Ready to buy" : "Not ready to buy";

		System.out.println(res); // Output: Ready to buy
	}
}
```

---

## 4. Logical NOT (`!`)
* It is a **Unary Operator** (takes a single `boolean` operand).
* Used to **negate (invert)** a boolean result (`true` becomes `false`, and `false` becomes `true`).
* **Syntax:** `!(boolean_expression)`

### Truth Table (`!`)

| Input ($C_1$) | Output (`!C_1`) |
| :---: | :---: |
| `true` (`T`) | **`false` (`F`)** |
| `false` (`F`) | **`true` (`T`)** |

### Code Example
```java
public class NotOperatorDemo {
	public static void main(String[] args) {
		String color1 = "Black";
		String availableColor = "Red";

		String res = !(color1.equals(availableColor)) ? "Ready to buy" : "Not ready to buy";

		System.out.println(res); // Output: Ready to buy (!(false) -> true)
	}
}
```

---

## 5. Short-Circuit Side-Effect Trap (Classic Interview Output Question)

Because `&&` and `||` skip the second condition when the answer is already known, any `++` or `--` inside the skipped condition **will NOT execute**:

```java
int x = 10;
boolean res1 = (x > 20) && (++x > 5); // x > 20 is false -> ++x is SKIPPED!
System.out.println(x);                // Output: 10 (NOT 11!)

int y = 10;
boolean res2 = (y < 20) || (++y > 5); // y < 20 is true  -> ++y is SKIPPED!
System.out.println(y);                // Output: 10 (NOT 11!)
```

---

## 🎯 Interview Questions & Answers

**Q1. Why are `&&` and `||` called "Short-Circuit" Logical Operators?**
> Because Java stops evaluating the remaining conditions as soon as the final result is guaranteed:
> * In `C1 && C2`, if `C1` is `false`, `C2` is skipped.
> * In `C1 || C2`, if `C1` is `true`, `C2` is skipped.
> This improves performance and safely guards expressions (for example, `str != null && str.length() > 0` prevents a `NullPointerException` when `str` is `null`).

**Q2. What is the difference between Logical AND (`&&`) and Bitwise AND (`&`) when used with booleans?**
> * `&&` **short-circuits**: if the left side is `false`, the right side is never evaluated.
> * `&` **does NOT short-circuit**: it always evaluates both sides, even when the left side is already `false`.

**Q3. Can we apply Logical Operators (`&&`, `||`, `!`) to integers like `10 && 20` or `!5` in Java?**
> **No.** Unlike C/C++, Java strictly requires `boolean` operands for logical operators. Writing `10 && 20` or `!5` causes a **Compile-Time Error**.

**Q4. What is the precedence order between `!`, `&&`, and `||`?**
> `!` (NOT) has the highest precedence, followed by `&&` (AND), and then `||` (OR). For example, `true || false && false` evaluates `false && false` first (`false`), then `true || false` $\rightarrow$ **`true`**.
# 📌 Topic 16: Operator Practice Lab (8 Ternary & Logical Programs)

This lab strengthens your mastery of **Relational Operators (`<`, `>`, `<=`, `>=`, `==`)**, **Logical Operators (`&&`, `||`)**, and the **Ternary Operator (`? :`)** by solving 8 classic decision problems **using only operators** (without `if-else`).

---

## Program 1: Check Whether a Number is Positive, Negative, or Zero
* **Logic:** First check `num > 0`; if false, use a second ternary to distinguish `num < 0` from `0`.

```java
package operatorslab;

public class CheckSign {
	public static void main(String[] args) {
		int num = -15;
		String res = (num > 0) ? "Positive" : (num < 0) ? "Negative" : "Zero";
		System.out.println(num + " is: " + res);
	}
}
```
* **Output:**
```text
-15 is: Negative
```

---

## Program 2: Check Whether a Number is Even or Odd (or Zero)
* **Logic:** Check `num == 0` first so `0` is identified specifically before checking `num % 2 == 0`.

```java
package operatorslab;

public class CheckEvenOdd {
	public static void main(String[] args) {
		int num = 24;
		String res = (num == 0) ? "Zero" : (num % 2 == 0) ? "Even" : "Odd";
		System.out.println(num + " is: " + res);
	}
}
```
* **Output:**
```text
24 is: Even
```
* **Trap to Avoid:** Remember `0 % 2 == 0` is `true`! If you don't check `num == 0` first, `0` will print `"Even"` instead of `"Zero"`.

---

## Program 3: Check Whether a Person is Eligible to Vote or Not
* **Package:** *(default package — matches `Vote.java` in Eclipse)*
* **File:** `Vote.java`

```java
public class Vote {
	public static void main(String[] args) {
		int age = 18;
		String res = (age >= 18) ? "Can Vote" : "Cannot Vote.";
		System.out.println(res);
	}
}
```
* **Output:**
```text
Can Vote
```

---

## Program 4: Student Result (`marks >= 35` AND `attendance > 60%`)
* **Logic:** Both conditions are mandatory, so combine them using **Logical AND (`&&`)**.

```java
package operatorslab;

public class StudentResult {
	public static void main(String[] args) {
		int marks = 42;
		double attendance = 75.5;

		String res = (marks >= 35 && attendance > 60.0) ? "Passed" : "Failed";
		System.out.println("Result: " + res);
	}
}
```
* **Output:**
```text
Result: Passed
```

---

## Program 5: Check Whether a Number is in Range `10` to `100`
* **Logic:** A number is within `[10, 100]` only if it is **both** `>= 10` **and** `<= 100`.

```java
package operatorslab;

public class RangeCheck {
	public static void main(String[] args) {
		int num = 55;
		String res = (num >= 10 && num <= 100) ? "Present in range 10 to 100" : "Out of range";
		System.out.println(res);
	}
}
```
* **Output:**
```text
Present in range 10 to 100
```
* **Trap to Avoid:** Never write `10 <= num <= 100` in Java—chaining relational operators causes a Compile-Time Error! Always use `&&`.

---

## Program 6: Find the Smallest Number Among 3 Numbers
* **Package:** *(default package — matches `SmallestNum.java` in Eclipse)*
* **File:** `SmallestNum.java`

```java
public class SmallestNum {
	public static void main(String[] args) {
		int a = 10, b = 30, c = 8;

		int smallest = (a < b && a < c) ? a : (b < c) ? b : c;
		System.out.println("Smallest number is: " + smallest);
	}
}
```
* **Output:**
```text
Smallest number is: 8
```

---

## Program 7: Character Type Checker (Uppercase, Lowercase, Digit, or Special Character)
* **Logic:** Every `char` has a contiguous ASCII range:
  * `'A'` to `'Z'` $\rightarrow$ ASCII `65` to `90`
  * `'a'` to `'z'` $\rightarrow$ ASCII `97` to `122`
  * `'0'` to `'9'` $\rightarrow$ ASCII `48` to `57`

```java
package operatorslab;

public class CharacterType {
	public static void main(String[] args) {
		char ch = '@';

		String res = (ch >= 'A' && ch <= 'Z') ? "Uppercase Alphabet" :
		             (ch >= 'a' && ch <= 'z') ? "Lowercase Alphabet" :
		             (ch >= '0' && ch <= '9') ? "Digit" : "Special Character";

		System.out.println("'" + ch + "' is a: " + res);
	}
}
```
* **Output:**
```text
'@' is a: Special Character
```
* **Trap to Avoid:** Notice `'0'` to `'9'` are in **single quotes** (ASCII `48` to `57`), NOT raw integers `0` to `9`! Checking `ch >= 0 && ch <= 9` would test non-printable ASCII control characters instead of digit characters!

---

## Program 8: Employee Salary Increment (`experience > 4` $\rightarrow$ `+20,000`, else `+10,000`)
* **Logic:** Combine the **Compound Assignment Operator (`+=`)** with a **Ternary Operator** to compute and add the increment in one clean line.

```java
package operatorslab;

public class SalaryIncrement {
	public static void main(String[] args) {
		double salary = 50000;
		int experience = 5;

		salary += (experience > 4) ? 20000 : 10000;

		System.out.println("Updated Salary: " + salary);
	}
}
```
* **Output:**
```text
Updated Salary: 70000.0
```

---

## 🎯 Interview Questions & Answers

**Q1. Why does `(ch >= 'A' && ch <= 'Z')` work on a `char` variable without converting it to `int` manually?**
> Because Java treats `char` as a 16-bit unsigned integer (Unicode/ASCII). Relational ordering operators (`>=`, `<=`) automatically compare the character's numeric ASCII codes (`'A'` = `65` through `'Z'` = `90`).

**Q2. What happens if you write `ch >= 0 && ch <= 9` instead of `ch >= '0' && ch <= '9'`?**
> Writing `0` and `9` without single quotes checks Unicode values `0` to `9` (non-printable control codes) instead of the digit characters `'0'` (`48`) through `'9'` (`57`), so `'5'` would wrongly be classified as a Special Character!

**Q3. In Program 6 (`(a < b && a < c) ? a : (b < c) ? b : c`), why don't we need to write `(b < a && b < c)` in the second condition?**
> Because we only reach `(b < c)` when `(a < b && a < c)` was `false`—meaning `a` is already eliminated as the smallest, so we only need to compare `b` against `c`.

**Q4. Can we write `String res = (num % 2 == 0) ? "Even" : "Odd";` for negative numbers like `-7`?**
> **Yes, with caution:** `-7 % 2` in Java is `-1`, which is `!= 0`, so `(num % 2 == 0)` returns `false` (`"Odd"`). However, checking `num % 2 == 1` for odd numbers **fails** on `-7` because `-7 % 2` is `-1` (not `1`)! Always test **`num % 2 == 0`** (or `num % 2 != 0`), never `num % 2 == 1`.
# 📌 Topic 17: Methods, Modifiers & Return Types

## 1. What is a Method?
> **Method:** A named block of reusable instructions defined inside a class to perform a specific task. Instead of rewriting the same logic repeatedly, you write a method **once** and call it **any number of times**.

### Method Syntax & Anatomy
```java
// <--------- Method Header --------->
// <Access> <Non-Access> <Return>  <---- Method Signature ---->
   public     static       void     printDetails(int id)        {
       // Method Body (Implementation)
       return; // Optional for void; mandatory with a value for non-void
   }
```

### Method Header vs. Method Signature (Interview Favorite)
* **Method Signature** = `methodName(parameterTypes)` $\rightarrow$ e.g., `printDetails(int)` *(used by the compiler to uniquely identify methods)*.
* **Method Header** = `Modifiers + ReturnType + MethodSignature` $\rightarrow$ e.g., `public static void printDetails(int id)`.

### 3 Strict Rules for Creating Methods
1. Every method **must** be declared directly inside a `class` (or `interface`/`enum`).
2. **No Nested Methods:** You **cannot** declare a method inside another method (such as inside `main()`). You can only *call* one method from inside another.
3. A single class can contain **any number of methods**.

---

## 2. Modifiers in Java
> **Modifiers:** Reserved keywords placed before a class, variable, method, or constructor to control **who can access it** (Access Modifiers) and **how it behaves** (Non-Access Modifiers).

```mermaid
flowchart TD
    MOD["Java Modifiers"] --> ACC["1. Access Modifiers<br/>(Control Visibility)"]
    MOD --> NONACC["2. Non-Access Modifiers<br/>(Control Behavior)"]
    ACC --> A1["public — Accessible everywhere"]
    ACC --> A2["protected — Same package + subclasses"]
    ACC --> A3["default (no keyword) — Same package only"]
    ACC --> A4["private — Same class only"]
    NONACC --> NA1["static — Belongs to class (no object needed)"]
    NONACC --> NA2["final — Cannot be modified / overridden"]
    NONACC --> NA3["abstract — Incomplete method (no body)"]
    NONACC --> NA4["synchronized, native, strictfp"]
```

*(Note: For `default` access, you do **not** write the word `default` in a class—simply omit the access keyword.)*

---

## 3. Return Type of a Method
> **Return Type:** The data type written before the method name that tells the compiler and caller **what type of data** the method sends back after finishing its task.

### The 3 Categories of Return Types
1. **Primitive Return Type:** Returns a single primitive value (`int`, `double`, `char`, `boolean`, etc.).
2. **Non-Primitive Return Type:** Returns an object reference (`String`, `Book`, `Scanner`) or an array (`int[]`).
3. **`void` (Returns Nothing):** The method performs an action (such as printing to the console) and sends **no data** back to the caller.

### Rules of the `return` Statement
* Used to return a matching value (for non-`void` methods) and **immediately exit** the method.
* **Unreachable Statement Trap:** Any code written immediately after an unconditional `return;` inside the same `{ ... }` block causes a **Compile-Time Error (`unreachable statement`)**.

```java
public static int getNumber() {
	return 10;
	// System.out.println("Hi"); // ❌ CTE: Unreachable statement!
}
```

---

## 4. Classification of Methods

```mermaid
flowchart TD
    METH["Types of Methods"] --> BY_ARG["Based on Parameters"]
    METH --> BY_MOD["Based on Modifiers"]
    BY_ARG --> ARG1["1. No-Argument Method<br/>void sum()"]
    BY_ARG --> ARG2["2. Parameterized Method<br/>void add(int a, int b)"]
    BY_ARG --> ARG3["3. Varargs Method (Variable Arguments)<br/>void printAll(int... nums)"]
    BY_MOD --> MOD1["Static vs. Non-Static Method"]
    BY_MOD --> MOD2["Concrete (with body) vs. Abstract (no body)"]
    BY_MOD --> MOD3["Final Method"]
```

### Quick Look: Varargs (`datatype... name`)
Introduced in Java 5, a **Variable-Argument (Varargs)** method accepts **zero or more** values of the same type cleanly:
```java
public static void printCount(int... nums) {
	System.out.println("Arguments received: " + nums.length);
}
```
*(Rule: A method can have at most **one** varargs parameter, and it **must be the last** parameter in the list.)*

---

## 5. Common Mistakes & Traps

1. **Declaring one method inside another method:**
   ```java
   public static void main(String[] args) {
       // public static void test() { } // ❌ CTE: Nested methods are illegal in Java!
   }
   ```
2. **Omitting the return type on a normal method:**
   * Every method **must** specify a return type (`void`, `int`, etc.). Only **Constructors** have no return type.
3. **Writing `default` as an access keyword on a class method:**
   * `default void show() { }` inside a `class` throws a Compile-Time Error (`default` is only used inside `switch` and Java 8+ `interface` methods).

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between Method Header and Method Signature?**
> * **Method Signature** = `MethodName(ParameterTypes)` (e.g., `add(int, int)`). The compiler uses the signature to uniquely identify methods.
> * **Method Header** = `Modifiers + ReturnType + MethodSignature` (e.g., `public static int add(int a, int b)`).

**Q2. Can we define a method inside `main()`?**
> **No.** Java does not allow nested methods. Every method must be declared directly inside the class body `{ ... }`, and then called from `main()` or another method.

**Q3. Can a `void` method contain a `return;` statement?**
> **Yes!** A `void` method cannot return a *value* (like `return 10;`), but it can use an empty `return;` statement to exit the method early.

**Q4. Name all 4 Access Modifiers in Java.**
> `public`, `protected`, `default` (package-private, written with no keyword), and `private`.

**Q5. What is the difference between a Method and a Function?**
> A **function** is an independent block of code (as in C), whereas a **method** is a function defined **inside a class** in Object-Oriented programming (Java only has methods).
# 📌 Topic 18: Method Calling Workflow, Formal vs. Actual Arguments

## 1. Characteristics of Methods
1. A method executes **only when it is called** (except `main()`, which is called automatically by the JVM).
2. A method can be called **any number of times** (Code Reusability).
3. We call a method using its **Method Signature**:
   ```java
   methodName(actual_arguments);
   ```

## 2. What Happens Step-by-Step When a Method Call Executes?

```mermaid
sequenceDiagram
    participant Main as Caller Method: main()
    participant Print as Called Method: printDetails()
    Note over Main: 1. Prints "Main Start"
    Main->>Print: 2. Calls printDetails() -> main() PAUSES
    Note over Print: 3. Control transfers to printDetails()<br/>Executes from top to bottom
    Print-->>Main: 4. Execution completes -> Control returns to main()
    Note over Main: 5. main() RESUMES & prints "Main End"
```

### The 5 Execution Steps (From Notebook)
1. Execution of the current (**caller**) method **pauses** at the method call line.
2. Control transfers from the **caller method** to the **called method**.
3. Execution of the **called method** begins from its first line.
4. Once the called method finishes execution, control **returns back** to the caller method.
5. Execution of the **caller method resumes** from the very next statement.

---

## 3. No-Argument Method vs. Parameterized Method

### A. No-Argument Method
* Declared **without** any formal parameters inside `()`.
* **Advantage:** Very simple and easy to call (`sum();`).
* **Disadvantage:** The caller **cannot pass dynamic data** into the method; it operates on hardcoded values every time.

```java
class NoArgDemo {
    public static void sum() {
        int num1 = 21;
        int num2 = 65;
        System.out.println("Sum: " + (num1 + num2)); // Always prints 86
    }

    public static void main(String[] args) {
        sum();
    }
}
```

### B. Parameterized Method (Formal vs. Actual Arguments)
* Declared **with** parameters inside `()` so the caller can pass different values each time.
* **Formal Arguments (Parameters):** Variables declared in the **method definition** (`int a, int b`).
* **Actual Arguments (Arguments):** Actual values/variables passed during the **method call** (`10, 98`).

```java
class ParameterizedDemo {
    // 'int a' and 'int b' are FORMAL ARGUMENTS
    public static void add(int a, int b) {
        System.out.println("Addition: " + (a + b));
    }

    public static void main(String[] args) {
        // '10' and '98' are ACTUAL ARGUMENTS
        add(10, 98);   // Output: 108
        add(50, 25);   // Output: 75
    }
}
```

### Example: `printDetails()` Trace (From Notebook)
```java
class DetailsDemo {
    public static void printDetails() {
        System.out.println("Name: Alex");
        System.out.println("Age: 22");
        System.out.println("Gender: M");
        System.out.println("College: ABC Institute");
        System.out.println("Status: Single");
    }

    public static void main(String[] args) {
        System.out.println("Main Start");
        printDetails();
        System.out.println("Main End");
    }
}
```

---

## 🎯 Topic 18 — Mock Interview Q&A Bank

**Q1. What is the difference between Formal Arguments and Actual Arguments?**
> * **Formal Arguments (Parameters)** are the variables declared in the method header during method definition (e.g., `void add(int a, int b)`).
> * **Actual Arguments (Arguments)** are the real values or expressions passed by the caller when invoking the method (e.g., `add(10, 98)`).

**Q2. Where are methods and their local variables stored during execution?**
> Every time a method is called, the JVM pushes a new **Stack Frame** onto the **Stack Memory** containing that method's local variables and parameters. Once the method completes, its stack frame is popped (removed), and control returns to the caller's stack frame.

**Q3. What happens if the number, type, or order of Actual Arguments does not match the Formal Arguments?**
> The compiler throws a **Compile-Time Error** (`method add in class ... cannot be applied to given types`), unless Java can safely apply implicit widening (e.g., passing an `int` to a `double` parameter).

# 📌 Topic 19: Type Casting (Primitive Widening & Narrowing)

## 1. Core Concept & Hierarchy
> **Type Casting:** The process of converting one type of data into another type of data.

Type casting can be performed in **two ways**:
1. **Implicit Type Casting:** Performed automatically by the Java compiler.
2. **Explicit Type Casting:** Performed manually by the programmer using the **Type Cast Operator** `(datatype)`.

```mermaid
flowchart TD
    TC["Type Casting"] --> PRIM["1. Primitive Type Casting<br/>(Converting one primitive type into another)"]
    TC --> NONPRIM["2. Non-Primitive Type Casting<br/>(Object Casting — covered in OOPs)"]
    PRIM --> WID["Widening<br/>(Smaller -> Larger)"]
    PRIM --> NAR["Narrowing<br/>(Larger -> Smaller)"]
    WID --> W1["• Implicit (Automatic)<br/>• Explicit (Manual)"]
    NAR --> N1["• Explicit ONLY (Manual via Type Cast Operator)<br/>• Implicit is NOT allowed"]
    NONPRIM --> UP["Upcasting (Implicit)"]
    NONPRIM --> DOWN["Downcasting (Explicit)"]
```

---

## 2. Primitive Type Casting Chain
```text
byte  <  short  <  int  <  long  <  float  <  double
          ▲
          │
         char
```
> **Crucial Rule:** `boolean` **does NOT take part** in type casting. You cannot convert `boolean` into any other primitive data type, nor can any type be cast to `boolean` (causes Compile-Time Error).

---

## 3. Widening vs. Narrowing Comparison

| Feature | 1. Widening | 2. Narrowing |
| :--- | :--- | :--- |
| **Direction** | Smaller primitive type $
ightarrow$ Larger primitive type | Larger primitive type $
ightarrow$ Smaller primitive type |
| **Data Loss** | **No data loss** (larger container safely holds smaller data) | **Possibility of data loss** (truncation or overflow) |
| **Implicit (Automatic)?** | **Yes** — Compiler converts automatically | **No** — Compiler throws `possible lossy conversion` CTE |
| **Explicit (Manual)?** | Optional (useful in integer division expressions) | **Mandatory** using Type Cast Operator `(datatype)` |

---

## 4. Detailed Code Workflows & Tricky Edge Cases (From Notebook)

### A. Implicit & Explicit Widening
```java
class WideningDemo {
    public static void main(String[] args) {
        byte b = 10;
        int a = b;              // Implicit Widening (byte -> int)

        int x = 10;
        double d = x;           // Implicit Widening (int -> double -> 10.0)

        // Practical Use Case: Explicit Widening to avoid integer division truncation
        int marks = 60 + 90 + 89 + 78 + 89; // 406
        int subjects = 5;

        // If we write (marks / subjects), int / int = 81 (loses .2)
        // Since 'subjects' is a variable, we cannot write subjects.0, so we explicitly widen:
        double percentage = (double) marks / subjects; // 406.0 / 5 = 81.2 (Explicit Widening)
        System.out.println("Percentage: " + percentage);
    }
}
```

### B. Explicit Narrowing (Using Type Cast Operator)
* **Syntax:** `(target_datatype) variable / expression / value;`

```java
class NarrowingDemo {
    public static void main(String[] args) {
        double d = 10.2;
        // int a = d;           // ❌ CTE: incompatible types: possible lossy conversion
        int a = (int) d;        // ✅ Explicit Narrowing -> a = 10 (.2 is lost!)

        double percentage = 81.2;
        int finalPer = (int) percentage; // Explicit Narrowing -> finalPer = 81
        System.out.println("Final Percentage: " + finalPer);
    }
}
```

### C. Special Compiler Trap: `long` vs. `float` Literals (From Notebook)
Why does `long l = (long) 9845678348;` fail while `float f = (float) 10.8;` works?

1. **The `long` Trap:**
   * Any whole number written in Java is treated as an **`int` literal** by default (max value: `2,147,483,647`).
   * `long l = 9845678348;` $
ightarrow$ **CTE: `integer number too large`** (it exceeds `int` capacity *before* assignment even happens).
   * `long l = (long) 9845678348;` $
ightarrow$ **Still CTE!** Because Java must first store `9845678348` in a temporary `int` container before applying `(long)`, which fails immediately.
   * **Solution:** Use the `L` suffix so Java creates a `long` container directly:
     ```java
     long l = 9845678348L; // ✅ Valid!
     ```

2. **The `float` Behavior:**
   * Any decimal number written in Java is treated as a **`double` literal** by default (8 bytes), which easily holds `10.8`.
   * Therefore, **both** ways work for `float`:
     ```java
     float f1 = (float) 10.8; // ✅ Valid (double 10.8 narrowed to float)
     float f2 = 10.8f;        // ✅ Valid (directly created as float literal)
     ```

---

## 🎯 Topic 19 — Mock Interview Q&A Bank

**Q1. Why is Widening called "Implicit Casting" while Narrowing requires "Explicit Casting"?**
> In Widening, we move data from a smaller container into a larger container (e.g., `int` to `double`), so there is **zero risk of data loss**—the compiler handles it automatically. In Narrowing, we force a larger value into a smaller container (e.g., `double` to `int`), risking truncation or overflow, so Java forces the programmer to explicitly acknowledge the data loss using `(datatype)`.

**Q2. Can `char` be implicitly widened to `short` or `byte`, or vice versa?**
> **No!** Even though `short` and `char` are both **2 bytes**, `short` is **signed** (`-32,768` to `32,767`) while `char` is **unsigned** (`0` to `65,535`). Because their ranges do not fully overlap, converting between `byte`/`short` and `char` always requires **explicit casting** (e.g., `char ch = (char) 65;`). `char` can only be implicitly widened to `int`, `long`, `float`, or `double`.

**Q3. Why does `long phone = (long) 9876543210;` give a Compile-Time Error even though we used explicit casting?**
> Because the compiler evaluates the literal `9876543210` as an `int` *before* executing the `(long)` cast operator. Since `9876543210` exceeds `Integer.MAX_VALUE` (`2,147,483,647`), compilation fails immediately. Adding `L` (`9876543210L`) tells the compiler to treat the literal itself as a `long`.

**Q4. What happens if you narrow `int a = 130;` into a `byte` (`byte b = (byte) a;`)?**
> Since `byte` holds `-128` to `127`, `130` overflows by 3 steps and wraps around in two's complement binary to **`-126`**.

---
---

# 📌 Topic 20: Parameterized Methods & Calling Rules

## 1. Core Concept & Syntax
> **Parameterized Method:** A method declared with one or more **formal arguments (parameters)** inside parentheses `(...)` so that the caller can pass dynamic data into the method at runtime.

### Method Definition Syntax
```java
modifiers returnType methodName(datatype var1, datatype var2) {
    // Formal arguments (var1, var2) act as LOCAL VARIABLES of this method
}
```

### Method Call Syntax
```java
methodName(actual_arg1, actual_arg2); // Can pass values, variables, or expressions
```

### Advantages & Trade-offs
* **Advantage:** The caller can pass dynamic data, making the method reusable for different inputs.
* **Disadvantage / Constraint:** The caller **cannot** call a parameterized method without passing the required matching arguments.

---

## 2. The 2 Mandatory Rules to Call a Parameterized Method
When invoking a parameterized method, the compiler checks two strict conditions:
1. **Count Match:** The **number** of actual arguments passed in the call must exactly equal the number of formal arguments in the declaration.
2. **Type Match:** The **data type** (and order) of each actual argument must match (or implicitly widen to) the corresponding formal argument.

### Call Validation Trace (From Notebook)
Given the method declaration:
```java
public static void demo(int a) { }
```

| Method Call | Valid / Invalid | Reason |
| :--- | :---: | :--- |
| `demo(10);` | ✅ **Valid** | `10` is `int` $
ightarrow$ exact match for `int a` |
| `demo('a');` | ✅ **Valid** | `'a'` (`char`) implicitly widens to `int` (`97`) |
| `demo(10.2);` | ❌ **CTE** | `10.2` is `double` $
ightarrow$ cannot implicitly narrow to `int` |
| `demo((int) 10.2);` | ✅ **Valid** | Explicitly narrowed to `int` (`10`) before passing |
| `demo(10, 20);` | ❌ **CTE** | Argument count mismatch (passed 2, expected 1) |

---

## 3. Code Examples (From Notebook)

### Example 1: Print Sum of Two Numbers
```java
public class Add {
    public static void add(int a, int b) {
        System.out.println("Sum: " + (a + b));
    }

    public static void main(String[] args) {
        add(14, 89); // Output: Sum: 103
    }
}
```

### Example 2: Accept a Character & Print Its ASCII Value
```java
public class Ascii {
    public static void printAscii(char ch) {
        System.out.println("ASCII value of character '" + ch + "' is: " + (int) ch);
    }

    public static void main(String[] args) {
        printAscii('s'); // Output: ASCII value of character 's' is: 115
    }
}
```

---

## 🎯 Topic 20 — Mock Interview Q&A Bank

**Q1. Are formal arguments considered local variables or global variables?**
> Formal arguments are **local variables** of that method. They are created in the method's Stack Frame when the method is called and destroyed as soon as the method finishes executing.

**Q2. If a method expects a `double` parameter (`void test(double d)`), can we call it with `test(10)` or `test('A')`?**
> **Yes!** Both `int` (`10`) and `char` (`'A'`) can be **implicitly widened** to `double` (`10.0` and `65.0`), so the compiler accepts both calls automatically.

**Q3. Can we declare a formal parameter as `final` (e.g., `void add(final int a, int b)`)?**
> **Yes.** Making a formal parameter `final` prevents anyone from modifying/reassigning `a` inside the method body.

---
---

# 📌 Topic 21: Methods Returning Values & The `return` Statement

## 1. Returning Data Back to the Caller
When a method needs to compute a result and send it back to the caller instead of just printing it:
1. Specify a **non-`void` return type** in the method header (e.g., `int`, `double`, `char`, `boolean`, `String`).
2. Use the **`return` statement** followed by a matching value, variable, or expression.

### How the Caller Consumes Returned Data (2 Ways)
1. **Store in a Variable:** Save the returned data for later use.
   ```java
   int res = add(14, 89);
   System.out.println(res);
   ```
2. **Use Directly as an Expression / Inside Print:** Pass the method call directly inside an arithmetic expression or `System.out.println(...)`.
   ```java
   int n = add(89, 15) * 67;
   System.out.println(n);
   System.out.println(printAscii('s'));
   ```
> **Important Note:** A method call can be used inside an expression or `System.out.println(...)` **ONLY if its return type is non-`void`**. Calling a `void` method inside `System.out.println(voidMethod())` causes a **Compile-Time Error**.

---

## 2. Execution Flow Visualization (Method with Return Value)

```mermaid
sequenceDiagram
    participant Main as Caller: main()
    participant Add as Called: add(14, 89)
    Main->>Add: 1. Passes actual args (14, 89) -> main() pauses
    Note over Add: 2. Computes a + b = 103
    Add-->>Main: 3. return 103; terminates add() & sends 103 back
    Note over Main: 4. Stores 103 in 'res' & resumes execution
```

---

## 3. The `return` Keyword & Its 4 Strict Rules
> **`return` Statement:** A reserved keyword and **control-transfer statement** that immediately stops the execution of the current method and transfers control (along with optional data) back to the caller.

* **Syntax:** `return value / variable / expression;`

### The 4 Rules of `return`
1. **Mandatory for Non-`void` Methods:** If a method's return type is anything other than `void`, a `return` statement returning a compatible value is **compulsory** across all execution paths.
2. **Optional for `void` Methods:** If the return type is `void`, writing `return;` (with **no value**) is optional and simply exits the method early.
3. **Single Value Only:** A `return` statement in Java can return **only one value** at a time *(to return multiple values, wrap them in an Array or an Object)*.
4. **Must Be the Last Statement of Its Block:** Any code written immediately after a `return` statement inside the same block becomes an **Unreachable Statement** $
ightarrow$ **Compile-Time Error**.

---

## 4. Complete Code Examples (From Notebook)

### Example 1: Method Returning Sum of 2 Numbers
```java
public class Add {
    public static int add(int a, int b) {
        return a + b; // Computes sum and returns int back to caller
    }

    public static void main(String[] args) {
        // Way 1: Store returned value in a variable
        int res = add(14, 89);
        System.out.println(res); // Output: 103

        // Way 2: Use method call directly inside an expression
        int n = add(89, 15) * 67;
        System.out.println(n);   // Output: 6968
    }
}
```

### Example 2: Method Accepting `char` and Returning Its ASCII `int` Value
```java
public class Ascii {
    public static int getAscii(char ch) {
        return ch; // Implicit widening: char 'ch' automatically widens to int return type!
    }

    public static void main(String[] args) {
        System.out.println(getAscii('s')); // Output: 115
    }
}
```

---

## 🎯 Topic 21 — Mock Interview Q&A Bank

**Q1. In `public static int getAscii(char ch) { return ch; }`, why didn't we need `(int) ch` in the `return` statement?**
> Because the method's return type is `int` (4 bytes) and `ch` is `char` (2 bytes). Java automatically performs **implicit widening** from `char` to `int` when returning the value.

**Q2. Can a method have multiple `return` statements?**
> **Yes**, inside conditional branches (`if-else` or `switch`), as long as only **one** `return` statement executes per method call and every possible path returns a value (for non-`void` methods). However, writing two `return` statements sequentially in the same block causes an **Unreachable Statement Compile-Time Error**.

**Q3. Can we return an `int` value from a method whose return type is `double`?**
> **Yes**, because `int` implicitly widens to `double`. However, returning a `double` from a method with an `int` return type causes a **Compile-Time Error** unless explicitly cast with `(int)`.

**Q4. What happens if you call a non-`void` method like `add(10, 20);` without storing or printing its returned value?**
> It **compiles and executes completely fine**—the returned value (`30`) is simply discarded by the caller.

# 📌 Topic 22: Method Overloading & Compile-Time Binding

## 1. Core Concept & Rules
> **Method Overloading:** The process of creating multiple methods inside the same class with the **same method name** but **different parameter lists (method signatures)**.

### Rules to Achieve Method Overloading
1. **Same Method Name:** All overloaded methods must share the exact same name.
2. **Different Argument List:** The parameter list inside `(...)` **must differ** in at least one of the following ways:
   * **Length (Number of arguments):** e.g., `add(int a, int b)` vs. `add(int a, int b, int c)`
   * **Data Type of arguments:** e.g., `add(int a, int b)` vs. `add(double a, double b)`
   * **Sequence / Order of data types:** e.g., `login(String user, int id)` vs. `login(int id, String user)`
3. **Return Type & Modifiers:** Can be the same or different. **Changing ONLY the return type does NOT overload a method** and causes a Compile-Time Error (`method is already defined`).

### Code Example (From Notebook)
```java
public class Addition {
    public static int add(int a, int b) {
        return a + b;
    }

    public static int add(int a, int b, int c) {
        return a + b + c;
    }

    public static int add(int a, int b, int c, int d) {
        return a + b + c + d;
    }

    public static void main(String[] args) {
        System.out.println(add(1, 2));          // Binds to 2-arg add() -> Output: 3
        System.out.println(add(3, 7, 9));       // Binds to 3-arg add() -> Output: 19
        System.out.println(add(1, 2, 3, 4));    // Binds to 4-arg add() -> Output: 10
    }
}
```

---

## 2. Compile-Time Binding (Static / Early Binding)
> **Compile-Time Binding:** The process by which the **Java Compiler (`javac`)** connects (binds) a method call statement with its matching method definition **at compile time** by inspecting the **actual arguments** and **formal arguments**.

Because the compiler resolves overloaded methods before the program even runs, Method Overloading is also called **Compile-Time Polymorphism** or **Static Polymorphism**.

### Compiler Binding Resolution Diagram (From Notebook)
Suppose a class has two overloaded methods:
1. `public static void demo(int a, int b)`
2. `public static void demo(double d)`

```mermaid
flowchart LR
    C1["demo(3, 4);"] -- "Exact Match (int, int)" --> M1["demo(int a, int b)"]
    C2["demo('a', 3);"] -- "Implicit Widening ('a' -> 97)" --> M1
    C3["demo(50);"] -- "Implicit Widening (50 -> 50.0)" --> M2["demo(double d)"]
    C4["demo('a');"] -- "Implicit Widening ('a' -> 97.0)" --> M2
    C5["demo(3.4);"] -- "Exact Match (double)" --> M2
```

### Step-by-Step Resolution Priority
When resolving an overloaded call, the compiler follows a strict priority order:
1. **Exact Type Match** *(e.g., `demo(3, 4)` matches `demo(int, int)`)*
2. **Implicit Widening** *(e.g., `demo('a')` widens `char` $
ightarrow$ `int` $
ightarrow$ `double` if no `char` or `int` version exists)*
3. **Autoboxing / Varargs** *(if no primitive match is found)*

---

## 🎯 Topic 22 — Mock Interview Q&A Bank

**Q1. Can we overload a method by changing ONLY its return type (e.g., `int add(int a, int b)` and `double add(int a, int b)`)?**
> **No!** The compiler ignores the return type when checking method signatures. Having two methods with the exact same name and parameter list throws a **Compile-Time Error** (`method add(int, int) is already defined`).

**Q2. What happens if a class has both `demo(int a, double b)` and `demo(double a, int b)`, and you call `demo(10, 20)`?**
> The compiler throws an **Ambiguous Method Call Compile-Time Error** (`reference to demo is ambiguous`), because `10` can widen to `double` in the second method and `20` can widen to `double` in the first method—neither is a more specific match!

**Q3. Can we overload `static` methods, `private` methods, `final` methods, and `main()`?**
> **Yes, all of them!** Method overloading happens within the same class at compile time, so `static`, `private`, `final`, and even `main()` can be overloaded as long as their parameter lists differ.

---
---

# 📌 Topic 23: Class Members — Static vs. Non-Static Methods

## 1. Classification of Class Members
Every member declared inside a Java class belongs to one of two categories:

```mermaid
flowchart TD
    CM["Class Members"] --> ST["1. Static Members (Class-Level)<br/>Loaded once into Static Pool Area (SPA)"]
    CM --> NST["2. Non-Static Members (Object-Level)<br/>Loaded into Heap Object upon 'new'"]
    ST --> S1["• Static Variables"]
    ST --> S2["• Static Methods"]
    ST --> S3["• Static Initializers (Blocks)"]
    NST --> NS1["• Non-Static Variables (Instance Vars)"]
    NST --> NS2["• Non-Static Methods (Instance Methods)"]
    NST --> NS3["• Non-Static Initializers (Blocks)"]
    NST --> NS4["• Constructors"]
```

---

## 2. Static Methods & How to Call Them
> **Static Method:** A method declared with the `static` non-access modifier. It belongs to the **class** rather than any individual object and is loaded once into the **Static Pool Area (SPA)** in Heap memory before `main()` starts.

### A. Calling a Static Method in the SAME Class (2 Ways)
1. **Directly by Method Name:** `print();`
2. **Using Class Name as Reference:** `Demo.print();` *(Recommended for clarity)*

```java
public class Demo {
    public static void print() {
        System.out.println("Demo Static");
    }

    public static void main(String[] args) {
        print();        // Way 1: Direct call (same class)
        Demo.print();   // Way 2: Using ClassName
    }
}
```

### B. Calling a Static Method in a DIFFERENT Class (Same Package)
* Must be called using **`ClassName.methodName();`** (direct call without class name causes CTE because the compiler searches the current class first).

```java
public class Test {
    public static void main(String[] args) {
        Demo.print();   // Accessing static method of Demo class inside Test class
    }
}
```

---

## 3. Non-Static Methods & How to Call Them
> **Non-Static Method (Instance Method):** A method declared **without** the `static` modifier. It belongs to an **Object (Instance)** of the class.

### How to Call a Non-Static Method (From a Static Context like `main()`)
Whether you are inside the **same class** or a **different class**, calling a non-static method from a `static` method requires **2 mandatory steps**:
1. **Create an Object (Instance)** using the `new` keyword:
   ```java
   ClassName refVar = new ClassName();
   ```
2. **Invoke the method using the Object Reference variable and dot (`.`) operator:**
   ```java
   refVar.methodName();
   ```

```java
public class Demo {
    public void task() {
        System.out.println("Demo non-static task");
    }

    public void task1() {
        System.out.println("Demo non-static task1");
    }

    public static void main(String[] args) {
        Demo d = new Demo(); // Step 1: Object creation in Heap
        d.task();            // Step 2: Call via object reference 'd'
        d.task1();
    }
}
```

### Quick Access Matrix (Static vs. Non-Static Calls)

| Caller Method Type | Calling a **Static** Method | Calling a **Non-Static** Method |
| :--- | :--- | :--- |
| **From a `static` method** | ✅ Direct (`m1()`) or `ClassName.m1()` | ❌ Direct call gives CTE $
ightarrow$ **Must create Object** (`obj.m1()`) |
| **From a `non-static` method** | ✅ Direct (`m1()`) or `ClassName.m1()` | ✅ Direct (`m1()`) *(uses current `this` object)* |

---

## 🎯 Topic 23 — Mock Interview Q&A Bank

**Q1. Why can't we call a non-static method directly inside `main()` without creating an object?**
> Because `main()` is `static` and executes before any object exists in Heap memory. Non-static methods only get loaded into memory when an object is instantiated using the `new` keyword, so the JVM needs an object reference to know which object's method to execute.

**Q2. Can we call a `static` method using an object reference (e.g., `Demo d = new Demo(); d.print();`)?**
> **Yes, it compiles and runs** (because every object maintains a one-way link to its class's Static Pool Area), **but it is strongly discouraged** in real-world coding because it misleads readers into thinking `print()` is an instance method. Always use `ClassName.methodName()`.

**Q3. Why can a non-static method call another non-static method directly without `new`, whereas a static method cannot?**
> Because to enter a non-static method in the first place, an object **must already exist** (`this`), so any direct non-static call inside it automatically runs on that same current object.

---
---

# 📌 Topic 24: Packages & The `import` Statement

## 1. Core Concept
> **Package:** A folder/directory mechanism in Java used to group related classes, interfaces, and sub-packages together, avoiding naming conflicts and controlling access.

### Visual Package Architecture (From Notebook)

```mermaid
flowchart LR
    subgraph P1 ["Package 1 (package1)"]
        EX["Example.java<br/>public class Example {<br/>  public static void print() { }<br/>}"]
        TS["Test.java (Same Package)<br/>class Test {<br/>  psvm() { Example.print(); }<br/>}"]
    end
    subgraph P2 ["Package 2 (package2)"]
        DR["Driver.java (Different Package)<br/>import package1.Example;<br/>class Driver {<br/>  psvm() { Example.print(); }<br/>}"]
    end
    EX -. "No import needed<br/>(Same Package)" .-> TS
    EX -- "import package1.Example;<br/>(Cross-Package)" --> DR
```

## 2. Rules for Cross-Package Access
1. **Same Package:** Classes inside the **same package** can access each other directly without an `import` statement (e.g., `Test` calling `Example.print()` inside `package1`).
2. **Different Package:** To use a class located in a **different package**, you **must** import it first using the `import` keyword.
3. **Syntax:**
   ```java
   import fullyQualifiedPackageName.ClassName;   // Imports a single specific class (Recommended)
   import fullyQualifiedPackageName.*;           // Wildcard import: imports all public classes in that package
   ```
4. **Visibility Requirement:** Both the target **class** (`public class Example`) and its **method/variable** (`public static void print()`) **must be declared `public`** to be accessible from another package!

### Code Example (Across Two Packages)
```java
// File 1: package1/Example.java
package package1;

public class Example {
    public static void print() {
        System.out.println("Hello from package1.Example!");
    }
}
```
```java
// File 2: package2/Driver.java
package package2;

import package1.Example; // Importing class from package1

public class Driver {
    public static void main(String[] args) {
        Example.print(); // Output: Hello from package1.Example!
    }
}
```

---

## 🎯 Topic 24 — Mock Interview Q&A Bank

**Q1. Why do we need to `import java.util.Scanner`, whereas we NEVER need to `import java.lang.System` or `java.lang.String`?**
> Because the **`java.lang` package is imported automatically by default** into every Java source file by the compiler. All other packages (like `java.util`, `java.io`, `java.sql`) must be explicitly imported.

**Q2. Does `import java.util.*;` import classes inside sub-packages like `java.util.regex`?**
> **No!** The wildcard `*` only imports classes directly inside `java.util`, **not** classes inside sub-packages. Sub-packages must be imported separately (`import java.util.regex.*;`).

**Q3. Can we import a class that has `default` (package-private) access into another package?**
> **No!** Even if you write the `import` statement, the compiler will throw an error (`class is not public in package; cannot be accessed from outside package`). A class must be `public` to be used across packages.

---
---

# 📌 Topic 25: Dynamic Read & The `Scanner` Class

## 1. What is Dynamic Read?
> **Dynamic Read:** The process of a Java application accepting input data from the end-user **at runtime (during program execution)** rather than using hardcoded values written by the programmer.

### Why Do We Need the `Scanner` Class?
* `Scanner` is a predefined class in the **`java.util`** package.
* It provides **non-static methods** to connect to an input stream (`System.in` — the keyboard), read user input, and automatically convert it into the required Java data type (`int`, `double`, `String`, etc.).

---

## 2. The 3 Mandatory Steps to Read User Input

```mermaid
flowchart LR
    S1["Step 1: Import Scanner<br/>import java.util.Scanner;"] --> S2["Step 2: Create Scanner Object<br/>Scanner sc = new Scanner(System.in);"]
    S2 --> S3["Step 3: Call Non-Static Method<br/>int age = sc.nextInt();"]
```

1. **Step 1 — Import the `Scanner` class:**
   ```java
   import java.util.Scanner;
   ```
   *(Where `import` is a Java keyword used to bring external classes/interfaces from a package into our program.)*
2. **Step 2 — Create an Object of `Scanner` connected to keyboard input (`System.in`):**
   ```java
   Scanner sc = new Scanner(System.in);
   ```
3. **Step 3 — Call the appropriate non-static method using the `sc` reference:**
   ```java
   int num = sc.nextInt();
   ```

---

## 3. Complete `Scanner` Methods Reference Table (From Notebook)

| No. | Return Type | Method Signature | Description |
| :---: | :--- | :--- | :--- |
| **1** | `byte` | `sc.nextByte()` | Reads and returns a `byte` value |
| **2** | `short` | `sc.nextShort()` | Reads and returns a `short` value |
| **3** | `int` | `sc.nextInt()` | Reads and returns an `int` value |
| **4** | `long` | `sc.nextLong()` | Reads and returns a `long` value |
| **5** | `float` | `sc.nextFloat()` | Reads and returns a `float` value |
| **6** | `double` | `sc.nextDouble()` | Reads and returns a `double` value |
| **7** | `boolean` | `sc.nextBoolean()` | Reads and returns a `boolean` (`true`/`false`) |
| **8** | `String` | `sc.next()` | Reads a single word (**stops at whitespace/space**) |
| **9** | `String` | `sc.nextLine()` | Reads an entire line/sentence (**includes spaces**, stops at Enter `
`) |
| **10** | `char` | `sc.next().charAt(0)` | Reads a word via `next()` and extracts its first character at index `0` |

### Complete Code Example (Reading All Types)
```java
import java.util.Scanner;

public class DynamicReadDemo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter your full name: ");
        String fullName = sc.nextLine();

        System.out.print("Enter your age: ");
        int age = sc.nextInt();

        System.out.print("Enter your percentage: ");
        double percentage = sc.nextDouble();

        System.out.print("Enter your grade (A/B/C): ");
        char grade = sc.next().charAt(0);

        System.out.println("
--- Student Summary ---");
        System.out.println("Name       : " + fullName);
        System.out.println("Age        : " + age);
        System.out.println("Percentage : " + percentage);
        System.out.println("Grade      : " + grade);

        sc.close(); // Good practice to close resource
    }
}
```

---

## 🎯 Topic 25 — Mock Interview Q&A Bank

**Q1. Why is there no `nextChar()` method in the `Scanner` class, and how do we read a `char`?**
> The `Scanner` class reads tokens as `String`s and does not provide a built-in `nextChar()` method. To read a single character, we call `sc.next()` to read the input as a `String` and chain `.charAt(0)` to extract the first character at index `0`.

**Q2. What is the difference between `sc.next()` and `sc.nextLine()`?**
> * `sc.next()` reads input only up to the **first space** (single word). For example, if you type `"Rahul Sharma"`, `sc.next()` only captures `"Rahul"`.
> * `sc.nextLine()` reads the **entire line including spaces** until the user presses the Enter key (`
`), capturing `"Rahul Sharma"`.

**Q3. Famous Interview Bug: What happens when you call `sc.nextLine()` immediately after `sc.nextInt()`?**
> `sc.nextInt()` reads the number (e.g., `25`) but leaves the trailing **newline character (`
`)** from pressing Enter inside the input buffer. When `sc.nextLine()` runs immediately after, it consumes that leftover `
` and returns an empty string `""` without waiting for user input! **Fix:** Add an extra dummy `sc.nextLine();` right after `sc.nextInt()` to clear the buffer.

**Q4. What exception occurs if the user enters `"abc"` when `sc.nextInt()` is expecting an integer?**
> The JVM throws **`java.util.InputMismatchException`** at runtime.

# 📌 Topic 26: Object-Oriented Fundamentals — Objects, Classes & Blueprints

## 1. What is an Object?
> **Object:** A physical block of memory allocated inside the **Heap Area** at runtime that stores a heterogeneous collection of variables (state) and methods (behavior). Every object has a unique **Reference (Memory Address)**.

* **Why do we need an Object?** To represent a **real-world entity** (such as a Phone, Book, Student, or Pen) inside the software world.
* **Key Definition:** Any entity that possesses **States (Properties)** and **Behaviors (Actions)** is called an Object.

---

## 2. Real World vs. Software World Mapping (From Notebook)

### Example 1: `Phone` Entity
In the real world, a phone has hardware properties and actions. In the software world, properties become **Variables** and actions become **Methods** bundled inside a single memory block (`0x1`) in Heap memory:

```mermaid
flowchart LR
    subgraph RW ["Real World Entity: Phone"]
        P_PROP["Properties (States):<br/>• RAM<br/>• ROM<br/>• Camera<br/>• Battery<br/>• Processor"]
        P_ACT["Actions (Behaviors):<br/>• call()<br/>• text()"]
    end
    subgraph SW ["Software World: Heap Object (Address: 0x1)"]
        V["Variables (Data Members):<br/>ram, rom, camera, battery, processor"]
        M["Methods (Member Functions):<br/>call(), text()"]
    end
    RW -- "Represented As" --> SW
```

### Example 2: `Book` Entity — Multiple Heterogeneous Objects
An object stores **heterogeneous data** (different data types like `String` and `double` combined together). Each book in the real world gets its own independent memory block in Heap:

| Real-World Entity | Software World (Heap Object) | Console Output Trace |
| :--- | :--- | :--- |
| **Book 1**<br/>Title: *Harry Potter* (`HP`)<br/>Author: `JD`<br/>Price: `2500.00` | **Address: `0x1`**<br/>`title` = `"HP"`<br/>`author` = `"JD"`<br/>`price` = `2500.00` | `sout(0x1.title)` $
ightarrow$ `HP`<br/>`sout(0x1.author)` $
ightarrow$ `JD`<br/>`sout(0x1.price)` $
ightarrow$ `2500.00` |
| **Book 2**<br/>Title: *Sheela Ki Jawani* (`SKJ`)<br/>Author: *Atharva Deshmukh* (`AD`)<br/>Price: `4000.00` | **Address: `0x2`**<br/>`title` = `"SKJ"`<br/>`author` = `"AD"`<br/>`price` = `4000.00` | `sout(0x2.title)` $
ightarrow$ `SKJ`<br/>`sout(0x2.author)` $
ightarrow$ `AD`<br/>`sout(0x2.price)` $
ightarrow$ `4000.00` |
| **Book 3**<br/>Title: *Shakila Ki Prem Katha* (`SKP`)<br/>Author: `Sheela`<br/>Price: `1000.00` | **Address: `0x3`**<br/>`title` = `"SKP"`<br/>`author` = `"Sheela"`<br/>`price` = `1000.00` | `sout(0x3.title)` $
ightarrow$ `SKP`<br/>`sout(0x3.author)` $
ightarrow$ `Sheela`<br/>`sout(0x3.price)` $
ightarrow$ `1000.00` |

---

## 3. Blueprint & The Role of `class`
> **Blueprint:** A logical design/specification template that defines **what** an object will contain before the object is actually created—including the number of variables, their data types and identifiers, and the methods/behaviors.

* **Rule for Creating an Object:**
  * If a blueprint already exists $
ightarrow$ directly create an object.
  * If a blueprint does **not** exist $
ightarrow$ **first design/create the blueprint**, then create the object.
* **How do we create a blueprint in Java?** Using the **`class`** keyword!

### Dual Purpose of a `class` in Java
1. **Execution Container:** To write `main()` and execute a Java application.
2. **Object Blueprint:** To act as a logical template for creating objects.

### Class vs. Object Comparison

| Feature | `class` (Blueprint) | Object (Instance) |
| :--- | :--- | :--- |
| **Nature** | **Logical entity** (design/template) | **Physical entity** (occupies actual RAM) |
| **Memory Allocation** | **No memory** is allocated when defining a class | **Memory is allocated** in **Heap Area** upon `new` |
| **Creation** | Created using the `class` keyword | Created using the `new` operator + Constructor |
| **Multiplicity** | Defined once as a blueprint | **Any number of objects** can be created from one class |

---

## 🎯 Topic 26 — Mock Interview Q&A Bank

**Q1. What is the difference between a Class and an Object in simple words?**
> A **class** is a logical blueprint or template (like a house architectural plan) that occupies **zero memory** on its own. An **object** is a real, physical instance created from that blueprint (like the actual built house) that occupies memory in the **Heap Area** and holds real data.

**Q2. Why is an Object called a "heterogeneous collection of data" whereas an Array is "homogeneous"?**
> An Array can only store elements of the **same data type** (e.g., all `int`s). An Object bundles together variables of **different data types** (e.g., a `Book` object combines `String title`, `String author`, and `double price` inside a single unit).

**Q3. Can we create an object in Java without a `class`?**
> **No.** In Java, every object must be instantiated from a `class` blueprint so the JVM knows how much memory to allocate in the Heap and what variables/methods belong to it.

---
---

# 📌 Topic 27: Object Creation (`new` Operator), Constructors & Reference Variables

## 1. Two-Step Process to Create an Object
1. **Create a `class`** (or use an existing predefined/user-defined class).
2. **Instantiate an object** for that class using the **`new` operator** and a **Constructor call statement**:
   ```java
   new ClassName();
   // ▲      ▲
   // │      └── Constructor Calling Statement
   // └───────── Unary 'new' Operator
   ```

---

## 2. Deep Dive: `new` Operator & Constructor
* **`new` Operator:**
  * It is a **unary operator** in Java.
  * Performs **Runtime Memory Allocation** by creating a fresh block of memory (Object) inside the **Heap Area** during program execution.
  * **Return Value:** Returns the **Reference (Memory Address)** of the newly created Heap object (e.g., `0x1` or `Book@2f92e0f4`).
* **Constructor:**
  * A special member of a class whose **name is strictly identical to the `ClassName`**.
  * Invoked automatically when `new ClassName()` runs to initialize the object.

```java
// Step 1: Blueprint Class
class Book {
}

// Step 2: Object Creation
class Test {
    public static void main(String[] args) {
        System.out.println(new Book()); // Creates Book object in Heap & prints its reference (e.g., Book@15db9742)
    }
}
```
> **Important Notes:**
> 1. We can create an object for a class **inside the same class** or **inside a different class**.
> 2. For a single class, we can create **any number of objects** (`new Book()`, `new Book()`, etc.).

---

## 3. Reference Variable (Non-Primitive Variable)
If we only write `new Book();`, the object is created in Heap, its address is returned, and then lost—we cannot reuse that object later! To store and reuse an object's address, we use a **Reference Variable**.

> **Reference Variable (Non-Primitive Variable):** A variable created using a **non-primitive data type (`ClassName`)** to store the **memory reference (address)** of an object.

### Syntax & Memory Diagram (Stack $
ightarrow$ Heap)
```java
Book b1 = new Book();
// ▲  ▲       ▲
// │  │       └── Creates Object at Heap address 0x1 & returns 0x1
// │  └────────── Reference Variable 'b1' (stored in Stack, holds 0x1)
// └───────────── Non-Primitive Data Type (ClassName)
```

```mermaid
flowchart LR
    subgraph STACK ["Stack Memory (Execution Area)"]
        B1["Reference Variable: b1<br/>Stores Address: 0x1"]
    end
    subgraph HEAP ["Heap Memory (Storage Area)"]
        OBJ["Book Object (Address: 0x1)<br/>Contains non-static variables & methods"]
    end
    B1 -- "Points To (0x1)" --> OBJ
```

---

## 🎯 Topic 27 — Mock Interview Q&A Bank

**Q1. What exactly happens in memory when `Book b1 = new Book();` executes?**
> 1. `new Book()` allocates a new memory block in the **Heap Area** for the `Book` object.
> 2. All **non-static variables** of `Book` are loaded inside that Heap object with their default values.
> 3. The `Book()` constructor executes to initialize the object.
> 4. The `new` operator returns the Heap memory address (`0x1`), which gets stored inside the local reference variable `b1` in **Stack Memory**.

**Q2. What is an Anonymous Object in Java? When would you use it?**
> Writing `new Book();` without assigning it to a reference variable creates an **Anonymous Object** (an object without a name/reference). It is useful when you only need to call a single method on an object **once** (e.g., `new Book().read();`), after which it immediately becomes eligible for Garbage Collection.

**Q3. Where are Reference Variables stored in memory—Stack or Heap?**
> * A **local reference variable** declared inside a method (like `Book b1` inside `main()`) is stored in **Stack Memory**, while the actual object it points to is stored in **Heap Memory**.
> * A **global reference variable** declared inside a class (HAS-A relationship) is stored inside the Heap object (or Static Pool Area if `static`).

---
---

# 📌 Topic 28: Non-Static (Instance) Variables & Practical `Pen` Task

## 1. Core Concept & Syntax
> **Non-Static Variable (Instance / Object Variable):** A global variable declared directly inside a class body **without** the `static` modifier.

### Syntax
```java
class Demo {
    datatype identifier; // Declared inside class block, outside all methods, without 'static'
}
```

---

## 2. The 5 Characteristics of Non-Static Variables
1. **Allocated Inside the Object:** Memory is allocated **inside the Heap object** whenever `new` executes—which is why they are also called **Object Variables** or **Instance Variables**.
2. **Cannot Be Used Without an Object:** Attempting to access a non-static variable directly from a `static` method (like `main()`) without an object reference throws a **Compile-Time Error** (`non-static variable cannot be referenced from a static context`).
3. **Separate Copy Per Object:** Memory for non-static variables is allocated **freshly in every object created** (multiple copies). Modifying `b1.title` does **not** affect `b2.title`.
4. **Automatic Default Initialization:** If not initialized by the programmer, the JVM automatically assigns default values (`null` for `String`, `0` for `int`, `0.0` for `double`, `false` for `boolean`, `' '` for `char`).
5. **Accessed via Object Reference:** Outside the object, non-static variables can be read or updated **only** using `refVar.variableName`.

### Multi-Object Heap Memory Visualization (From Notebook)
```java
class Book {
    String title;
    String author;
    double price;
}

// Creating two separate objects:
Book b1 = new Book(); // Address 0x1
Book b2 = new Book(); // Address 0x2
```

```mermaid
flowchart LR
    subgraph STACK ["Stack Memory"]
        R1["b1 = 0x1"]
        R2["b2 = 0x2"]
    end
    subgraph HEAP ["Heap Memory (Separate Copy per Object)"]
        subgraph O1 ["Object 1 (Address: 0x1)"]
            V1["title = null<br/>author = null<br/>price = 0.0"]
        end
        subgraph O2 ["Object 2 (Address: 0x2)"]
            V2["title = null<br/>author = null<br/>price = 0.0"]
        end
    end
    R1 --> O1
    R2 --> O2
```

---

## 3. Complete Practice Task Solution: `Pen` & `PenDriver` (From Notebook)
**Task:** Design a blueprint for a `Pen` object having properties `type`, `colour`, and `price`. Create **3 objects** of type `Pen`, initialize the object variables for each, and print the properties for all 3 objects.

```java
// Blueprint Class
class Pen {
    String type;
    String colour;
    double price;
}

// Execution / Driver Class
public class PenDriver {
    public static void main(String[] args) {
        // Step 1: Create 3 Pen objects in Heap
        Pen p1 = new Pen();
        Pen p2 = new Pen();
        Pen p3 = new Pen();

        // Step 2: Initialize properties for Pen 1
        p1.type = "Ball";
        p1.colour = "Black";
        p1.price = 20.0;

        // Step 3: Initialize properties for Pen 2
        p2.type = "Gel";
        p2.colour = "Red";
        p2.price = 10.0;

        // Step 4: Initialize properties for Pen 3
        p3.type = "Ball";
        p3.colour = "Blue";
        p3.price = 100.0;

        // Step 5: Print properties for all 3 objects
        System.out.println("--- Pen 1 Details ---");
        System.out.println("Type: " + p1.type + " | Colour: " + p1.colour + " | Price: " + p1.price);

        System.out.println("--- Pen 2 Details ---");
        System.out.println("Type: " + p2.type + " | Colour: " + p2.colour + " | Price: " + p2.price);

        System.out.println("--- Pen 3 Details ---");
        System.out.println("Type: " + p3.type + " | Colour: " + p3.colour + " | Price: " + p3.price);
    }
}
```

---

## 🎯 Topic 28 — Mock Interview Q&A Bank

**Q1. Why are Non-Static variables called "Instance Variables" whereas Static variables are called "Class Variables"?**
> * **Non-static variables** get a **separate memory copy inside every instance (object)** created with `new`. Changing `p1.price` only affects `p1`, not `p2`—hence *Instance Variables*.
> * **Static variables** get **only one shared memory copy** inside the Static Pool Area (SPA) for the entire class. Changing it affects every object—hence *Class Variables*.

**Q2. What happens if you create two objects `Pen p1 = new Pen();` and `Pen p2 = new Pen();`, set `p1.price = 20;`, and then print `p2.price`?**
> It prints **`0.0`**, because `p1` and `p2` point to two completely independent memory blocks in the Heap Area, and `p2.price` retains its JVM-assigned default value (`0.0`).

**Q3. In real-world Java development, what is the drawback of initializing object variables manually one by one (`p1.type = ...; p1.colour = ...;`) like in `PenDriver`?**
> If a class has 10 properties and you create 50 objects, manually writing `p1.prop = val;` 500 times is repetitive, error-prone, and easy to forget. To solve this cleanly, Java uses **Parameterized Constructors** to initialize all non-static variables in a single line at the moment of object creation!

# 📌 Topic 29: Constructors — Default vs. Programmer-Defined

## 1. What is a Constructor?
> **Constructor:** A special **non-static member (initializer)** of a class that executes automatically when an object is created using the `new` operator. Its primary purpose is to **load and initialize the object's non-static (instance) variables**.

### The 3 Core Characteristics of a Constructor
1. **Non-Static Initializer:** Acts as an automatic initializer for non-static members during object instantiation.
2. **Name Match:** The constructor's name **must be strictly identical** to the `ClassName` (including case sensitivity).
3. **No Return Type:** A constructor does **not** return anything after execution—hence it has **no return type, not even `void`**. *(If you add `void` before it, Java treats it as a regular method instead of a constructor!)*

### Syntax
```java
AccessModifier ClassName() {
    // Constructor body (initialization logic)
}
```
*(Valid Access Modifiers: `public`, `protected`, `default`, or `private`. Non-access modifiers like `static`, `final`, and `abstract` are **illegal** on constructors.)*

---

## 2. Classification of Constructors

```mermaid
flowchart TD
    CON["Java Constructors"] --> DEF["1. Default Constructor<br/>(Added automatically by Java Compiler)"]
    CON --> PROG["2. Programmer-Defined Constructor<br/>(Written explicitly by Developer)"]
    PROG --> NOARG["a) No-Argument Constructor<br/>ClassName() { }"]
    PROG --> PARAM["b) Parameterized Constructor<br/>ClassName(datatype v1, datatype v2) { }"]
```

---

## 3. Default Constructor (Compiler-Generated)
> **Default Constructor:** If a programmer **fails to create any constructor** inside a class, the Java Compiler (`javac`) automatically inserts a **no-argument constructor** during compilation.

### Key Rules of the Default Constructor
1. The compiler can **only** create a **no-argument constructor** (never a parameterized one).
2. Its access modifier matches the class's access modifier (`public` if the class is `public`, `default` otherwise), and its body contains `super();`.
3. **Crucial Trap:** The moment a programmer writes **even ONE constructor** (whether no-arg or parameterized), the compiler **stops adding** the default constructor!

### Before Compilation vs. After Compilation (From Notebook)

| Developer Source Code (`.java`) | Compiler Generated Code (`.class`) |
| :--- | :--- |
| ```java<br/>class Book {<br/>}<br/>``` | ```java<br/>class Book {<br/>    Book() {<br/>        super();<br/>    }<br/>}<br/>``` |
| ```java<br/>public class Pen {<br/>}<br/>``` | ```java<br/>public class Pen {<br/>    public Pen() {<br/>        super();<br/>    }<br/>}<br/>``` |

---

## 4. Programmer-Defined Constructors (No-Arg vs. Parameterized)

### A. No-Argument Constructor
* A constructor defined by the programmer **without any formal arguments** (`ClassName() { ... }`).
* **Drawback:** Every object created using a no-argument constructor receives the **exact same hardcoded values**.

### B. Parameterized Constructor
* A constructor defined by the programmer **with one or more formal arguments** (`ClassName(datatype v1, datatype v2, ...) { ... }`).
* **Advantage:** Allows us to initialize each object's instance variables with **unique, dynamic values at the exact time of object creation** (in a single line!).

---

## 🎯 Topic 29 — Mock Interview Q&A Bank

**Q1. What happens if you write `public void Book() { }` inside `class Book`?**
> It will **compile without any error**, because Java treats `void Book()` as a **regular non-static method** that happens to share the class name—NOT a constructor! Meanwhile, the compiler still inserts the actual default constructor `Book()`.

**Q2. If you define ONLY a parameterized constructor `public Book(String title)` in `class Book`, what happens when you write `Book b = new Book();` in `main()`?**
> You get a **Compile-Time Error** (`constructor Book in class Book cannot be applied to given types`). Because you defined a programmer-defined constructor, the compiler **no longer generates** the default no-arg constructor!

**Q3. Can a constructor be `private`? Where is it used in real-world Java?**
> **Yes!** A constructor can use any of the 4 access modifiers (`public`, `protected`, `default`, `private`). Making a constructor `private` prevents other classes from creating objects directly with `new`, which is the foundation of the **Singleton Design Pattern** and utility classes like `java.lang.Math`.

**Q4. Can constructors be `static`, `final`, or `abstract`?**
> **No, never.** Constructors are meant to initialize individual objects (non-static), cannot be inherited/overridden (so `final` is meaningless), and must have a body to execute upon `new` (so `abstract` is illegal).

---
---

# 📌 Topic 30: The `this` Keyword & Object Initialization Workflow

## 1. What is the `this` Keyword?
> **`this` Keyword:** A predefined non-static reference variable available inside every constructor and non-static method that **always holds the memory address (reference) of the current object** under execution.

### Why Do We Need `this`? (The Shadowing Problem)
When the formal parameter names of a constructor match the object's non-static variable names (e.g., `title`, `author`, `price`), the local parameter **shadows** the instance variable:
* `title = title;` $
ightarrow$ Assigns the local variable to itself! The Heap object's `title` remains `null`.
* `this.title = title;` $
ightarrow$ Stores the local parameter `title` into the **current Heap object's** `title` variable!

### The 2 Rules for Using `this` (From Notebook)
1. **Same Name (Shadowing):** If the local variable (parameter) name and object variable name are the **same**, `this.variableName` is **mandatory** to refer to the object variable.
2. **Different Name:** If the local variable name and object variable name are **different** (e.g., `String t` vs. `String title`), `title = t;` works directly without `this`.

---

## 2. Complete Code & Heap Memory Workflow (From Notebook)

```java
// Blueprint Class
public class Book {
    String title;
    String author;
    double price;

    // Parameterized Constructor using 'this'
    public Book(String title, String author, double price) {
        this.title = title;
        this.author = author;
        this.price = price;
    }
}

// Driver Class
public class BookDriver {
    public static void main(String[] args) {
        Book b1 = new Book("Harry Potter", "JD", 2500);
        Book b2 = new Book("Sheela Ki Jawani", "Atharva Deshmukh", 4000);
        Book b3 = new Book("Shakila Ki Prem Katha", "Sheela", 1000);

        System.out.println(b1.title + " | " + b1.author + " | " + b1.price);
        System.out.println(b2.title + " | " + b2.author + " | " + b2.price);
        System.out.println(b3.title + " | " + b3.author + " | " + b3.price);
    }
}
```

### Visual Heap Execution Trace (`this` Pointer Resolution)

```mermaid
flowchart LR
    subgraph STACK ["Stack Memory"]
        B1["b1 = 0x1"]
        B2["b2 = 0x2"]
        B3["b3 = 0x3"]
    end
    subgraph HEAP ["Heap Memory (Initialized via 'this' during Constructor call)"]
        O1["Object 0x1 (this = 0x1)<br/>title = 'Harry Potter'<br/>author = 'JD'<br/>price = 2500.0"]
        O2["Object 0x2 (this = 0x2)<br/>title = 'Sheela Ki Jawani'<br/>author = 'Atharva Deshmukh'<br/>price = 4000.0"]
        O3["Object 0x3 (this = 0x3)<br/>title = 'Shakila Ki Prem Katha'<br/>author = 'Sheela'<br/>price = 1000.0"]
    end
    B1 --> O1
    B2 --> O2
    B3 --> O3
```

---

## 3. Hidden JVM Steps Inside Every Constructor (From Notebook)
Whenever `new ClassName(...)` runs, before your custom constructor lines execute, the JVM performs **3 hidden steps** inside the newly allocated Heap object:
1. **Loads all non-static variables** into the Heap object.
2. **Assigns default values** (`null`, `0`, `0.0`, `false`) to all non-static variables.
3. **Executes all non-static initializers** (single-line declarations like `String brand = "Cello";` and multi-line `{ ... }` non-static blocks) from top to bottom.

---

## 🎯 Topic 30 — Mock Interview Q&A Bank

**Q1. Can we use the `this` keyword inside `main()` or any `static` method?**
> **No!** Writing `this` inside a `static` method throws a **Compile-Time Error** (`non-static variable this cannot be referenced from a static context`), because `static` methods belong to the class and execute without any current object.

**Q2. What happens if you forget `this.` when parameter names match instance variables (`title = title;`)?**
> There is **no compile-time error**, which makes it a sneaky logical bug! The parameter simply assigns its value back to itself, leaving the Heap object's `title` uninitialized at its default value (`null`).

**Q3. Can we print `this` inside a constructor (`System.out.println(this);`)?**
> **Yes!** It prints the exact reference string (`ClassName@hexHashCode`) of the object currently being constructed—which will match `System.out.println(b1);` in `main()`.

---
---

# 📌 Topic 31: Constructor Overloading & Constructor Chaining (`this()`)

## 1. Constructor Overloading
> **Constructor Overloading:** The process of creating **multiple constructors inside the same class** with the **same constructor name (`ClassName`)** but **different formal parameter lists** (differing in number, data type, or sequence of parameters).

* **Real-World Purpose:** Gives users flexibility to create an object in multiple ways depending on how much data they have available at creation time (e.g., creating a `Pen` with just default brand, or with colour, or with colour + type, or with all 4 properties).

### Code Example Without Chaining (Notice Code Repetition of `brand = "Cello";`)
```java
public class Pen {
    String brand;
    String colour;
    String type;
    double price;

    public Pen() {
        brand = "Cello";
    }

    public Pen(String colour) {
        brand = "Cello";
        this.colour = colour;
    }

    public Pen(String colour, String type) {
        brand = "Cello";
        this.colour = colour;
        this.type = type;
    }

    public Pen(String colour, String type, double price) {
        brand = "Cello";
        this.colour = colour;
        this.type = type;
        this.price = price;
    }
}
```

---

## 2. Constructor Chaining & Call to `this()`
> **Constructor Chaining:** The process of **one constructor calling another constructor** to reuse initialization logic and eliminate duplicate code.

Java provides **two statements** to achieve constructor chaining:
1. **`this(actual_args, ...);`** — Calls another constructor of the **same class**.
2. **`super(actual_args, ...);`** — Calls a constructor of the **immediate super (parent) class**.

### The 4 Strict Rules of `this()` (From Notebook)
1. **Constructor-Only:** `this()` can **only** be written inside a **constructor body** (never inside a normal method).
2. **Must Be the First Statement:** `this(...)` **must be the very first executable line** inside the constructor body. Writing any statement before `this()` causes a **Compile-Time Error**. *(Consequently, a constructor can contain **at most ONE** `this()` call.)*
3. **No Recursive Calls:** A constructor cannot call itself directly (`Pen() { this(); }`) or form a cycle (`A -> B -> A`), which throws a **`recursive constructor invocation`** Compile-Time Error.
4. **The `$n - 1$` Rule:** If a class has **$n$ constructors**, at most **$n - 1$ constructors** can contain a `this()` statement—at least **one constructor** must terminate the chain without calling `this()` (otherwise it forms an infinite cycle!).

---

## 3. Refactored `Pen` Class with Constructor Chaining (From Notebook)
* **Key Advantage:** **Code Reusability** — `brand = "Cello";` is written **only once** in the no-arg constructor and reused across all overloaded constructors!

```java
public class Pen {
    String brand;
    String colour;
    String type;
    double price;

    // 1. Base Constructor (Terminates chain -> n - 1 rule)
    public Pen() {
        this.brand = "Cello";
    }

    // 2. Chains to Pen()
    public Pen(String colour) {
        this(); // Calls Pen() -> sets brand = "Cello"
        this.colour = colour;
    }

    // 3. Chains to Pen(String colour)
    public Pen(String colour, String type) {
        this(colour); // Calls Pen(colour) -> which calls Pen()
        this.type = type;
    }

    // 4. Chains to Pen(String colour, String type)
    public Pen(String colour, String type, double price) {
        this(colour, type); // Calls Pen(colour, type) -> chains all the way up!
        this.price = price;
    }

    public static void main(String[] args) {
        Pen p = new Pen("Blue", "Gel", 25.0);
        System.out.println(p.brand + " | " + p.colour + " | " + p.type + " | " + p.price);
        // Output: Cello | Blue | Gel | 25.0
    }
}
```

### Visual Constructor Chaining Execution Flow (`new Pen("Blue", "Gel", 25.0)`)

```mermaid
sequenceDiagram
    participant Main as main(): new Pen("Blue", "Gel", 25.0)
    participant C4 as Pen(colour, type, price)
    participant C3 as Pen(colour, type)
    participant C2 as Pen(colour)
    participant C1 as Pen()

    Main->>C4: Invokes 3-arg constructor
    C4->>C3: 1st line: this("Blue", "Gel")
    C3->>C2: 1st line: this("Blue")
    C2->>C1: 1st line: this()
    Note over C1: Executes: brand = "Cello"
    C1-->>C2: Returns control
    Note over C2: Executes: this.colour = "Blue"
    C2-->>C3: Returns control
    Note over C3: Executes: this.type = "Gel"
    C3-->>C4: Returns control
    Note over C4: Executes: this.price = 25.0
    C4-->>Main: Returns fully initialized object reference!
```

---

## 🎯 Topic 31 — Mock Interview Q&A Bank

**Q1. What is the difference between `this` keyword and `this()` statement?**
> * **`this`** is a **reference variable** that holds the memory address of the current object (used to resolve shadowing like `this.name = name`).
> * **`this()`** is a **constructor-calling statement** used to invoke another overloaded constructor within the same class (Constructor Chaining).

**Q2. Can we use both `this()` and `super()` inside the same constructor?**
> **No!** Both `this()` and `super()` have the strict rule that they **must be the first statement** inside a constructor. Since two statements cannot both occupy line 1, using both in the same constructor causes a **Compile-Time Error**.

**Q3. If a class has 4 constructors, what is the maximum number of constructors that can have `this()`?**
> **$4 - 1 = 3$ constructors.** If all 4 constructors had `this()`, they would form a closed loop, causing a **`recursive constructor invocation`** Compile-Time Error.

**Q4. Why must `this()` be the first statement in a constructor?**
> To guarantee that the object's foundational state is initialized cleanly in a predictable top-down order before the current constructor adds its own specific initialization logic on top of it.


# 📌 Topic 32: Non-Static Methods & Non-Static Context

## 1. Core Concept
> **Non-Static Method (Instance Method):** A method declared inside a class **without** using the `static` modifier. It belongs to an **object (instance)** of that class rather than the class itself.

### Why Do We Need Non-Static Methods?
The primary purpose of a non-static method is to **access and operate on the object's non-static properties (instance variables)**—such as:
1. **Reading** object data *(e.g., getters / display methods)*
2. **Writing / Initializing** object data *(e.g., setters)*
3. **Validating** object data *(e.g., a `Login` object's `validate()` method checking its `username` and `password`)*
4. **Manipulating / Calculating** with object data *(e.g., a `Box` object's `getVolume()` calculating `length * breadth * height`)*

### Real-World Object Visualization (From Notebook)
Every object created in the **Heap Area** (`0x1`, `0x2`, `0x3`) receives its own instance variables along with access to the class's non-static methods:

```mermaid
flowchart LR
    subgraph HEAP ["Heap Area (Multiple Object Copies)"]
        subgraph O1 ["Box Object 1 (0x1)"]
            B1["l = 2, b = 3, h = 4<br/>getVolume() -> 24"]
        end
        subgraph O2 ["Box Object 2 (0x2)"]
            B2["l = 5, b = 5, h = 2<br/>getVolume() -> 50"]
        end
        subgraph O3 ["Login Object (0x3)"]
            L1["username = 'Alex'<br/>password = '123'<br/>validate() -> true"]
        end
    end
```

---

## 2. The 6 Characteristics of Non-Static Methods
1. **Object-Level Allocation:** Non-static methods are associated with the **object** (loaded when an object is instantiated via `new`).
2. **Object Required from Static Context:** We **cannot** call a non-static method directly from a `static` method without first creating an object (causes Compile-Time Error).
3. **Invoked via Object Reference:** Called using `objectRef.methodName(args);`.
4. **Available for Every Object:** Every object created from the class can invoke the non-static method on its own specific data.
5. **Non-Static Context:** Any block belonging to a non-static member—such as a **non-static method body**, **constructor body**, or **non-static initializer block**—is called a **Non-Static Context**.
6. **Direct Access Inside Non-Static Context:** Inside a non-static context, we can access **BOTH `static` and `non-static` members of the same class directly** without needing `ClassName` or `new` (because `this` object is already active!).

### Code Example: `Login` Validation & `Box` Volume
```java
class Login {
    String username;
    String password;

    public Login(String username, String password) {
        this.username = username;
        this.password = password;
    }

    // Non-Static Method operating on the current object's properties
    public boolean validate() {
        return username.equals("admin") && password.equals("pass123");
    }

    public static void main(String[] args) {
        Login user1 = new Login("admin", "pass123");
        Login user2 = new Login("guest", "0000");

        System.out.println("User 1 Valid? " + user1.validate()); // true
        System.out.println("User 2 Valid? " + user2.validate()); // false
    }
}
```

---

## 🎯 Topic 32 — Mock Interview Q&A Bank

**Q1. What is a "Non-Static Context" in Java, and what makes it special?**
> A **Non-Static Context** is any execution block tied to an instance—specifically a **non-static method**, a **constructor**, or a **non-static initializer block**. Because an object (`this`) is guaranteed to exist whenever execution enters a non-static context, you can directly access both **static** and **non-static** variables/methods of that class without creating a new object.

**Q2. When should you make a method `static` vs. `non-static` in a real-world project?**
> * Make a method **`non-static`** if it needs to read, validate, or modify an object's **instance variables** (e.g., `account.withdraw(500)`).
> * Make a method **`static`** if it is a general utility operation that depends **only on its input parameters** and does not touch any object state (e.g., `Math.max(10, 20)`).

**Q3. Where are the bytecode instructions of a non-static method actually stored in JVM memory?**
> Even though we conceptually say every object has its non-static methods, the JVM does **not** duplicate method bytecode inside every Heap object (that would waste RAM). The method's bytecode is stored **once** in the **Method Area / Metaspace**, and when `obj.method()` is called, the JVM implicitly passes `obj`'s address as the hidden **`this`** reference!

---
---

# 📌 Topic 33: The `static` Modifier — Static Variables & Static Methods

## 1. What is `static`?
> **`static`:** A reserved keyword and **non-access modifier** used to create **class-level members** that belong to the class itself rather than any individual object.

### The 4 Types of `static` Members in Java
1. **Static Variables** *(Class Variables)*
2. **Static Methods** *(Class Methods)*
3. **Static Initializers** *(Static Blocks — single-line & multi-line)*
4. **Static Nested Classes** *(A static class declared inside another class)*

*(Note: A top-level outer class, a constructor, or a local variable **cannot** be declared `static`.)*

---

## 2. Static Methods
> **Static Method:** A method declared using the `static` keyword.

### Characteristics & Calling Rules
1. Memory/registration for static methods is allocated in the **Class Block / Static Pool Area (SPA)** during class loading.
2. Can be invoked **without creating an object**.
3. **Within the Same Class:** Can be called **directly** by method signature (`print();`) or via class name (`Demo.print();`).
4. **In a Different Class:** Can be called using **`ClassName.methodName();`** (preferred) or via an object reference (`refVar.methodName();` — works, but not recommended).

---

## 3. Static Variables (Class Variables)
> **Static Variable:** A global variable declared directly inside a class body using the `static` keyword.

### The 6 Characteristics of Static Variables
1. **Default Initialization:** Automatically assigned default values (`0`, `0.0`, `null`, `false`, `' '`) by the JVM if not explicitly initialized.
2. **Access Anywhere:** Accessible directly by name within the same class, and via `ClassName.varName` in a different class.
   * *Shadowing Rule:* If a local variable has the same name as a static variable, use `ClassName.varName` to access the static variable.
3. **Single Memory Copy:** Memory is allocated **only ONCE** in the **Static Pool Area (SPA)** irrespective of how many objects are created (`0`, `1`, or `1,000`). If one object modifies a static variable, the change is visible to **all** objects!
4. **No Object Needed:** Can be accessed and modified without creating an object.
5. **Also Called Class Variables:** Because they belong to the entire class rather than a single instance.
6. **Not Stored Inside Objects:** Memory for static variables is **never** allocated inside individual Heap objects—it resides in the **Static Pool Area (SPA)**.

---

## 🎯 Topic 33 — Mock Interview Q&A Bank

**Q1. What is the difference between a Static Variable and a Non-Static Variable?**
> * **Static Variable:** Declared with `static`; stored **once** in the Static Pool Area (SPA); shared across all objects (modifying it affects every object); used for common/fixed class properties (e.g., `static String collegeName = "IIT"`).
> * **Non-Static Variable:** Declared without `static`; allocated a **separate copy inside every Heap object**; modifying it only affects that specific object; used for unique object properties (e.g., `String studentName`).

**Q2. Can we declare a `static` variable inside `main()` or any method?**
> **No!** Local variables inside methods cannot be `static`. Declaring `static int x = 10;` inside a method causes a **Compile-Time Error** (`illegal start of expression`).

**Q3. If `Demo d = null;`, what happens when you execute `System.out.println(d.staticVar);` or `d.staticMethod();`?**
> **Tricky Interview Classic!** It **does NOT throw a `NullPointerException`**! Because `staticVar` and `staticMethod()` are `static`, the compiler resolves them using the **reference type (`Demo`)** at compile time (`Demo.staticVar` / `Demo.staticMethod()`), completely ignoring that `d` is `null` at runtime!

---
---

# 📌 Topic 34: Static Initializers & Complete JVM Memory Architecture

## 1. Types of Static Initializers
> **Static Initializer:** A static construct used to initialize `static` variables or execute setup logic automatically when a class is loaded into JVM memory.

There are **two types** of static initializers:

### A. Single-Line Static Initializer
Declaring and initializing a static variable on the same line:
```java
class Demo {
    static int a = 50; // Single-line static initializer
}
```

### B. Multi-Line Static Initializer (Static Block)
A `static { ... }` block declared directly inside a class body:
```java
class Demo {
    static int a;

    static {
        // Multi-line static initializer block
        a = 50;
        System.out.println("Static block executed during class loading!");
    }
}
```

### The 3 Characteristics of Static Blocks (From Notebook)
1. **Executes During Class Loading:** Static initializers execute automatically when the **Class Loader** loads the `.class` file into memory—**even before `main()` starts**!
2. **Executes Only ONCE:** A static block runs **strictly once** per class load in the entire lifetime of the program.
3. **Top-to-Bottom Execution Order:** If a class contains multiple static variables and multiple static blocks, they execute sequentially from **top to bottom** in the exact order they appear in the source file.

---

## 2. Complete JVM Memory Trace: Method Area, Static Area & Heap Area (From Notebook)

Let's trace the exact program and memory diagram from your notebook pages:

```java
class Demo {
    static int a;   // Static variable (default = 0 in Static Area)
    int age;        // Non-static variable (default = 0 inside Heap Object)
}

public class DemoDriver {
    public static void main(String[] args) {
        Demo d = new Demo();
        d.age = 10;

        System.out.println(d.age);    // Output: 10 (Fetched from Heap Object 0x1)
        System.out.println(Demo.a);   // Output: 0  (Fetched from Demo's Static Area)
        System.out.println(d.a);      // Output: 0  (Fetched via one-way link from Object 0x1 to Demo's Static Area)
    }
}
```

### Visual JVM Memory Architecture (Exact Notebook Diagram)

```mermaid
flowchart TB
    subgraph META ["1. Method Area / Metaspace (Bytecode Storage)"]
        M1["class DemoDriver { main() bytecode }"]
        M2["class Demo { bytecode }"]
    end

    subgraph SPA ["2. Static Pool Area / Static Area (In Heap)"]
        S_DRV["DemoDriver Static Block<br/>Signature Table:<br/>• main(String[]) -> addr: 420"]
        S_DEMO["Demo Static Block<br/>• static int a = 0"]
    end

    subgraph HEAP ["3. Heap Area (Object Storage)"]
        OBJ["Demo Object (Address: 0x1)<br/>• int age = 10"]
    end

    subgraph STACK ["4. Stack Area (Execution Area)"]
        FRAME["main() Stack Frame<br/>• Demo d = 0x1"]
    end

    FRAME -- "Points to Object (0x1)" --> OBJ
    OBJ -. "One-Way Link to Class Static Area<br/>(resolves d.a)" .-> S_DEMO
    FRAME -- "Demo.a resolves directly" --> S_DEMO
```

### Step-by-Step Execution Flow
1. **Class Loading (`DemoDriver`):** JVM invokes the Class Loader to load `DemoDriver` bytecode into the **Method Area** and registers `main()` in `DemoDriver`'s **Static Area**.
2. **`main()` Pushed to Stack:** JVM invokes `main()`, creating a stack frame in the **Stack Area**.
3. **Class Loading (`Demo`):** Upon encountering `Demo d = new Demo();`, the Class Loader loads `Demo` into the **Method Area** and allocates `static int a = 0` inside `Demo`'s **Static Area** (only once).
4. **Object Instantiation (`new Demo()`):** The `new` operator allocates a `Demo` object at address `0x1` in the **Heap Area**, loading `int age = 0`. Reference variable `d` in `main()`'s stack frame stores `0x1`.
5. **Execution & Output:**
   * `d.age = 10;` updates `age` inside Heap object `0x1` to `10`.
   * `System.out.println(d.age);` $
ightarrow$ **`10`**
   * `System.out.println(Demo.a);` $
ightarrow$ **`0`**
   * `System.out.println(d.a);` $
ightarrow$ **`0`** (Object `0x1` follows its internal class metadata pointer to `Demo`'s Static Area).

---

## 🎯 Topic 34 — Mock Interview Q&A Bank

**Q1. Which executes first in Java: a `static` block or the `main()` method?**
> The **`static` block** always executes first! Because static initializers run during the **class-loading phase**, whereas `main()` is invoked by the JVM *after* the class has finished loading.

**Q2. Can we print something on the console in Java without writing a `main()` method?**
> **Historical Interview Question!**
> * In **JDK 1.6 and earlier**, yes—you could put `System.out.println("Hello"); System.exit(0);` inside a `static` block and run the class without `main()`.
> * From **JDK 1.7 onward**, **no**—the JVM checks for `public static void main(String[] args)` *before* executing static blocks and immediately throws `Main method not found` if it is missing.

**Q3. In what order do Static Blocks, Non-Static Blocks, and Constructors execute when you create an object?**
> 1. **Static Initializers / Static Blocks** (top-to-bottom, **once** when class loads)
> 2. **Non-Static Initializers / Instance Blocks** (top-to-bottom, **every time** `new` is called)
> 3. **Constructor Body** (**every time** `new` is called, immediately after non-static blocks finish)

# 📌 Topic 35: Object-Oriented Programming (OOP) & Encapsulation

## 1. Core Concept & Bottom-Up Design
> **Object-Oriented Programming (OOP):** A programming paradigm that helps developers build real-world applications (such as Uber, Ola, Flipkart) by modeling software around **real-world entities**, storing both their **properties (data)** and **behaviors (actions)** together.

### Bottom-Up Design Approach
To build an OOP application, Java follows a **3-step Bottom-Up Design**:
1. **Step 1 — Analyse the Real-World Object:**
   * Identify its **Properties / Attributes** (data members).
   * Identify its **Actions / Behaviors** (member functions).
2. **Step 2 — Design the Blueprint:** Create a `class` containing those variables and methods.
3. **Step 3 — Instantiate the Class:** Create physical objects in Heap memory using `new`.

### The 4 Pillars (Design Principles) of OOP
1. **Encapsulation**
2. **Inheritance**
3. **Polymorphism**
4. **Abstraction**

---

## 2. Encapsulation & Data Hiding
> **Encapsulation:** The process of wrapping/binding **data members (properties/variables)** and **function members (actions/methods)** together inside a single unit (`class`) and protecting them using **access modifiers** (`private`).

### Real-World Example: `ATM` Class (From Notebook)
```mermaid
flowchart TB
    subgraph ATM ["Class: ATM (Encapsulated Unit)"]
        ATTR["Properties / Attributes (Data Members)<br/>• private int atmId<br/>• private String location<br/>• private double money"]
        BEH["Behaviours / Actions (Function Members)<br/>• public void withdraw()<br/>• public void deposit()<br/>• public void balanceCheck()"]
    end
```

### Advantage: Data Hiding
> **Data Hiding:** Restricting direct external access to an object's sensitive attributes (`private`) and providing **controlled, validated access** exclusively through `public` methods (**Getters** and **Setters**).

```mermaid
flowchart LR
    EXT["External Code / User"] -- "❌ Direct Access Blocked<br/>(private variables)" --> PRIV["private rollNo, name, age, collegeName"]
    EXT -- "✅ Controlled Read / Modify" --> GS["Public Getters & Setters<br/>getAge() / setAge()"]
    GS -- "Validates & Accesses" --> PRIV
```

* **2 Key Advantages of Data Hiding:**
  1. **Security:** Prevents unauthorized or accidental corruption of internal object state.
  2. **Validation:** Allows the developer to verify incoming data inside setter methods before storing it (e.g., rejecting `age < 18`).

---

## 3. Complete Encapsulated `Student` & `StudentDriver` Implementation (From Notebook)

```java
// Fully Encapsulated Java Bean Class
public class Student {
    // 1. Private Data Members (Data Hiding)
    private int rollNo;
    private String name;
    private int age;
    private String collegeName;

    // 2. Public No-Arg Constructor
    public Student() {
    }

    // 3. Public Getters & Setters (with Validation in setAge)
    public int getRollNo() {
        return rollNo;
    }

    public void setRollNo(int rollNo) {
        this.rollNo = rollNo;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        if (age < 18) {
            System.out.println("Invalid Age");
            return; // Rejects invalid data before modifying this.age
        }
        this.age = age;
    }

    public String getCollegeName() {
        return collegeName;
    }

    public void setCollegeName(String collegeName) {
        this.collegeName = collegeName;
    }
}

// Driver Class
public class StudentDriver {
    public static void main(String[] args) {
        Student s1 = new Student();
        Student s2 = new Student();
        Student s3 = new Student();

        s1.setRollNo(1);
        s1.setName("Sahil");
        s1.setAge(22);
        s1.setCollegeName("NHITM");

        s2.setRollNo(2);
        s2.setName("Swasti");
        s2.setAge(22);
        s2.setCollegeName("CSMU");

        s3.setRollNo(3);
        s3.setName("Akshay");
        s3.setAge(22);
        s3.setCollegeName("NHITM");

        System.out.println(s1.getRollNo());
        System.out.println(s1.getName());
        System.out.println(s1.getAge());
        System.out.println(s1.getCollegeName());
    }
}
```

---

## 🎯 Topic 35 — Mock Interview Q&A Bank

**Q1. What is the difference between Encapsulation and Data Hiding?**
> * **Encapsulation** is the bundling of data (variables) and methods that operate on that data into a single unit (`class`).
> * **Data Hiding** is a security mechanism achieved *through* encapsulation by marking variables `private` so external classes cannot access them directly without going through controlled `public` methods.

**Q2. How can you make a class Read-Only or Write-Only in Java?**
> * **Read-Only Class:** Declare all fields `private` and provide **only `public` getter methods** (no setters).
> * **Write-Only Class:** Declare all fields `private` and provide **only `public` setter methods** (no getters).

**Q3. What is a Java Bean class?**
> A standard Java class that follows 3 conventions: (1) has a `public` no-argument constructor, (2) declares all properties as `private`, and (3) provides `public` `getXxx()` and `setXxx()` methods for accessing those properties.

---
---

# 📌 Topic 36: Object Relationships & `HAS-A` Relationship (Early vs. Lazy Instantiation)

## 1. What is a Relationship?
> **Relationship:** A connection established between two or more objects/classes so they can collaborate and reuse functionality.

```mermaid
flowchart TD
    REL["Relationships in Java"] --> HASA["1. HAS-A Relationship<br/>(Association — Object Dependency)"]
    REL --> ISA["2. IS-A Relationship<br/>(Inheritance — Parent & Child)"]
    HASA --> COMP["a) Composition<br/>(Strong Association / Owned Lifecycle)"]
    HASA --> AGG["b) Aggregation<br/>(Weak Association / Independent Lifecycle)"]
```

---

## 2. `HAS-A` Relationship & How to Achieve It
> **`HAS-A` Relationship:** When one object (**Depending / Container Object**) is dependent on another object (**Dependent / Content Object**).
> * *Examples:* A **Car HAS-A Engine**, a **Phone HAS-A SIM**, **Flipkart HAS-A Products, Seller, User, and Address**.

### How to Implement `HAS-A` in Java (2 Steps)
1. **Step 1:** Declare a **reference variable** of the dependent class inside the depending class (`Engine e;`).
2. **Step 2 (Instantiation):** Create an instance of the dependent object (`new Engine()`) and store its memory reference (`0x2`) inside the depending object (`0x1`).

```mermaid
flowchart LR
    subgraph STACK ["Stack"]
        C["Car c = 0x1"]
    end
    subgraph HEAP ["Heap Memory"]
        CAR["Car Object (0x1 — Depending)<br/>• brand, colour, type<br/>• Engine e = 0x2"]
        ENG["Engine Object (0x2 — Dependent)<br/>• double hp = 148.0"]
    end
    C --> CAR
    CAR -- "Holds Reference (0x2)" --> ENG
```

---

## 3. Design Techniques for Dependent Object Creation

### Technique 1: Early Instantiation (Using Initializer)
* The dependent object is created **immediately at the exact moment** the depending object is instantiated (via a single-line or multi-line initializer).

```java
public class Engine {
    private double hp;

    public Engine(double hp) {
        super();
        this.hp = hp;
    }

    public double getHp() {
        return hp;
    }

    public void setHp(double hp) {
        this.hp = hp;
    }
}

public class Car {
    private String brand;
    private String colour;
    private String type;

    // Early Instantiation: Engine object is created automatically when Car is created
    private Engine e = new Engine(148.0);

    public Car(String brand, String colour, String type) {
        this.brand = brand;
        this.colour = colour;
        this.type = type;
    }

    public String getBrand() { return brand; }
    public void setBrand(String brand) { this.brand = brand; }

    public String getColour() { return colour; }
    public void setColour(String colour) { this.colour = colour; }

    public String getType() { return type; }
    public void setType(String type) { this.type = type; }

    public Engine getE() { return e; }
    public void setE(Engine e) { this.e = e; }
}

public class CarDriver {
    public static void main(String[] args) {
        Car c = new Car("Volvo", "Black", "SUV");
        // Method Chaining across HAS-A objects:
        System.out.println(c.getE().getHp()); // Output: 148.0
    }
}
```

### Technique 2: Lazy Instantiation (Using a Helper Method)
* The dependent object is **NOT** created when the container object is created (its reference stays `null`). Instead, it is created **later on demand** only when a dedicated **Helper Method** is called.

```java
public class Passport {
    private String pId;

    public Passport(String pId) {
        this.pId = pId;
    }

    public String getpId() { return pId; }
    public void setpId(String pId) { this.pId = pId; }
}

public class Person {
    private String name;
    private int age;
    private String address;
    private Passport p; // Starts as null (Lazy)

    public Person(String name, int age, String address) {
        this.name = name;
        this.age = age;
        this.address = address;
    }

    // Helper Method for Lazy Instantiation
    public void createPassport(String pId) {
        p = new Passport(pId);
    }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }

    public String getAddress() { return address; }
    public void setAddress(String address) { this.address = address; }

    public Passport getP() { return p; }
    public void setP(Passport p) { this.p = p; }
}

public class PersonDriver {
    public static void main(String[] args) {
        Person p1 = new Person("Atharva", 23, "Pune");
        System.out.println(p1.getP()); // Output: null (Passport not created yet)

        // Trigger Lazy Instantiation via Helper Method
        p1.createPassport("137xyz");
        System.out.println(p1.getP());           // Output: Passport@1234 (Reference address)
        System.out.println(p1.getP().getpId());  // Output: 137xyz
    }
}
```

---

## 4. Composition vs. Aggregation (Types of `HAS-A`)

| Feature | Composition (Strong `HAS-A`) | Aggregation (Weak `HAS-A`) |
| :--- | :--- | :--- |
| **Association Strength** | **Strong association** (Part-Of relationship) | **Weak association** (Has-A relationship) |
| **Lifecycle Dependency** | Content object **cannot exist** without the owning object. Destroying the owner destroys the content. | Content object **can exist independently**. Destroying the container does NOT destroy the content. |
| **Typical Instantiation** | Usually **Early Instantiation** (created inside owner class) | Usually **Lazy Instantiation** or passed via constructor/setter |
| **Real-World Example** | **House & Room** (`class House { Room r = new Room(); }`) | **Department & Teacher**, **Phone & SIM** |

---

## 🎯 Topic 36 — Mock Interview Q&A Bank

**Q1. What is the difference between Early Instantiation and Lazy Instantiation?**
> * **Early Instantiation:** The dependent object is created at the exact same time as the depending object (e.g., `Engine e = new Engine();` inside `Car`), ensuring it is always ready to use.
> * **Lazy Instantiation:** The dependent object is only created when explicitly requested via a helper method (e.g., `p1.createPassport("137xyz")`), saving Heap memory when the dependent object isn't always needed.

**Q2. How do Composition and Aggregation differ in terms of object lifecycle?**
> In **Composition** (like a `House` and a `Room`), the container owns the content object—if the `House` is destroyed, the `Room` ceases to exist. In **Aggregation** (like a `Department` and a `Teacher`, or a `Phone` and a `SIM`), both objects have independent lifecycles—if the `Department` closes, the `Teacher` still exists.

**Q3. Why should you prefer `HAS-A` (Composition/Aggregation) over `IS-A` (Inheritance) when two classes don't share a true parent-child type relationship?**
> Because `IS-A` tightly couples a subclass to a superclass (and Java only allows single class inheritance), whereas `HAS-A` gives flexible code reuse without exposing internal superclass implementation details.

---
---

# 📌 Topic 37: `IS-A` Relationship & Inheritance

## 1. Core Concept
> **`IS-A` Relationship:** A parent–child relationship between two classes where the **parent class** represents a **generalized entity** and the **child class** represents a **specialized entity** (e.g., a **Neurologist IS-A Doctor**).

```mermaid
flowchart BT
    CHILD["Child / Subclass / Derived Class:<br/>Neurologist (Specialized Object)<br/>• String surgeon<br/>• neurologySurgery()"] -- "IS-A (extends)" --> PARENT["Parent / Superclass / Base Class:<br/>Doctor (Generalized Object)<br/>• int dlNo<br/>• checkup(), ecg()"]
```

> **Inheritance:** The OOP mechanism by which one class (**Subclass / Child / Derived Class**) acquires all accessible properties (variables) and behaviors (methods) of another class (**Superclass / Parent / Base Class**).

### How to Achieve Inheritance in Java (2 Keywords)
1. **`extends`:** Used between **two classes** (`class B extends A`) or **two interfaces** (`interface B extends A`).
2. **`implements`:** Used between a **class and an interface** (`class B implements A`).

---

## 2. Member Access Rules & Heap Memory Model (From Notebook)

```java
public class A {
    int a = 10;
}

public class B extends A {
    int b = 20;
}

public class Driver {
    public static void main(String[] args) {
        // 1. Subclass Object
        B b = new B();
        System.out.println(b.a);          // 10 (Inherited from A)
        System.out.println(b.b);          // 20 (Own member of B)
        System.out.println(b.toString()); // Inherited from java.lang.Object!

        // 2. Superclass Object
        A a = new A();
        System.out.println(a.a);          // 10 (Own member of A)
        System.out.println(a.toString()); // Inherited from java.lang.Object
        // System.out.println(a.b);       // ❌ CTE: Superclass reference CANNOT access subclass members!
    }
}
```

### Heap Object Structure for `B b = new B();` (`0x1`)
When you instantiate the subclass `B`, the JVM allocates a **single combined object (`0x1`)** in Heap memory that contains:
1. `java.lang.Object` members (default root superclass of every Java class)
2. `class A` non-static members (`a = 10`)
3. `class B` non-static members (`b = 20`)

### Access Summary Rules
* With a **Subclass object reference (`b`)**, you can access **both** parent class (`static` & `non-static`) and child class members.
* With a **Subclass name (`B.staticVar`)**, you can access `static` members of the parent class.
* With a **Superclass reference (`a`)**, you **cannot** access members declared in the subclass (`a.b` $
ightarrow$ **CTE**).
* **What CANNOT be inherited?** `private` members (not visible outside their class) and **Constructors** (not class members—they are invoked via `super()`).

---

## 🎯 Topic 37 — Mock Interview Q&A Bank

**Q1. What is the default superclass of every class in Java?**
> **`java.lang.Object`** is the implicit root superclass of every predefined and user-defined class in Java, which is why every object automatically has methods like `toString()`, `equals()`, and `hashCode()`.

**Q2. Are Constructors inherited in Java?**
> **No!** Constructors are **not** inherited because they are special initializers belonging to their specific class name, not regular class members. However, a subclass constructor automatically calls its parent class constructor using **`super()`**.

**Q3. Can a Subclass access `private` variables or methods of its Superclass?**
> **No.** `private` members are strictly visible only inside the class where they are declared. A subclass can only interact with `private` superclass fields if the superclass provides `public` or `protected` getters/setters.

---
---

# 📌 Topic 38: `super()` Statement vs. `super` Keyword

## 1. Call to `super()` Statement
> **`super()` Statement:** A constructor-calling statement used inside a subclass constructor to invoke the **immediate parent class constructor**, loading and initializing parent class non-static members inside the subclass object.

### The 4 Characteristics of `super()` (From Notebook)
1. **Constructor-Only:** `super()` can **only** be written inside a **constructor body**.
2. **Must Be First Instruction:** `super(...)` **must be the very first line** inside a constructor.
3. **Mutually Exclusive with `this()`:** You **cannot** use both `super()` and `this()` inside the same constructor because both demand to be the first statement.
4. **Implicit vs. Explicit:**
   * If you do not write `super()` or `this()`, the **compiler automatically inserts `super();`** (no-arg) as the first line.
   * If the parent class has **only parameterized constructors** (no no-arg constructor), the programmer **must explicitly write `super(args...);`** in the child constructor, otherwise compilation fails!

### Complete Code Example: `Person` & `Student` Constructor Chaining (From Notebook)
```java
public class Person {
    String name;
    int age;

    public Person() {
        super(); // Calls Object()
    }

    public Person(String name, int age) {
        super();
        this.name = name;
        this.age = age;
    }
}

public class Student extends Person {
    int rollNo;
    String schoolName;
    char sec;

    public Student() {
        super(); // Calls Person()
    }

    public Student(String name, int age, int rollNo, String schoolName, char sec) {
        super(name, age); // Explicitly calls Person(String, int) to initialize parent fields!
        this.rollNo = rollNo;
        this.schoolName = schoolName;
        this.sec = sec;
    }
}

public class StudentDriver {
    public static void main(String[] args) {
        Student s1 = new Student("Sheela", 23, 123, "ABC", 'a');
        System.out.println(s1.name + " | " + s1.age + " | " + s1.rollNo + " | " + s1.schoolName + " | " + s1.sec);
    }
}
```

---

## 2. The `super` Keyword
> **`super` Keyword:** A predefined non-static reference variable used inside a **subclass non-static context** (non-static method or constructor) to directly access **parent class members** (`super.variable` or `super.method()`), especially when the child class defines a variable or overridden method with the **exact same name** (shadowing).

### Code Example: Resolving Variable Shadowing Across Inheritance (From Notebook)
```java
class A {
    int age = 20;
}

class B extends A {
    int age = 40; // Shadows parent class 'age'

    public void printAge() {
        System.out.println(age);       // Output: 40 (Subclass 'age')
        System.out.println(super.age); // Output: 20 (Superclass 'age' accessed via super)
    }

    public static void main(String[] args) {
        B obj = new B();
        obj.printAge();
    }
}
```

---

## 3. Master Comparison Tables (From Notebook)

### Table A: `super` Keyword vs. `super()` Statement

| Feature | `super` Keyword | `super()` Statement |
| :--- | :--- | :--- |
| **Definition** | Reference variable pointing to the immediate parent class instance context. | Constructor-calling statement used to invoke the immediate parent class constructor. |
| **What It Accesses** | Calls parent class **variables** (`super.x`) and **methods** (`super.m1()`). | Calls parent class **constructors only** (`super()` / `super(args)`). |
| **Position in Body** | Can be used **at any line** inside a subclass non-static method or constructor. | **Must be the first statement** inside a subclass constructor. |
| **If Omitted** | Nothing happens automatically (child members shadow parent members). | Compiler **automatically inserts `super();`** (no-arg call) as the first line. |

### Table B: `super()` Statement vs. `this()` Statement

| Feature | `super()` | `this()` |
| :--- | :--- | :--- |
| **Purpose** | Calls the **parent class** constructor. | Calls another constructor in the **same class**. |
| **Scope** | Refers to the **superclass**. | Refers to the **current class**. |
| **Usage** | Used inside a **subclass constructor** (requires Inheritance). | Used inside **any constructor of the same class** (no inheritance needed). |
| **Position** | **Must be the first statement** in the constructor. | **Must be the first statement** in the constructor. |
| **Parameters** | Can pass arguments to match a parent parameterized constructor. | Can pass arguments to match an overloaded constructor in the same class. |
| **Constructor Chaining** | Chains **upward** to the parent class constructor. | Chains **horizontally** to another constructor in the same class. |

---

## 🎯 Topic 38 — Mock Interview Q&A Bank

**Q1. Can we use the `super` keyword inside `main()` or any `static` method?**
> **No!** Just like `this`, `super` is a non-static reference tied to an object instance. Using `super` inside a `static` method throws a **Compile-Time Error** (`non-static variable super cannot be referenced from a static context`).

**Q2. What happens if `class A` defines `public A(int x)` (and no no-arg constructor), and `class B extends A` does not define any constructor?**
> Compilation fails with a **Compile-Time Error**! Because `B` has no constructor, the compiler inserts a default constructor `B() { super(); }`, which tries to call a no-arg `A()` constructor that does not exist in `class A`.

**Q3. Can we use `super.super.age` in Multilevel Inheritance (`C extends B extends A`) to reach grandparent `A`?**
> **No!** Java strictly forbids `super.super` (`<identifier> expected` Compile-Time Error) because bypassing an immediate parent class breaks encapsulation.

# 📌 Topic 39: Types of Inheritance & The Diamond Problem

## 1. The 5 Types of Inheritance in Java
*(Note: Every class in Java implicitly inherits `java.lang.Object` as its root superclass.)*

```mermaid
flowchart TD
    INH["Types of Inheritance"] --> SL["1. Single-Level<br/>(Supported via classes)"]
    INH --> ML["2. Multilevel<br/>(Supported via classes)"]
    INH --> HR["3. Hierarchical<br/>(Supported via classes)"]
    INH --> MP["4. Multiple<br/>(❌ Classes / ✅ Interfaces)"]
    INH --> HY["5. Hybrid<br/>(❌ Classes / ✅ Interfaces)"]
```

### 1. Single-Level Inheritance
* **One Superclass** and **One Subclass**.
```java
class A { }
class B extends A { }
```

### 2. Multilevel Inheritance
* A chain of inheritance where a subclass acts as a superclass for another subclass (`A` $
ightarrow$ `B` $
ightarrow$ `C` $
ightarrow$ `D`).
```java
class A { }
class B extends A { }
class C extends B { }
class D extends C { }
```

### 3. Hierarchical Inheritance
* **One Superclass** inherited by **two or more Subclasses** (`B extends A` and `C extends A`).
```java
class A { }
class B extends A { }
class C extends A { }
```

---

## 2. Multiple & Hybrid Inheritance — Why Classes Fail (The Diamond Problem)
* **Multiple Inheritance:** One subclass inheriting from **two or more immediate superclasses** at the same time.
* **Hybrid Inheritance:** Any combination of two or more types of inheritance (such as Hierarchical + Multiple).

```mermaid
flowchart TD
    subgraph DIAMOND ["The Diamond Problem (Multiple Inheritance via Classes)"]
        OBJ["Object / Root Class<br/>m1()"]
        P1["Parent Class A<br/>overrides m1()"]
        P2["Parent Class B<br/>overrides m1()"]
        CH["Child Class C extends A, B ❌<br/>Which m1() & which super() to call?"]
        OBJ --> P1
        OBJ --> P2
        P1 --> CH
        P2 --> CH
    end
```

### Why Java Does NOT Support Multiple / Hybrid Inheritance Using Classes
1. **The Diamond Problem (Method Ambiguity):** If both parent classes (`A` and `B`) define a method with the same signature (e.g., `m1()`), and child class `C` calls `m1()`, the compiler/JVM faces **ambiguity** over which parent's implementation to execute.
2. **Constructor Chaining Ambiguity:** When `super();` executes inside `C()`'s constructor, the JVM wouldn't know which immediate parent constructor (`A()` or `B()`) to invoke first.
3. **Java's Solution:** Java achieves **Multiple Inheritance** and **Hybrid Inheritance** cleanly using **Interfaces** (`class C implements InterfaceA, InterfaceB`) because interfaces do not have constructors and methods only provide specifications (or explicit `InterfaceName.super.method()` resolution for default methods).

---

## 🎯 Topic 39 — Mock Interview Q&A Bank

**Q1. If `class B extends A`, does `B` inherit directly from `Object` as well? Isn't that Multiple Inheritance?**
> **No!** When `class B extends A`, `class A` implicitly extends `Object`, making it **Multilevel Inheritance** (`Object` $
ightarrow$ `A` $
ightarrow$ `B`), NOT Multiple Inheritance. A class only inherits directly from `Object` when it does not explicitly `extend` any other class.

**Q2. Since Java 8 introduced `default` methods with bodies inside Interfaces, can the Diamond Problem happen with Interfaces now?**
> **Yes**, if a class implements two interfaces that both define the exact same `default` method signature. However, Java forces the implementing class to **explicitly override that method** and resolve the conflict using `InterfaceA.super.methodName();`, preventing any silent ambiguity.

---
---

# 📌 Topic 40: Non-Primitive Type Casting (Upcasting & Downcasting)

## 1. Core Concept & Requirement
> **Non-Primitive Type Casting (Derived / Object Casting):** The process of converting a reference variable from one non-primitive type into another non-primitive type.
> * **Mandatory Prerequisite:** Non-primitive type casting is possible **ONLY when there is an `IS-A` (Inheritance) relationship** between the two types! (Casting between unrelated classes causes a Compile-Time Error.)

```mermaid
flowchart TD
    NPTC["Non-Primitive Type Casting<br/>(Requires IS-A Relationship)"] --> UP["1. Upcasting<br/>(Child Reference -> Parent Reference)<br/>• Implicit & Explicit<br/>• Always Safe (No ClassCastException)"]
    NPTC --> DOWN["2. Downcasting<br/>(Parent Reference -> Child Reference)<br/>• Explicit ONLY via (ChildType)<br/>• Risk of ClassCastException at Runtime"]
```

---

## 2. Upcasting (Generalization)
> **Upcasting:** Storing the memory reference of a **Subclass (Child) object** inside a **Superclass (Parent) reference variable**.
> * **Ways to Achieve:** Can be done **Implicitly** (`Person p = s;` or `Person p = new Student();`) or **Explicitly** (`Person p = (Person) s;`).

### Crucial Rule of Upcasting (Member Visibility)
* **Once upcasted, you CANNOT access child-specific members** using the parent reference variable—only members declared in the **parent class** (and its superclasses like `Object`) are accessible!

### Code & Memory Trace (From Notebook)

#### Example 1: `Person` & `Student` Upcasting
```java
class Person {
    String name;
}

class Student extends Person {
    int id;
}

public class UpcastDemo {
    public static void main(String[] args) {
        Student s = new Student();          // s holds 0x1
        Person p = s;                       // Upcasting (Implicit): p also holds 0x1

        System.out.println(p.name);         // ✅ Accessible (member of Person)
        // System.out.println(p.id);        // ❌ CTE: cannot find symbol 'id' in Person!
    }
}
```

#### Example 2: Multilevel Upcasting (`Object` $
ightarrow$ `Animal` $
ightarrow$ `Dog` $
ightarrow$ `GermanShepherd`)
```java
public class Animal {
    int a = 100;
}

public class Dog extends Animal {
    int d = 200;
}

public class GermanShepherd extends Dog {
    int g = 300;
}

public class Test {
    public static void main(String[] args) {
        // 1. Subclass Reference (Full visibility)
        GermanShepherd g1 = new GermanShepherd();
        System.out.println(g1.toString());  // ✅ Object
        System.out.println(g1.a);           // ✅ Animal (100)
        System.out.println(g1.d);           // ✅ Dog (200)
        System.out.println(g1.g);           // ✅ GermanShepherd (300)

        // 2. Upcasted to Animal (Only Object & Animal members visible)
        Animal a1 = g1;
        System.out.println(a1.toString());  // ✅ Object
        System.out.println(a1.a);           // ✅ Animal (100)
        // System.out.println(a1.d);        // ❌ CTE
        // System.out.println(a1.g);        // ❌ CTE

        // 3. Upcasted to Object (Only Object members visible)
        Object o1 = new Dog();
        System.out.println(o1.toString());  // ✅ Object
        // System.out.println(o1.a);        // ❌ CTE
        // System.out.println(o1.d);        // ❌ CTE
        // System.out.println(o1.g);        // ❌ CTE
    }
}
```

### Purpose of Upcasting: Creating a Generalized Container (From Notebook)
Upcasting allows a **single parent-type reference variable** (or method parameter/array) to hold **any subclass object** dynamically!
```mermaid
flowchart LR
    M["Mini@123"] --> C["Cab c;<br/>(Generalized Container)"]
    S["Sedan@123"] --> C
    U["SUV@123"] --> C
```
*(For example, `Cab c;` in an Ola/Uber app can hold `new Mini()`, `new Sedan()`, or `new SUV()` depending on what the rider books!)*

---

## 3. Downcasting, `ClassCastException` & `instanceof` Operator

### A. What is Downcasting?
> **Downcasting:** Converting an upcasted **Parent reference variable** back into a **Child reference type** so we can regain access to child-specific members.
* **Mandatory Syntax:** Downcasting **cannot** be done implicitly by the compiler; it **must be performed explicitly** using the type cast operator:
  ```java
  A a1 = new B();       // Upcasting
  // System.out.println(a1.b); // ❌ CTE (child member hidden)

  B b1 = (B) a1;        // Explicit Downcasting
  System.out.println(b1.b);    // ✅ CTS & Executes!
  ```

### B. `ClassCastException` (Runtime Trap)
> **`ClassCastException`:** An unchecked runtime exception (`java.lang.ClassCastException`) thrown by the JVM when we try to downcast a reference to a subclass type, **but the actual Heap object does NOT contain an instance of that target subclass**.

```java
class A { }
class B extends A { }
class C extends B { }

public class CastTrap {
    public static void main(String[] args) {
        A a = new B();          // Heap object 0x1 contains ONLY [Object, A, B] — NO C!
        C c = (C) a;            // ✅ Compiles (CTS) because C IS-A A,
                                // ❌ THROWS ClassCastException at Runtime!
    }
}
```

### C. Avoiding `ClassCastException` with `instanceof` Operator
> **`instanceof` Operator:** A binary relational operator that checks at runtime whether an object reference points to an instance of a specified class/interface (or its subclasses), returning a `boolean` (`true` or `false`).

* **Syntax:** `object_reference instanceof ClassName`

```java
A a = new B();
System.out.println(a instanceof Object); // true
System.out.println(a instanceof A);      // true
System.out.println(a instanceof B);      // true
System.out.println(a instanceof C);      // false (Heap object does not have C!)

// Safe Downcasting Pattern:
if (a instanceof C) {
    C c = (C) a; // Safely skipped because condition is false!
}
```

---

## 🎯 Topic 40 — Mock Interview Q&A Bank

**Q1. If `A a = new B();`, does upcasting create a new object or modify the existing Heap object?**
> **Neither!** Upcasting only changes the **type of the reference variable** (`A`) in Stack memory. The physical object in Heap memory remains untouched as a `B` instance (`0x1`).

**Q2. Why does `C c = (C) a;` compile without errors when `A a = new B();`, yet crash at runtime?**
> At **compile time**, the compiler only checks the declared reference types (`A` and `C`)—since `C` is a subclass of `A`, downcasting `A` to `C` is legally possible. At **runtime**, the JVM inspects the actual Heap object (`new B()`) and throws `ClassCastException` when it sees `B` is not a `C`.

**Q3. What does `null instanceof Object` return?**
> It always returns **`false`** (never throws `NullPointerException`).

---
---

# 📌 Topic 41: Polymorphism, Method Overriding & Runtime Binding

## 1. Polymorphism Overview
> **Polymorphism:** Derived from two Greek words—**Poly** (*Many*) and **Morphs** (*Forms*). It is the ability of an entity (method or object) to exhibit **multiple behaviors** under the same name.

```mermaid
flowchart TD
    POLY["Polymorphism"] --> CTP["1. Compile-Time Polymorphism<br/>(Static / Early Binding)"]
    POLY --> RTP["2. Run-Time Polymorphism<br/>(Dynamic / Late Binding / Dynamic Method Dispatch)"]
    CTP --> CTP1["Achieved via: Method Overloading<br/>Resolved by: Compiler (javac)"]
    RTP --> RTP1["Achieved via: Inheritance + Upcasting + Method Overriding<br/>Resolved by: JVM at Runtime"]
```

---

## 2. Method Overriding & Rules
> **Method Overriding:** The process of inheriting a non-static method from a superclass and **providing a new implementation (body)** for it inside the subclass while keeping the method declaration the same.

### Rules to Achieve Method Overriding
1. **Inheritance (`IS-A`) is mandatory.**
2. **Same Declaration / Signature:** Method name, formal parameter list, and return type *(or covariant return type)* must match the parent method.
3. **Visibility Rule:** The access modifier of the overriding method (in the subclass) must have **equal or higher visibility** than the overridden method in the superclass:
   $$	ext{private (cannot override)} \quad | \quad 	ext{default} \le 	ext{protected} \le 	ext{public}$$
4. **Methods That CANNOT Be Overridden:**
   * `private` methods *(not inherited/visible to subclass)*
   * `static` methods *(bound to class at compile time; redefining them is Method Hiding, not Overriding)*
   * `final` methods *(explicitly locked against modification)*
   * Constructors *(not inherited)*

---

## 3. Compile-Time Binding (CTB) vs. Run-Time Binding (RTB) Trace (From Notebook)
When you invoke an overridden method on an **upcasted reference** (`Animal a1 = new Dog(); a1.sound();`):
1. **At Compile Time (`CTB`):** The compiler checks the reference type (`Animal`) to verify that `sound()` exists in `Animal` and provisionally binds the call to `Animal.sound()`.
2. **At Run Time (`RTB` / Dynamic Method Dispatch):** The JVM inspects the **actual object** created in Heap memory (`new Dog()`), overrides the compile-time link, and executes **`Dog`'s `sound()` method**!

```java
class Animal {
    public void sound() {
        System.out.println("Animal Sound");
    }
}

class Dog extends Animal {
    @Override
    public void sound() {
        System.out.println("Dog Sound");
    }
}

class Cat extends Animal {
    @Override
    public void sound() {
        System.out.println("Cat Sound");
    }
}

class PersianCat extends Cat {
    @Override
    public void sound() {
        System.out.println("Persian Cat Sound");
    }
}

public class Driver {
    public static void main(String[] args) {
        Animal a1 = new Dog();
        a1.sound(); // CTB -> Animal, RTB -> Dog  => Output: Dog Sound

        Animal a2 = new Cat();
        a2.sound(); // CTB -> Animal, RTB -> Cat  => Output: Cat Sound

        Animal a3 = new PersianCat();
        a3.sound(); // CTB -> Animal, RTB -> PersianCat => Output: Persian Cat Sound
    }
}
```

---

## 🎯 Topic 41 — Mock Interview Q&A Bank

**Q1. What are the 3 pillars/ingredients required to achieve Run-Time Polymorphism in Java?**
> **Inheritance (`IS-A`)** + **Upcasting** (`Parent ref = new Child();`) + **Method Overriding**.

**Q2. What happens if you try to override a `static` method in a subclass?**
> It is **Method Hiding**, NOT Method Overriding! Because `static` methods undergo **Compile-Time Binding** based on the **reference type** rather than the Heap object type, calling `a1.staticMethod()` on `Animal a1 = new Dog();` will still execute `Animal`'s static method!

**Q3. Why can't you reduce the visibility of an overridden method (e.g., changing `public void sound()` in `Animal` to `protected void sound()` in `Dog`)?**
> Because of Upcasting (`Animal a = new Dog();`). External code calling `a.sound()` expects `public` access as promised by `Animal`. Restricting it in `Dog` would violate the Liskov Substitution Principle and causes a Compile-Time Error.

---
---

# 📌 Topic 42: Access Modifiers Master Visibility Matrix

## 1. Visibility Scope Across All 4 Access Modifiers (From Notebook)

| Access Modifier | Inside Same Class | Outside Class (Same Package) | Outside Package (Subclass via Inheritance) | Outside Package (Non-Subclass) |
| :--- | :---: | :---: | :---: | :---: |
| **`private`** | ✅ | ❌ | ❌ | ❌ |
| **`default`** *(package-private)* | ✅ | ✅ | ❌ | ❌ |
| **`protected`** | ✅ | ✅ | ✅ *(via child object)* | ❌ |
| **`public`** | ✅ | ✅ | ✅ | ✅ |

### Summary Notes
* **`private`:** Highest restriction; used to achieve **Encapsulation / Data Hiding**. Accessible only within the same class (exposed outside via `public` getters/setters).
* **`default`:** Applied automatically when no modifier keyword is written; accessible anywhere within the **same package only**.
* **`protected`:** Accessible within the same package **and** inside subclasses in **other packages** (note: outside the package, a subclass can access a `protected` parent member *only through inheritance / subclass reference*, not through a plain parent reference).
* **`public`:** Lowest restriction; accessible globally across all classes and packages.

---
---

# 📌 Topic 43: The `java.lang.Object` Class & Its Core Methods

## 1. Overview of `Object` Class
* Defined in the **`java.lang`** package (automatically imported).
* It is the **supermost root parent class** of every predefined and user-defined class in Java.
* Contains **11 non-static methods** inherited by every Java object:
  1. `public String toString()`
  2. `public boolean equals(Object obj)`
  3. `public int hashCode()`
  4. `protected Object clone() throws CloneNotSupportedException`
  5. `protected void finalize() throws Throwable` *(deprecated in Java 9+)*
  6. `public final Class<?> getClass()`
  7. `public final void wait() throws InterruptedException`
  8. `public final void wait(long timeout) throws InterruptedException`
  9. `public final void wait(long timeout, int nanos) throws InterruptedException`
  10. `public final void notify()`
  11. `public final void notifyAll()`

---

## 2. Deep Dive: `toString()`, `equals()` & `hashCode()` (From Notebook)

### A. `toString()`
* **Default `Object` Implementation:** Returns a string in the format `ClassName@HexadecimalHashCode` (e.g., `Student@2f92e0f4`). *(Note: Java never exposes the raw physical RAM address—this hexadecimal value is derived from the object's hashCode.)*
* **Implicit Call:** Whenever you print a reference variable (`System.out.println(s1);`), Java implicitly calls `s1.toString()`.
* **Why Override `toString()`?** To return the **meaningful state (field values)** of the object instead of `ClassName@Hex`.

### B. `equals(Object obj)`
* **Default `Object` Implementation:** Uses `==` internally (`return (this == obj);`), comparing **object references (addresses)** rather than object contents!
* **Why Override `equals()`?** To compare **object state/properties** (e.g., checking whether two `Student` objects have the same `rollNo`, `name`, and `age`).

### C. `hashCode()`
* **Default `Object` Implementation:** Generates a unique 32-bit integer hash code for the object.
* **Why Override `hashCode()`?** According to the **Java `equals()`–`hashCode()` Contract**, if two objects are equal according to `equals()`, they **must** return the exact same `hashCode()` integer (essential for hash-based collections like `HashMap` and `HashSet`).

### Complete Overridden `Student` Implementation (From Notebook)
```java
import java.util.Objects;

public class Student {
    int rollNo;
    String name;
    int age;

    public Student(int rollNo, String name, int age) {
        super();
        this.rollNo = rollNo;
        this.name = name;
        this.age = age;
    }

    @Override
    public String toString() {
        return "Student [rollNo=" + rollNo + ", name=" + name + ", age=" + age + "]";
    }

    @Override
    public int hashCode() {
        return Objects.hash(age, name, rollNo);
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj)
            return true;
        if (obj == null)
            return false;
        if (getClass() != obj.getClass())
            return false;
        Student other = (Student) obj;
        return age == other.age && Objects.equals(name, other.name) && rollNo == other.rollNo;
    }
}
```

---

## 🎯 Topic 43 — Mock Interview Q&A Bank

**Q1. Why are `wait()`, `notify()`, `notifyAll()`, and `getClass()` declared `final` inside the `Object` class?**
> Because they are core JVM thread-synchronization and runtime-reflection primitives. Making them `final` prevents subclasses from overriding them and breaking JVM thread scheduling or type safety.

**Q2. What happens if you override `equals()` in a class without overriding `hashCode()`?**
> Two objects with identical data will return `true` for `s1.equals(s2)`, yet produce **different `hashCode()` integers**. If you store them in a `HashSet` or use them as keys in a `HashMap`, duplicate objects will be inserted and lookups will fail!

---
---

# 📌 Topic 44: `String`, `StringBuffer` & `StringBuilder`

## 1. Core Characteristics of Each Class

### 1. `String` (Immutable)
* **Immutable Nature:** Once a `String` object is created in memory, its character content **cannot be modified**. Any operation like `.concat()` or `+` creates a **brand-new `String` object** in memory.
* **Memory Storage:** String literals (`String s = "Java";`) are stored in a special area inside Heap called the **String Constant Pool (SCP)** to avoid duplicate objects and save memory. Objects created with `new String("Java")` are allocated in the normal Heap area (plus SCP if the literal isn't already pooled).
* **Thread Safety:** Because it cannot be modified after creation, `String` is **inherently thread-safe**.
* **Best Use Case:** Storing fixed text, keys, or constants that rarely change.

### 2. `StringBuffer` (Mutable & Thread-Safe)
* **Mutable Nature:** Allows modifying the character sequence **in-place** (`append()`, `insert()`, `delete()`, `reverse()`) without creating extra objects.
* **Thread Safety:** All its methods are **`synchronized`**, meaning multiple threads cannot modify the same `StringBuffer` simultaneously (thread-safe).
* **Performance & Storage:** Stored in standard **Heap memory** with a default initial capacity of **16 characters**. Due to synchronization locking overhead, it is **slower than `StringBuilder`**.
* **Best Use Case:** Heavy string manipulation in **multi-threaded** environments.

### 3. `StringBuilder` (Mutable & High-Performance)
* **Mutable Nature:** Like `StringBuffer`, modifies characters directly in Heap memory without creating new objects.
* **No Thread Safety:** Methods are **not synchronized**, making it unsafe for concurrent multi-threaded access.
* **Performance & Storage:** Stored in standard **Heap memory** (initial capacity: **16 characters**). Without synchronization overhead, it is the **fastest option** for string manipulation.
* **Best Use Case:** Heavy string manipulation (loops, dynamic SQL/JSON building) in **single-threaded** environments.

---

## 2. Master Comparison Table (From Notebook)

| Feature | `String` | `StringBuffer` | `StringBuilder` |
| :--- | :--- | :--- | :--- |
| **Mutability** | **Immutable** | **Mutable** | **Mutable** |
| **Thread Safety** | **Thread-safe** *(inherently)* | **Thread-safe** | **Not thread-safe** |
| **Synchronization** | Not applicable | **Synchronized** | **Not synchronized** |
| **Performance** | **Slowest** for frequent modifications | **Moderate** *(slower than `StringBuilder`)* | **Fastest** for modifications |
| **Memory Storage** | **String Constant Pool (SCP)** / Heap | **Heap** *(default capacity: 16)* | **Heap** *(default capacity: 16)* |
| **Introduced In** | **Java 1.0** | **Java 1.0** | **Java 1.5 (Java 5)** |

---

## 🎯 Topic 44 — Mock Interview Q&A Bank

**Q1. Why did Java designers make `String` immutable?**
> 1. **String Constant Pool (SCP) Caching:** Multiple variables can safely share the exact same `"Java"` literal in SCP without one variable unexpectedly corrupting the text for others.
> 2. **Security:** Strings hold sensitive data like database URLs, usernames, passwords, and file paths—immutability prevents malicious tampering after validation.
> 3. **HashCode Caching:** Because a `String`'s content never changes, its `hashCode()` is cached once, making `String` the fastest and safest key for `HashMap` and `HashSet`.
> 4. **Thread Safety:** Immutable objects can be shared across multiple threads with zero synchronization overhead.

**Q2. How many objects are created when you execute `String s = new String("Hello");` (assuming `"Hello"` is not yet in SCP)?**
> **Two objects** are created:
> 1. One `"Hello"` literal object in the **String Constant Pool (SCP)** (for future reuse).
> 2. One separate `"Hello"` object in the **regular Heap area** (pointed to by `s`).

**Q3. Why are `StringBuffer` and `StringBuilder` not available in the String Constant Pool?**
> Because the SCP relies on object sharing—if two variables pointed to the same mutable `StringBuffer` in SCP and one appended text, the other variable's value would silently corrupt! Hence, `StringBuffer` and `StringBuilder` always reside in standard **Heap memory**.

# 📌 Topic 45: Exception Handling — Hierarchy, Keywords & Custom Exceptions

## 1. Core Concept & Exception vs. Error
> **Exception:** An unwanted or unexpected condition that occurs during program execution (at runtime) and disturbs the normal flow of execution.
> * Once an exception occurs, the **remaining statements in the program do not execute**, resulting in abnormal termination unless handled.
> * **Exception Handling:** Does *not* eliminate the root cause of an exception—it provides an **alternate execution path** so the application terminates gracefully and continues running normally.

### Exception vs. Error Comparison

| Feature | `Exception` (`java.lang.Exception`) | `Error` (`java.lang.Error`) |
| :--- | :--- | :--- |
| **Root Cause** | Caused by **application code / logic issues** (e.g., `/ by zero`, `null` access) | Caused by **lack of JVM / system resources** (e.g., RAM exhausted, infinite recursion) |
| **Recoverability** | **Recoverable** using `try-catch` blocks | **Irrecoverable** — cannot be handled by programmer code |
| **Classification** | Divided into **Checked** and **Unchecked** exceptions | Always **Unchecked** (no sub-classification) |
| **Examples** | `ArithmeticException`, `NullPointerException`, `IOException`, `SQLException` | `StackOverflowError`, `OutOfMemoryError`, `VirtualMachineError` |

---

## 2. Exception Hierarchy & Checked vs. Unchecked Exceptions

> * `java.lang.Object` is the root superclass of `java.lang.Throwable`.
> * `Throwable` has two direct subclasses: **`Exception`** and **`Error`**.
> * All exception classes belong to the **`java.lang`** package (unless defined in specific packages like `java.io.IOException` or `java.sql.SQLException`).

```mermaid
flowchart TD
    OBJ["java.lang.Object"] --> THR["java.lang.Throwable"]
    THR --> EX["java.lang.Exception"]
    THR --> ER["java.lang.Error (Irrecoverable)"]

    EX --> IO["IOException (Checked)"]
    EX --> SQL["SQLException (Checked)"]
    EX --> CNF["ClassNotFoundException (Checked)"]
    EX --> INT["InterruptedException (Checked)"]
    EX --> RE["RuntimeException (Unchecked)"]

    RE --> AE["ArithmeticException"]
    RE --> NPE["NullPointerException"]
    RE --> NFE["NumberFormatException"]
    RE --> CCE["ClassCastException"]
    RE --> IOOB["IndexOutOfBoundsException"]
    IOOB --> AIOOB["ArrayIndexOutOfBoundsException"]
    IOOB --> SIOOB["StringIndexOutOfBoundsException"]

    ER --> SOE["StackOverflowError"]
    ER --> OOME["OutOfMemoryError"]
    ER --> VME["VirtualMachineError"]
```

### Checked vs. Unchecked Exceptions

| Feature | 1. Checked Exceptions (Compile-Time) | 2. Unchecked Exceptions (Run-Time) |
| :--- | :--- | :--- |
| **Hierarchy Rule** | Direct subclasses of `Exception` **(excluding `RuntimeException` and its children)** | `RuntimeException` and **all its subclasses** |
| **Compiler Check** | **Checked by `javac` at compile time** — code will **not compile** unless caught (`try-catch`) or declared (`throws`) | **Not checked at compile time** — code compiles cleanly; occurs only at runtime |
| **Runtime Reality** | *Note:* All exceptions actually occur at **runtime only**; "compile-time" means the compiler forces you to prepare for them | Occurs during program execution due to logical/input mistakes |
| **Examples** | `IOException`, `SQLException`, `ClassNotFoundException`, `InterruptedException`, `FileNotFoundException` | `ArithmeticException`, `NullPointerException`, `ArrayIndexOutOfBoundsException`, `ClassCastException`, `NumberFormatException` |

---

## 3. What Happens Internationally When an Exception Occurs? (JVM Propagation)
When a risky statement (like `c = 10 / 0;`) executes inside `div()`:
1. The executing method creates an **Exception Object** containing **3 details**:
   * **Name:** `java.lang.ArithmeticException`
   * **Description:** `/ by zero`
   * **Location (Stack Trace):** `at Sample.div(Sample.java:6)`
2. It hands this object to the **JVM**, which searches for a matching `try-catch` handler inside `div()`.
3. If none exists, the JVM terminates `div()` abnormally and propagates the exception up the call stack to the caller (`main()`).
4. If `main()` also lacks a handler, the JVM passes the object to the **Default Exception Handler**, which calls `printStackTrace()` and crashes the thread.

---

## 4. The 5 Exception Handling Keywords (`try`, `catch`, `finally`, `throw`, `throws`)

### A. `try`, `catch` & `finally` Blocks
* **`try { ... }`:** Encloses only the **risky statements** that may throw an exception. Once an exception occurs at a line inside `try`, **the remaining lines inside `try` are skipped** immediately.
* **`catch (ExceptionType e) { ... }`:** Catches the thrown exception object and provides an **alternate recovery solution**.
  * *Multi-Catch Order Rule:* When chaining multiple `catch` blocks for a single `try`, order them from **Most Specific (Child) $
ightarrow$ Most General (Parent)** (e.g., `ArithmeticException` before `Exception`), otherwise compilation fails (`exception has already been caught`).
* **`finally { ... }`:** Contains critical cleanup code (closing database connections, file streams, `Scanner`) that **always executes**—whether an exception occurs or not, and whether it is caught or not *(except if `System.exit(0)` is called or the JVM crashes)*.

```java
public class TryCatchFinallyDemo {
    public static void main(String[] args) {
        int a = 10, b = 0;
        int[] arr = new int[3];

        try {
            System.out.println("Try starts");
            arr[3] = 55;          // Throws ArrayIndexOutOfBoundsException
            int c = a / b;        // Skipped!
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Caught Array Index Error: " + e.getMessage());
        } catch (ArithmeticException e) {
            System.out.println("Caught Math Error: " + e.getMessage());
        } catch (Exception e) {     // General fallback handler (Upcasting)
            System.out.println("Caught General Exception: " + e);
        } finally {
            System.out.println("Finally block: Cleanup always executes!");
        }
        System.out.println("Main ends normally");
    }
}
```

#### Valid vs. Invalid Block Combinations

| Valid Combinations | Invalid Combinations (Compile-Time Error) |
| :--- | :--- |
| ✅ `try { } catch { }` | ❌ `try { }` alone *(must have `catch` or `finally`)* |
| ✅ `try { } catch { } finally { }` | ❌ `catch { }` or `finally { }` without `try` |
| ✅ `try { } finally { }` | ❌ Writing any statement *between* `try` and `catch`, or `catch` and `finally` |
| ✅ `try { } catch (Child) { } catch (Parent) { } finally { }` | ❌ Multiple `finally` blocks for a single `try` |

---

### B. `throw` vs. `throws` Comparison

| Feature | `throw` Keyword | `throws` Keyword |
| :--- | :--- | :--- |
| **Purpose** | Used to **explicitly create and throw** an exception object manually | Used to **declare / report** potential exceptions to the caller method (Exception Propagation) |
| **Where Used** | Inside a **method or block body** | In the **method signature / declaration header** |
| **Syntax** | `throw new ArithmeticException("Invalid");` | `public void read() throws IOException, SQLException` |
| **Primary Use Case** | Throwing **User-Defined (Custom) Exceptions** or validation errors | Propagating **Checked Exceptions** up the call stack |
| **Count Limit** | Can throw **only ONE** exception object at a time | Can declare **multiple** exception classes separated by commas |
| **Reachability Rule** | Statements immediately after `throw` inside the same block cause **Unreachable Statement CTE** | Does not interrupt method flow on its own |

---

## 5. User-Defined (Custom) Exceptions
When predefined exceptions do not represent domain-specific business rules (e.g., `InsufficientBalanceException`, `NotEligibleException`), we create a custom exception:
1. Create a class extending **`RuntimeException`** *(for an Unchecked custom exception — preferred)* or **`Exception`** *(for a Checked custom exception)*.
2. Define a parameterized constructor accepting `String msg` and pass it to `super(msg)`.
3. Instantiate and throw it using `throw new CustomException("message");`.

```java
class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(String msg) {
        super(msg); // Stores message in Throwable so e.getMessage() & printStackTrace() display it
    }
}

public class BankAccount {
    public static void withdraw(double balance, double amount) {
        if (amount > balance) {
            throw new InsufficientBalanceException("Withdrawal exceeds available balance!");
        }
        System.out.println("Collect cash: " + amount);
    }

    public static void main(String[] args) {
        withdraw(5000.0, 8000.0);
    }
}
```

---

## 🎯 Topic 45 — Mock Interview Q&A Bank

**Q1. What is the difference between `final`, `finally`, and `finalize()`?**
> * **`final`:** A non-access modifier used to create constants (`final int x = 10`), prevent method overriding (`final void m1()`), and prevent inheritance (`final class A`).
> * **`finally`:** A block used with `try-catch` to execute mandatory cleanup code regardless of whether an exception occurs.
> * **`finalize()`:** A `protected` method in `java.lang.Object` invoked by the Garbage Collector right before destroying an unreachable object *(deprecated in Java 9+)*.

**Q2. If `try` contains `return 10;` and `finally` contains `return 20;`, what does the method return?**
> It returns **`20`**! Because `finally` always executes before the method exits, a `return` inside `finally` overrides any pending `return` value from `try` or `catch` *(though returning from `finally` is bad practice because it also swallows exceptions)*.

**Q3. Why is `Throwable` the superclass of both `Exception` and `Error` instead of `Exception` extending `Error`?**
> Because both `Exception` and `Error` share the ability to be thrown and caught by the JVM's exception mechanism (`printStackTrace()`, `getMessage()`), so `Throwable` defines that common behavior while separating recoverable code issues (`Exception`) from irrecoverable JVM crashes (`Error`).

---
---

# 📌 Topic 46: Wrapper Classes, Autoboxing & Unboxing

## 1. Core Concept & Need for Wrapper Classes
> **Wrapper Class:** A predefined `final` class in the **`java.lang`** package that wraps a **primitive data type** inside an **Object** so primitives can be used in object-only contexts.

### Why Java Needs Wrapper Classes
1. **Collections & Generics:** `ArrayList<int>` causes a Compile-Time Error; collections only store objects (`ArrayList<Integer>`).
2. **`null` Representation:** Primitives cannot hold `null`, whereas wrapper references can (`Integer score = null;`).
3. **Utility & Parsing Methods:** Built-in static helpers like `Integer.parseInt("123")` and `Character.isDigit('5')`.
4. **Synchronization & Serialization:** Multithreading locks and object streams operate strictly on objects.

---

## 2. All 8 Primitive Types & Their Wrapper Classes

| Primitive Type | Wrapper Class | Superclass | Primitive Default | Wrapper Default |
| :--- | :--- | :--- | :---: | :---: |
| `byte` | `Byte` | `Number` | `0` | `null` |
| `short` | `Short` | `Number` | `0` | `null` |
| `int` | `Integer` | `Number` | `0` | `null` |
| `long` | `Long` | `Number` | `0L` | `null` |
| `float` | `Float` | `Number` | `0.0f` | `null` |
| `double` | `Double` | `Number` | `0.0d` | `null` |
| `char` | `Character` | `Object` | `' '` | `null` |
| `boolean` | `Boolean` | `Object` | `false` | `null` |

*(Note: All 8 wrapper classes are **`final`** and override **`toString()`**, **`equals()`**, and **`hashCode()`** to compare/display actual values rather than memory references.)*

---

## 3. Boxing, Unboxing, Autoboxing & Auto-Unboxing (Java 5+)

```mermaid
flowchart LR
    PRIM["Primitive Value (Stack)<br/>int num = 42"] -- "1. Boxing: Integer.valueOf(num)<br/>2. Autoboxing: Integer obj = num;" --> WRAP["Wrapper Object (Heap)<br/>Integer obj = 42"]
    WRAP -- "1. Unboxing: obj.intValue()<br/>2. Auto-Unboxing: int x = obj;" --> PRIM
```

### Code Example: Explicit vs. Automatic Conversions & `parseXxx()`
```java
public class WrapperCompleteDemo {
    public static void main(String[] args) {
        // 1. Explicit Boxing & Unboxing (Pre-Java 5 style)
        int a = 300;
        Integer boxedExplicit = Integer.valueOf(a);
        int unboxedExplicit = boxedExplicit.intValue();

        // 2. Autoboxing & Auto-Unboxing (Java 5+ automatic)
        Integer autoBoxed = 100;   // Compiler executes: Integer.valueOf(100)
        int autoUnboxed = autoBoxed; // Compiler executes: autoBoxed.intValue()

        // 3. Parsing Strings into Primitives using parseXxx()
        String s1 = "123";
        String s2 = "223.33";
        int num1 = Integer.parseInt(s1);
        double num2 = Double.parseDouble(s2);

        System.out.println("String Concat : " + (s1 + s2));     // 123223.33
        System.out.println("Numeric Sum   : " + (num1 + num2)); // 346.33
    }
}
```
*(Note: Passing a non-numeric string like `"abc"` to `Integer.parseInt("abc")` throws **`NumberFormatException`** at runtime.)*

---

## 4. Crucial Wrapper Class Interview Traps

### Trap 1: `NullPointerException` During Auto-Unboxing
```java
Integer count = null;
int value = count; // ❌ Compiler calls count.intValue() on null -> Throws NullPointerException!
```

### Trap 2: Integer Cache Pool (`-128` to `127`) with `==` vs. `.equals()`
* Java caches `Integer` objects in the range **`-128` to `127`** (same for `Byte`, `Short`, `Long`, and `Character` `0`–`127`).
* Within `-128` to `127`, `==` returns `true` because both variables point to the same cached object; outside that range, `==` returns `false`!
```java
Integer a = 100, b = 100;
System.out.println(a == b);      // true (Same cached object in Integer Pool)

Integer x = 200, y = 200;
System.out.println(x == y);      // false (Two distinct objects on Heap)
System.out.println(x.equals(y)); // ✅ true (Always use .equals() for wrapper values!)
```

---

## 🎯 Topic 46 — Mock Interview Q&A Bank

**Q1. What is the difference between `Integer.parseInt(String s)` and `Integer.valueOf(String s)`?**
> * `Integer.parseInt("123")` returns a **primitive `int`**.
> * `Integer.valueOf("123")` returns a **Wrapper `Integer` object** (and leverages the `-128` to `127` cache pool if the value falls inside that range).

**Q2. Why are all Wrapper classes declared `final` in Java?**
> To guarantee **immutability** and prevent subclasses from altering how primitive values are stored, compared (`equals()`/`hashCode()`), or cached in internal pools.

**Q3. What happens if you call `Boolean.parseBoolean("true")` vs. `Boolean.parseBoolean("yes")`?**
> Unlike numeric `parseInt()` which throws `NumberFormatException` on invalid strings, `Boolean.parseBoolean()` **never throws an exception**—it returns `true` only if the string equals `"true"` (case-insensitive, e.g., `"TRUE"`), and returns **`false`** for any other string (`"yes"`, `"1"`, `null`, etc.).

# 📌 Topic 47: Generics in Java (`<T>`)

## 1. Why Do We Need Generics? (The Type-Safety Problem)
Before **Java 5 (JDK 1.5)**, Collections stored everything as `java.lang.Object`:
1. **No Compile-Time Type Safety:** You could accidentally add a `String` into an `ArrayList` meant only for `Integer`s—the compiler wouldn't complain, and your app would crash later at runtime.
2. **Manual Downcasting Required:** Every time you retrieved an element (`list.get(0)`), you had to explicitly downcast `(String)` or `(Integer)`, risking a **`ClassCastException`** at runtime.

> **Generics (`<T>`):** Introduced in **Java 5**, Generics allow classes, interfaces, and methods to operate on **parameterized data types**, providing **Compile-Time Type Safety** and **eliminating manual downcasting**.

### Without Generics vs. With Generics

| Aspect | Without Generics (Raw Type) | With Generics (`<T>`) |
| :--- | :--- | :--- |
| **Syntax** | `ArrayList list = new ArrayList();` | `ArrayList<String> list = new ArrayList<>();` |
| **Type Safety** | **Not type-safe** (accepts any heterogeneous object) | **100% Compile-Time Type-Safe** |
| **Error Detection** | Crashes at **Runtime** (`ClassCastException`) | Caught immediately at **Compile Time** (CTE) |
| **Type Casting** | **Mandatory manual downcasting** upon retrieval | **No explicit downcasting needed** |
| **Supported Types** | `Object` references | **Non-primitive (Reference/Wrapper) types ONLY** (`int` $
ightarrow$ ❌ CTE) |

---

## 2. Standard Type Parameter Naming Conventions
* **`<T>`** — Type *(e.g., `class Box<T>`)*
* **`<E>`** — Element *(used in Collections, e.g., `interface List<E>`)*
* **`<K>`** — Key *(used in Maps, e.g., `interface Map<K, V>`)*
* **`<V>`** — Value *(used in Maps)*
* **`<N>`** — Number

---

## 3. Generic Class, Generic Method & Wildcards (`?`)

### A. Generic Class & Generic Method Example
```java
// 1. Generic Class
class Container<T> {
    private T item;

    public void setItem(T item) {
        this.item = item;
    }

    public T getItem() {
        return item;
    }

    // 2. Generic Method (declares <E> before return type)
    public static <E> void printArray(E[] elements) {
        for (E element : elements) {
            System.out.print(element + " ");
        }
        System.out.println();
    }
}

public class GenericsDemo {
    public static void main(String[] args) {
        Container<String> strBox = new Container<>();
        strBox.setItem("Core Java");
        // strBox.setItem(100); // ❌ Compile-Time Error! Type-safe!
        String text = strBox.getItem(); // ✅ No downcasting required!

        Integer[] nums = {10, 20, 30};
        String[] langs = {"Java", "SQL", "Spring"};
        Container.printArray(nums);
        Container.printArray(langs);
    }
}
```

### B. Bounded Type Parameters & Wildcards (`?`)
1. **Bounded Type (`<T extends Number>`):** Restricts `T` to `Number` or its subclasses (`Integer`, `Double`, `Float`). `Container<String>` will fail to compile!
2. **Unbounded Wildcard (`List<?>`):** Accepts a `List` of **any** unknown type (read-only as `Object`).
3. **Upper-Bounded Wildcard (`List<? extends Number>`):** Accepts `List<Integer>`, `List<Double>`, etc. *(Producer — best for **reading** `Number`s)*.
4. **Lower-Bounded Wildcard (`List<? super Integer>`):** Accepts `List<Integer>`, `List<Number>`, `List<Object>` *(Consumer — best for **adding** `Integer`s)*.

---

## 🎯 Topic 47 — Mock Interview Q&A Bank

**Q1. Why don't Generics support primitive types like `ArrayList<int>`?**
> Because Java Generics work via **Type Erasure**—at compile time, the compiler strips away generic type parameters (`<T>`) and replaces them with **`java.lang.Object`** (or the upper bound) in bytecode so old pre-Java 5 JVMs stay compatible. Since primitives (`int`, `double`) do not extend `Object`, you must use Wrapper classes (`Integer`, `Double`).

**Q2. Even though `String` is a subclass of `Object`, is `ArrayList<String>` a subtype of `ArrayList<Object>`?**
> **No!** Generics are **invariant**. If `ArrayList<Object> list = new ArrayList<String>();` were allowed, you could execute `list.add(100);` and corrupt a `String` list with an `Integer`! Use `ArrayList<? extends Object>` (or `ArrayList<?>`) instead.

---
---

# 📌 Topic 48: `Iterable`, `Iterator` & `ListIterator` (Cursors)

## 1. How `Iterable` & `Iterator` Work Together
> **`java.lang.Iterable<T>`:** The super-interface of `Collection`. Any class implementing `Iterable` can be traversed using the **Enhanced `for-each` loop** (`for (T item : collection)`).
> **`java.util.Iterator<E>`:** A **universal unidirectional cursor** used to traverse elements of **any** `Collection` (`List`, `Set`, `Queue`) one by one in the **forward direction** without needing indexes.

```mermaid
flowchart LR
    ITB["Iterable&lt;T&gt; (java.lang)<br/>• Iterator&lt;T&gt; iterator()"] -- "Extended By" --> COL["Collection&lt;E&gt; (java.util)"]
    COL -- "Implemented By" --> LIST["List / Set / Queue"]
    LIST -- "Returns Cursor" --> ITR["Iterator&lt;E&gt; (java.util)<br/>• boolean hasNext()<br/>• E next()<br/>• void remove()"]
```

### How the Enhanced `for-each` Loop Works Behind the Scenes
When you write:
```java
for (String s : list) {
    System.out.println(s);
}
```
The Java compiler automatically translates it into an **`Iterator` loop**:
```java
Iterator<String> itr = list.iterator();
while (itr.hasNext()) {
    String s = itr.next();
    System.out.println(s);
}
```

---

## 2. `Iterator` vs. `ListIterator` (Cursors Comparison)

| Feature | `Iterator` | `ListIterator` |
| :--- | :--- | :--- |
| **Package** | `java.util` | `java.util` (Sub-interface of `Iterator`) |
| **Applicable To** | **All `Collection` classes** (`List`, `Set`, `Queue`) | **`List` implementations ONLY** (`ArrayList`, `LinkedList`, `Vector`, `Stack`) |
| **Traversal Direction** | **Unidirectional** (Forward only) | **Bidirectional** (Forward AND Backward) |
| **Available Methods** | 1. `boolean hasNext()`<br/>2. `E next()`<br/>3. `void remove()` | 1. `hasNext()`, `next()`, `remove()`<br/>2. `boolean hasPrevious()`, `E previous()`<br/>3. `void set(E e)` *(replace)*, `void add(E e)` *(insert)*<br/>4. `int nextIndex()`, `int previousIndex()` |
| **Modification Operations** | **Read + Remove** only | **Read + Remove + Replace (`set`) + Add (`add`)** |

### Code Example: Forward & Backward Traversal with `ListIterator`
```java
import java.util.*;

public class CursorDemo {
    public static void main(String[] args) {
        ArrayList<String> subjects = new ArrayList<>(Arrays.asList("Java", "SQL", "Spring", "React"));

        // 1. Iterator (Forward only + safe removal)
        Iterator<String> itr = subjects.iterator();
        while (itr.hasNext()) {
            String sub = itr.next();
            if (sub.equals("SQL")) {
                itr.remove(); // ✅ Safe removal during iteration!
            }
        }

        // 2. ListIterator (Forward & Backward)
        ListIterator<String> listItr = subjects.listIterator();
        System.out.println("Forward:");
        while (listItr.hasNext()) {
            System.out.println(listItr.next());
        }

        System.out.println("Backward:");
        while (listItr.hasPrevious()) {
            System.out.println(listItr.previous());
        }
    }
}
```

---

## 🎯 Topic 48 — Mock Interview Q&A Bank

**Q1. What is `ConcurrentModificationException` (Fail-Fast Iterator), and how do you avoid it?**
> Standard iterators (`ArrayList`, `HashSet`, `HashMap`) are **Fail-Fast**: they maintain an internal modification counter (`modCount`). If you modify the collection directly using `list.remove("SQL")` or `list.add("HTML")` *while* iterating with a `for-each` loop or `Iterator`, the JVM immediately throws **`ConcurrentModificationException`**.
> * **Fix:** Always call **`itr.remove()`** on the iterator itself (or use `CopyOnWriteArrayList` / `ConcurrentHashMap`).

**Q2. What is the difference between Fail-Fast and Fail-Safe Iterators?**
> * **Fail-Fast (`ArrayList`, `HashMap`, `HashSet`):** Operates directly on the original collection and throws `ConcurrentModificationException` if structurally modified during iteration.
> * **Fail-Safe (`CopyOnWriteArrayList`, `ConcurrentHashMap`):** Operates on a **cloned copy/snapshot** of the collection, so it never throws `ConcurrentModificationException` (though it may not reflect brand-new updates made mid-iteration).

**Q3. What happens if you call `itr.next()` when `itr.hasNext()` is `false`?**
> It throws **`java.util.NoSuchElementException`** at runtime.

---
---

# 📌 Topic 49: `Comparable` vs. `Comparator` (Sorting Custom Objects)

## 1. Why Do We Need `Comparable` and `Comparator`?
`Collections.sort(list)` and `TreeSet` know how to sort `Integer` or `String` automatically, because those classes already define natural order. However, if you have a custom `Student` or `Employee` object with multiple fields (`id`, `name`, `salary`), Java doesn't know *which field* to sort by—so it throws a Compile-Time Error (for `Collections.sort`) or `ClassCastException` (for `TreeSet`) unless you implement **`Comparable`** or **`Comparator`**.

---

## 2. Master Comparison Table: `Comparable` vs. `Comparator`

| Feature | `Comparable<T>` | `Comparator<T>` |
| :--- | :--- | :--- |
| **Package** | `java.lang` *(no import needed)* | `java.util` *(must import)* |
| **Purpose** | Defines **Default / Natural Sorting Order** | Defines **Custom / Multiple Sorting Orders** |
| **Class Modification** | **Modifies the original entity class** (`class Student implements Comparable<Student>`) | **Does NOT modify the original class** (written in separate classes or Lambda expressions) |
| **Abstract Method** | `public int compareTo(T o)` *(1 parameter: compares `this` vs. `o`)* | `public int compare(T o1, T o2)` *(2 parameters: compares `o1` vs. `o2`)* |
| **Sorting Sequences** | **Single sorting sequence only** (e.g., only by `id`) | **Multiple sorting sequences** (sort by `id`, `name`, `salary`, etc.) |
| **Invocation** | `Collections.sort(list);` or `new TreeSet<>(list);` | `Collections.sort(list, comparator);` or `new TreeSet<>(comparator);` |

### How Return Values (`-ve`, `0`, `+ve`) Control Sorting Order
In both `compareTo(o)` and `compare(o1, o2)`:
* **Returns Positive (`> 0`):** First object comes **AFTER** second object (swaps them in ascending sort).
* **Returns Negative (`< 0`):** First object comes **BEFORE** second object (keeps order).
* **Returns Zero (`0`):** Both objects are considered **equal** *(Crucial: `TreeSet` treats `0` as a duplicate and will NOT add the second element!)*.

---

## 3. Complete Code Example: Sorting `Employee` Using Both

```java
import java.util.*;

// 1. Natural Sorting via Comparable (Default: Sort by ID ascending)
class Employee implements Comparable<Employee> {
    int id;
    String name;
    double salary;

    public Employee(int id, String name, double salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    @Override
    public int compareTo(Employee other) {
        return Integer.compare(this.id, other.id); // Ascending by ID
    }

    @Override
    public String toString() {
        return id + " - " + name + " ($" + salary + ")";
    }
}

// 2. Custom Sorting via Comparator (Sort by Name alphabetically)
class NameComparator implements Comparator<Employee> {
    @Override
    public int compare(Employee e1, Employee e2) {
        return e1.name.compareTo(e2.name);
    }
}

public class SortingDemo {
    public static void main(String[] args) {
        List<Employee> staff = new ArrayList<>();
        staff.add(new Employee(103, "Rohan", 55000));
        staff.add(new Employee(101, "Ananya", 75000));
        staff.add(new Employee(102, "Vikram", 62000));

        // A. Natural Sorting (uses Comparable.compareTo -> by ID)
        Collections.sort(staff);
        System.out.println("By ID (Comparable): " + staff);

        // B. Custom Sorting (uses NameComparator -> by Name)
        Collections.sort(staff, new NameComparator());
        System.out.println("By Name (Comparator): " + staff);

        // C. Java 8+ Lambda Comparator (Sort by Salary Descending)
        Collections.sort(staff, (e1, e2) -> Double.compare(e2.salary, e1.salary));
        System.out.println("By Salary Desc (Lambda): " + staff);
    }
}
```

---

## 🎯 Topic 49 — Mock Interview Q&A Bank

**Q1. Why is `Integer.compare(this.id, other.id)` safer than `return this.id - other.id;` inside `compareTo()`?**
> Subtracting two large integers with opposite signs (e.g., `Integer.MAX_VALUE - (-10)`) causes **integer overflow**, wrapping around to a negative number and producing completely wrong sorting results! `Integer.compare(a, b)` safely avoids overflow.

**Q2. If a class implements `Comparable` (sorting by `id`), and you pass a `Comparator` (sorting by `name`) to `Collections.sort(list, nameComp)`, which one wins?**
> The **`Comparator` always overrides `Comparable`**, so the list will be sorted by `name`.

---
---

# 📌 Topic 50: Complete Java Collections Framework (`List`, `Set`, `Queue`, `Map`)

## 1. Arrays vs. Collections Comparison

| Feature | Arrays (`int[]`, `Object[]`) | Collections (`ArrayList`, `HashSet`, etc.) |
| :--- | :--- | :--- |
| **Size** | **Fixed size** at creation (cannot grow or shrink) | **Dynamic / Growable size** automatically at runtime |
| **Data Type** | Stores **Homogeneous** data only | Stores **Heterogeneous** data (or type-safe via Generics `<T>`) |
| **Primitives vs. Objects** | Supports **both** primitives and objects | Supports **Objects ONLY** (requires Wrapper classes) |
| **Built-in Methods** | No ready-made methods for sorting, searching, or deleting | Rich predefined API (`add`, `remove`, `contains`, `sort`, `size`) |
| **Memory vs. Speed** | Faster raw access, but wastes memory if size is overestimated | Uses dynamic memory efficiently with slight object overhead |

---

## 2. Complete Collections & Map Hierarchy Diagram

> All interfaces and classes of the Collections Framework reside in the **`java.util`** package.
> *(Note: `Map` is part of the Collections Framework conceptually, but it does **NOT** extend the `Collection` interface because it stores **Key-Value pairs** rather than single elements.)*

```mermaid
flowchart TD
    ITB["«interface» Iterable"] --> COL["«interface» Collection"]

    COL --> LIST["«interface» List<br/>(Indexed, Duplicates Allowed)"]
    COL --> SET["«interface» Set<br/>(No Index, Unique Elements Only)"]
    COL --> QUEUE["«interface» Queue<br/>(FIFO / Priority Order)"]

    LIST --> AL["ArrayList"]
    LIST --> LL["LinkedList"]
    LIST --> VEC["Vector (Legacy 1.0)"]
    VEC --> STK["Stack (LIFO)"]

    SET --> HS["HashSet"]
    HS --> LHS["LinkedHashSet"]
    SET --> SSET["«interface» SortedSet"]
    SSET --> NSET["«interface» NavigableSet"]
    NSET --> TS["TreeSet"]

    QUEUE --> PQ["PriorityQueue"]
    QUEUE --> DQ["«interface» Deque"]
    DQ --> ADQ["ArrayDeque"]
    DQ --> LL

    MAP["«interface» Map (Separate Hierarchy)<br/>(Key-Value Pairs, Unique Keys)"] --> HM["HashMap"]
    HM --> LHM["LinkedHashMap"]
    MAP --> SMAP["«interface» SortedMap"]
    SMAP --> NMAP["«interface» NavigableMap"]
    NMAP --> TM["TreeMap"]
    MAP --> HT["Hashtable (Legacy 1.0)"]
```

---

## 3. `List` Interface & Implementations (`ArrayList`, `LinkedList`, `Vector`, `Stack`)
* **Core Traits:** Index-based (`0` to `size() - 1`), **preserves insertion order**, allows **duplicate elements** and **multiple `null` values**.

### Master `List` Comparison Table

| Feature | `ArrayList` | `LinkedList` | `Vector` (Legacy) |
| :--- | :--- | :--- | :--- |
| **Introduced In** | Java 1.2 | Java 1.2 | Java 1.0 (Legacy) |
| **Underlying Data Structure** | **Dynamic / Growable Array** | **Doubly Linked List** (Nodes with `prev` & `next` pointers) | **Dynamic / Growable Array** |
| **Default Initial Capacity** | **10** | No fixed capacity (node-based) | **10** |
| **Capacity Growth Formula** | `newCapacity = old + (old >> 1)` (**1.5x** / +50%) | Grows 1 node per insertion | `newCapacity = old * 2` (**2x** / +100%) |
| **Thread Safety** | **Not synchronized** (Fast) | **Not synchronized** (Fast) | **Synchronized** (Thread-safe, slower) |
| **Best Performance For** | **Random Access / Reading (`get(i)`)** $
ightarrow$ $O(1)$ | **Frequent Insertions & Deletions** in middle $
ightarrow$ $O(1)$ once node is located | Legacy thread-safe scenarios |
| **Worst Performance For** | Insertions/deletions in middle $
ightarrow$ $O(n)$ (shifting required) | Random access `get(i)` $
ightarrow$ $O(n)$ (traversal required) | Single-threaded apps (lock overhead) |
| **Supported Cursors** | `Iterator`, `ListIterator` | `Iterator`, `ListIterator` | `Iterator`, `ListIterator`, `Enumeration` |

* **`Stack` (Subclass of `Vector`):** Follows **LIFO (Last-In, First-Out)** principle with methods `push(e)`, `pop()`, `peek()`, and `empty()`. *(In modern Java, `ArrayDeque` is preferred over `Stack` because it isn't bogged down by `Vector` synchronization.)*

---

## 4. `Set` Interface & Implementations (`HashSet`, `LinkedHashSet`, `TreeSet`)
* **Core Traits:** **No index-based access**, **strictly rejects duplicate elements** (`add()` returns `false` if duplicate exists—no error thrown), supports **only `Iterator`** (unidirectional).

### Master `Set` Comparison Table

| Feature | `HashSet` | `LinkedHashSet` | `TreeSet` |
| :--- | :--- | :--- | :--- |
| **Underlying Data Structure** | **Hash Table** *(backed internally by a `HashMap`)* | **Hash Table + Doubly Linked List** | **Red-Black Tree** *(Self-balancing Binary Search Tree)* |
| **Element Ordering** | **No order guaranteed** (based on `hashCode()`) | **Preserves Insertion Order** | **Sorted Order** (Natural `Comparable` or custom `Comparator`) |
| **Duplicates Allowed?** | ❌ No | ❌ No | ❌ No |
| **`null` Elements Allowed?** | ✅ **Max 1 `null`** allowed | ✅ **Max 1 `null`** allowed | ❌ **NO `null` allowed** *(throws `NullPointerException` in Java 7+)* |
| **Heterogeneous Objects?** | ✅ Yes | ✅ Yes | ❌ **No** *(throws `ClassCastException` because elements must be compared)* |
| **Time Complexity (Add/Search)** | **$O(1)$** average | **$O(1)$** average | **$O(\log n)$** |

---

## 5. `Queue` Interface (`PriorityQueue`, `ArrayDeque`)
* **Core Traits:** Designed for holding elements prior to processing—typically **FIFO (First-In, First-Out)** or **Priority-based**.
* **Key Methods:** `offer(e)` / `add(e)` *(insert)*, `poll()` *(retrieves & removes head, returns `null` if empty)*, `remove()` *(throws exception if empty)*, `peek()` *(inspects head without removing, returns `null` if empty)*.
* **`PriorityQueue`:** Backed by a **Min-Heap** binary tree; orders elements by **natural priority** (smallest first) rather than insertion order; **does NOT allow `null`**.
* **`ArrayDeque`:** Resizable double-ended queue; faster than `Stack` for LIFO and faster than `LinkedList` for FIFO; **does NOT allow `null`**.

---

## 6. `Map` Interface & Implementations (`HashMap`, `LinkedHashMap`, `TreeMap`, `Hashtable`)
* **Core Traits:** Stores data as **`Entry<K, V>` (Key–Value pairs)** in `java.util`.
  * **Keys must be unique** (inserting an existing key **overwrites** the old value and returns the previous value).
  * **Values can be duplicated**.
  * A `Map` cannot be traversed directly with `Iterator`; you must first convert it to a Set view using **`keySet()`**, **`values()`**, or **`entrySet()`**.

### Master `Map` Comparison Table

| Feature | `HashMap` | `LinkedHashMap` | `TreeMap` | `Hashtable` (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **Data Structure** | **Array of Buckets + LinkedList / Red-Black Tree** *(Java 8+)* | **Hash Table + Doubly Linked List** | **Red-Black Tree** (sorted by Keys) | **Hash Table** |
| **Key Ordering** | **Unordered** (hash-based) | **Insertion Order** (or Access Order for LRU Cache) | **Sorted Order of Keys** | **Unordered** |
| **`null` Keys** | ✅ **1 `null` key** allowed (stored at bucket index `0`) | ✅ **1 `null` key** allowed | ❌ **NO `null` key** (`NullPointerException`) | ❌ **NO `null` key** (`NullPointerException`) |
| **`null` Values** | ✅ **Multiple `null` values** allowed | ✅ **Multiple `null` values** allowed | ✅ **Multiple `null` values** allowed | ❌ **NO `null` values** (`NullPointerException`) |
| **Thread Safety** | **Not synchronized** (Fast) | **Not synchronized** (Fast) | **Not synchronized** | **Synchronized** (Thread-safe, slow) |

### How `HashMap` Works Internally (Interview Favorite!)
1. **Default Capacity & Load Factor:** Starts with **16 buckets** (indices `0` to `15`) and a **Load Factor of `0.75`** (resizes to `32` buckets when `16 * 0.75 = 12` entries are added).
2. **`put(K, V)` Step-by-Step:**
   * Computes `key.hashCode()` and applies an internal hash function to calculate the bucket index (`0` to `15`).
   * If the bucket is empty, stores the `Node<K, V>` directly.
   * **Hash Collision:** If another key already maps to the same bucket index, `HashMap` checks `existingKey.equals(newKey)`:
     * If `true` $
ightarrow$ **Overwrites** the existing value.
     * If `false` $
ightarrow$ Appends the new node to the **LinkedList** in that bucket.
   * **Java 8 Treeification Optimization:** If a single bucket's LinkedList reaches **8 nodes** (and table capacity is at least `64`), `HashMap` converts that bucket into a balanced **Red-Black Tree** to improve worst-case lookup speed from **$O(n)$ to $O(\log n)$**!

### Code Example: Traversing a `HashMap` via `entrySet()`
```java
import java.util.*;

public class HashMapDemo {
    public static void main(String[] args) {
        Map<Integer, String> students = new HashMap<>();
        students.put(101, "Sahil");
        students.put(102, "Swasti");
        students.put(103, "Akshay");
        students.put(102, "Atharva"); // Duplicate key 102 -> overwrites "Swasti" with "Atharva"

        // Best way to iterate over a Map: entrySet()
        for (Map.Entry<Integer, String> entry : students.entrySet()) {
            System.out.println("Roll No: " + entry.getKey() + " -> Name: " + entry.getValue());
        }
    }
}
```

---

## 🎯 Topic 50 — Mock Interview Q&A Bank

**Q1. Why does `Map` NOT extend the `Collection` interface?**
> Because `Collection` represents a group of **single elements** (`add(E e)`), whereas `Map` stores **Key–Value pairs** (`put(K k, V v)`). A single `add(Object)` method signature cannot naturally represent key-value mapping without awkward wrapper objects, so `Map` sits at the top of its own separate hierarchy.

**Q2. How does `HashSet` prevent duplicate elements internally?**
> Internally, `HashSet` is backed by a **`HashMap`**! When you call `set.add("Java")`, `HashSet` executes `map.put("Java", PRESENT)` (where `PRESENT` is a dummy `Object` constant). Since `HashMap` keys must be unique (checked via `hashCode()` and `equals()`), duplicate elements are automatically rejected!

**Q3. What happens if you store a custom `Student` object as a key in a `HashMap` without overriding `hashCode()` and `equals()`?**
> `HashMap` falls back to `Object`'s default `hashCode()` and `equals()` (which compare memory addresses). Even if you create two `Student` objects with the exact same `id` and `name`, `map.get(new Student(101, "Sahil"))` will return **`null`** because it hashes to a different bucket!

**Q4. When should you choose `ArrayList` vs. `LinkedList` vs. `HashSet` vs. `HashMap`?**
> * **`ArrayList`:** Default choice for ordered lists when you mostly **read/search by index** (`get(i)`).
> * **`LinkedList`:** When you frequently **insert or delete elements at the beginning or middle** of a list.
> * **`HashSet`:** When you need **zero duplicates** and fast $O(1)$ membership checks (`contains()`).
> * **`HashMap`:** When you need fast $O(1)$ **Key $
ightarrow$ Value lookups** (like looking up a Student by Roll Number).


# 📌 Topic 51: Abstraction (`abstract` Classes & `abstract` Methods)

## 1. Core Concept
> **Abstraction:** The process of **hiding internal implementation details** and exposing only the **essential functionality (method signature / overview)** to the end user.
> * *Real-World Examples:* Pressing the brake pedal in a car (you know it stops the car, not the hydraulic mechanics inside); clicking "Send" on an email; pressing buttons on a TV remote.
> * **2 Ways to Achieve Abstraction in Java:**
>   1. **Abstract Class** $
ightarrow$ Achieves **Partial Abstraction ($0\%$ to $100\%$)**
>   2. **Interface** $
ightarrow$ Achieves **Complete Abstraction ($100\%$)**

---

## 2. Concrete vs. Abstract Methods & Abstract Classes

| Feature | Concrete (Complete) Method | Abstract (Incomplete) Method |
| :--- | :--- | :--- |
| **Structure** | Has **both** method declaration (header) and implementation body `{ ... }` | Has **only** method declaration ending with a semicolon `;` (no `{ }` body) |
| **`abstract` Keyword** | Not used | **Mandatory** (`abstract public void run();`) |
| **Where Allowed** | Inside both normal classes and `abstract` classes | **Strictly inside `abstract` classes** (or interfaces) |

### Rules of an `abstract` Class
1. **Keyword Mandatory:** If a class contains **even one `abstract` method**, the class **must** be declared with the `abstract` keyword (otherwise Compile-Time Error). *(Note: An `abstract` class can also have zero abstract methods to prevent direct instantiation.)*
2. **No Direct Instantiation:** We **cannot create an object** of an `abstract` class using `new` (`Vehicles v = new Vehicles();` $
ightarrow$ **CTE**), because it is incomplete. However, we **can create a reference variable** (`Vehicles v;`) for **Upcasting / Run-Time Polymorphism**.
3. **Subclass Responsibility (The 2 Rules):** When a concrete child class `extends` an `abstract` parent class, it **must** either:
   * **Rule 1:** Override and implement **ALL** inherited `abstract` methods, **OR**
   * **Rule 2:** Declare the child class itself as **`abstract`** (passing the responsibility down to a grandchild class).
4. **Allowed Members Inside an `abstract` Class:**
   * Concrete methods + Abstract methods
   * `static`, `non-static`, and `final` variables
   * **Constructors** *(invoked via `super()` from subclass constructors to initialize parent variables!)*
   * `static` and `non-static` initializer blocks
5. **Illegal Combinations with `abstract`:**
   * `abstract` + `final` $
ightarrow$ ❌ CTE (`final` prevents overriding/inheritance; `abstract` demands it)
   * `abstract` + `static` $
ightarrow$ ❌ CTE (`static` methods cannot be overridden)
   * `abstract` + `private` $
ightarrow$ ❌ CTE (`private` methods are invisible to subclasses and cannot be overridden)

---

## 3. Multilevel Abstraction Code & Execution Flow (From Syllabus)

```java
// Level 1: Abstract Base Class (Partial Abstraction)
abstract class Vehicles {
    // Concrete Method (Shared across all vehicles)
    public void price() {
        System.out.println("Starting at 1.6 Lakhs");
    }

    // Abstract Method (Must be implemented by subclasses)
    abstract public void noOfWheels();
}

// Level 2: Abstract Subclass (Implements 1 method, adds 1 new abstract method)
abstract class RoyalEnfield extends Vehicles {
    @Override
    public void noOfWheels() {
        System.out.println("Two wheels");
    }

    abstract public void models();
}

// Level 3: Concrete Subclass (Completes all remaining abstract methods)
class EnfieldModels extends RoyalEnfield {
    @Override
    public void models() {
        System.out.println("Classic 350, Interceptor 600, Himalayan");
    }
}

public class AbstractionDriver {
    public static void main(String[] args) {
        // Vehicles v = new Vehicles();         // ❌ CTE: Cannot instantiate abstract class
        // RoyalEnfield r = new RoyalEnfield(); // ❌ CTE: Cannot instantiate abstract class

        // Upcasting to Abstract Reference (Generalization + Run-Time Polymorphism)
        Vehicles v = new EnfieldModels();
        v.noOfWheels(); // Output: Two wheels
        v.price();      // Output: Starting at 1.6 Lakhs

        RoyalEnfield re = new EnfieldModels();
        re.models();    // Output: Classic 350, Interceptor 600, Himalayan
    }
}
```

---

## 🎯 Topic 51 — Mock Interview Q&A Bank

**Q1. If we cannot create an object of an `abstract` class using `new`, why does Java allow constructors inside an `abstract` class?**
> Even though you cannot instantiate an `abstract` class directly, whenever a concrete child class is instantiated (`new EnfieldModels()`), its constructor implicitly or explicitly calls **`super()`**, which executes the `abstract` parent class constructor to initialize the parent's non-static variables!

**Q2. Can an `abstract` class have zero `abstract` methods?**
> **Yes!** Marking a class with only concrete methods as `abstract` is a valid design pattern used when you want to **prevent developers from creating standalone objects** of that base class while still allowing subclasses to inherit its concrete methods (for example, `javax.servlet.http.HttpServlet`).

**Q3. Can we declare an `abstract` method as `static`, `final`, or `private`?**
> **No, never.** An `abstract` method exists solely to be **overridden** in a subclass—and `static` (compile-time bound), `final` (cannot be overridden), and `private` (not visible to subclasses) all prevent overriding, causing a Compile-Time Error.

---
---

# 📌 Topic 52: Interfaces (`interface` & `implements`) & Abstract Class vs. Interface

## 1. Core Concept
> **Interface:** A pure blueprint / contract block declared using the **`interface`** keyword that defines **what a class must do** (method specifications) without dictating **how it does it**, achieving **$100\%$ abstraction** and **Multiple Inheritance** in Java.

### Implicit Modifiers Added by the Java Compiler (`javac`)
1. **Variables:** Every variable declared inside an interface is **implicitly `public static final`** (a global constant) whether you write those keywords or not—so **it must be initialized at declaration**.
   ```java
   interface Config {
       int MAX_USERS = 100; // Compiler reads: public static final int MAX_USERS = 100;
   }
   ```
2. **Methods (Pre-Java 8):** Every regular method inside an interface is **implicitly `public abstract`** whether you write those keywords or not.
   ```java
   interface Animal {
       void eat();          // Compiler reads: public abstract void eat();
       void makeSound();    // Compiler reads: public abstract void makeSound();
   }
   ```
   *(Crucial Trap: Because interface methods are implicitly `public`, when a class implements an interface, the overriding method **MUST explicitly specify `public`**—omitting `public` makes it `default` package-private, causing a Compile-Time Error for attempting to assign weaker access privileges!)*

### Java 8 & Java 9 Interface Enhancements
* **Java 8 `default` Methods (`default void log() { ... }`):** Concrete instance methods inside interfaces so new features can be added to existing interfaces without breaking all implementing classes.
* **Java 8 `static` Methods (`static void helper() { ... }`):** Utility methods belonging to the interface itself, invoked strictly via `InterfaceName.helper()` (not inherited by implementing classes).
* **Java 9 `private` Methods (`private void common() { ... }`):** Helper methods used internally to share code between multiple `default` methods inside the same interface.

---

## 2. Inheritance Keywords & Multiple Inheritance via Interfaces

```mermaid
flowchart LR
    C1["class A"] -- "extends (Single)" --> C2["class B"]
    I1["interface X"] -- "extends (Multiple Allowed!)" --> I2["interface Y, Z"]
    C3["class Impl"] -- "implements (Multiple Allowed!)" --> I3["interface X, Y"]
    I4["interface X"] -. "❌ NEVER" .-> C4["class A"]
```

### Achieving Multiple Inheritance Without the Diamond Problem
```java
interface Camera {
    void capture();
}

interface MusicPlayer {
    void play();
}

// Multiple Inheritance achieved cleanly using 'implements'
class SmartPhone implements Camera, MusicPlayer {
    @Override
    public void capture() {
        System.out.println("Capturing 4K photo");
    }

    @Override
    public void play() {
        System.out.println("Playing lossless audio");
    }
}

public class PhoneDriver {
    public static void main(String[] args) {
        // Interface Reference (Generalization / Loose Coupling)
        Camera cam = new SmartPhone();
        cam.capture();

        MusicPlayer mp = new SmartPhone();
        mp.play();
    }
}
```
* **Why Multiple Inheritance Works Here:**
  1. **No Constructor Chaining Ambiguity:** Interfaces **do not have constructors**, so `super()` never faces two parent constructors.
  2. **No Method Ambiguity:** Even if both `Camera` and `MusicPlayer` declare `void start();`, `SmartPhone` provides **only one unified implementation** of `public void start()`.

---

## 3. Master Comparison: `abstract` Class vs. `interface`

| Feature | `abstract` Class | `interface` |
| :--- | :--- | :--- |
| **Keyword** | `abstract class ClassName` | `interface InterfaceName` |
| **Abstraction Level** | **Partial ($0\%$ to $100\%$)** | **Complete ($100\%$)** *(before Java 8 `default`/`static` methods)* |
| **Methods Allowed** | Both **concrete** and **`abstract`** methods | Implicitly **`public abstract`** *(plus `default`, `static`, `private` in Java 8/9+)* |
| **Variables Allowed** | `public`, `protected`, `default`, `private`, `static`, `non-static`, `final`, non-final | Implicitly **`public static final` constants ONLY** |
| **Constructors** | ✅ **Allowed** (called via `super()`) | ❌ **Not Allowed** |
| **Initializer Blocks** | ✅ Static and Non-Static blocks allowed | ❌ Not Allowed |
| **Inheritance Keyword** | Subclass uses **`extends`** | Class uses **`implements`**; Interface uses **`extends`** |
| **Multiple Inheritance** | ❌ **Not supported** (a class can `extend` only 1 class) | ✅ **Supported** (a class can `implement` multiple interfaces) |
| **When to Choose** | When related classes share **common code/state** (partial implementation) | When unrelated classes must follow a **common behavioral contract** (specification only) |

---

## 🎯 Topic 52 — Mock Interview Q&A Bank

**Q1. Why do you get a Compile-Time Error if you write `void eat() { }` without `public` inside a class implementing `interface Animal`?**
> Because every method in an `interface` is **implicitly `public abstract`**. When you omit `public` in the implementing class, Java assigns `default` (package-private) visibility, which violates the overriding rule that subclass visibility cannot be weaker than superclass/interface visibility.

**Q2. What is a Marker Interface? Give 2 examples.**
> A **Marker Interface** (or Tagging Interface) is an empty interface containing **zero methods and zero constants**, used to signal special metadata/capabilities to the JVM at runtime. Examples: **`java.io.Serializable`** and **`java.lang.Cloneable`**.

**Q3. What is a Functional Interface?**
> An interface containing **strictly ONE abstract method** (SAM — Single Abstract Method), annotated with **`@FunctionalInterface`**, which serves as the target type for **Java 8 Lambda Expressions** (e.g., `Runnable`, `Comparable`, `Comparator`, `Predicate`).

---
---

# 📌 Topic 53: Arrays in Java (`1D`, `2D` & Heap Memory Model)

## 1. Core Concept & Characteristics
> **Array:** A **fixed-size, indexed container object** in Java that stores a collection of **homogeneous (same data type)** elements in contiguous memory locations inside the **Heap Area**.

### Key Characteristics of Java Arrays
1. **Arrays Are Objects:** Every array in Java (`int[]`, `String[]`) is dynamically created on the **Heap** using `new` and implicitly inherits **`java.lang.Object`**.
2. **Homogeneous Elements Only:** An `int[]` can hold only `int` values (or types that implicitly widen to `int` like `byte`, `short`, `char`). Adding a `double` or `boolean` causes a Compile-Time Error.
3. **Fixed Size:** Once instantiated (`new int[5]`), an array's size **cannot grow or shrink**.
4. **Zero-Based Indexing:** Valid indices range from **`0` to `arr.length - 1`**. Accessing `arr[-1]` or `arr[arr.length]` throws **`ArrayIndexOutOfBoundsException`** at runtime.
5. **Automatic Default Values:** Upon creation with `new`, all slots are automatically initialized (`0` for numeric, `0.0` for floating-point, `' '` for `char`, `false` for `boolean`, `null` for objects).
6. **`length` Property vs. `length()` Method:**
   * Arrays use a `final` instance **variable** (`arr.length`) — *no parentheses*.
   * `String` uses a **method** (`str.length()`) — *with parentheses*.

---

## 2. 1D & 2D Array Syntax, Memory Layout & Code Examples

### Heap Memory Visualization (`int[] a = new int[3];`)
```mermaid
flowchart LR
    STACK["Stack Memory<br/>int[] a = 0x100"] --> HEAP["Heap Array Object (0x100)<br/>length = 3<br/>[ index 0: 10 | index 1: 20 | index 2: 30 ]"]
```

### A. 1-Dimensional (1D) Array Operations (From Syllabus)
```java
import java.util.Arrays;

public class Array1DDemo {
    public static void main(String[] args) {
        // Way 1: Declaration + Instantiation + Index Assignment
        int[] marks = new int[4];
        marks[0] = 85;
        marks[1] = 92;
        marks[2] = 78;
        marks[3] = 95;

        // Way 2: Array Literal Initialization
        int[] nums = {22, 5, 88, 9, 14};

        // 1. Finding Maximum & Minimum Element
        int max = nums[0], min = nums[0];
        for (int val : nums) {
            if (val > max) max = val;
            if (val < min) min = val;
        }
        System.out.println("Max: " + max + " | Min: " + min);

        // 2. Bubble Sort (Ascending Order)
        for (int i = 0; i < nums.length - 1; i++) {
            for (int j = 0; j < nums.length - 1 - i; j++) {
                if (nums[j] > nums[j + 1]) {
                    int temp = nums[j];
                    nums[j] = nums[j + 1];
                    nums[j + 1] = temp;
                }
            }
        }
        System.out.println("Sorted Array: " + Arrays.toString(nums));
    }
}
```

### B. 2-Dimensional (2D) & Jagged Arrays
* A 2D array in Java is technically an **array of 1D arrays** (`int[][] matrix = new int[rows][cols];`).
* **Jagged Array:** A 2D array where each row can have a **different column length** (`int[][] jagged = new int[3][]; jagged[0] = new int[2]; jagged[1] = new int[4];`).

```java
public class Array2DDemo {
    public static void main(String[] args) {
        int[][] matrix = {
            {10, 20, 30},
            {40, 50, 60},
            {70, 80, 90}
        };

        for (int row = 0; row < matrix.length; row++) {
            for (int col = 0; col < matrix[row].length; col++) {
                System.out.print(matrix[row][col] + " ");
            }
            System.out.println();
        }
    }
}
```

---

## 🎯 Topic 53 — Mock Interview Q&A Bank

**Q1. What happens if you write `int[] arr = new int[-3];`?**
> It compiles cleanly (`-3` is a valid `int`), but at runtime the JVM throws **`java.lang.NegativeArraySizeException`**.

**Q2. What happens if you print an array reference directly (`System.out.println(arr);`)?**
> Because arrays do not override `Object.toString()`, it prints the internal class type signature + `@` + hex hashCode—for example, **`[I@2f92e0f4`** (`[I` stands for 1D `int` array). Use **`Arrays.toString(arr)`** to print readable elements!

**Q3. Can an array store heterogeneous objects in Java?**
> **Yes, if you declare an `Object[]` array!** Because every class extends `Object`, `Object[] data = {"Java", 101, 99.5, true};` is completely valid via Upcasting.

---
---

# 📌 Topic 54: Multithreading & Synchronization

## 1. Core Concept: Multitasking vs. Multithreading
* **Multitasking:** Executing multiple independent tasks simultaneously.
  * **Process-Based Multitasking (Multiprocessing):** Running multiple separate programs at the OS level (e.g., Chrome + VS Code + Spotify), each with its own separate memory space.
  * **Thread-Based Multitasking (Multithreading):** Executing **multiple independent sub-parts (Threads)** of a **single program** concurrently, sharing the **same Heap memory** while each thread gets its own private **Call Stack**.
* **Thread:** The smallest, lightweight independent unit of execution inside a process. Every Java program starts with at least one default thread: the **`main` thread**.

---

## 2. Two Ways to Create a Thread in Java

### Way 1: Extending the `java.lang.Thread` Class
```java
class MyThread extends Thread {
    @Override
    public void run() { // Defines the job of the thread
        for (int i = 1; i <= 3; i++) {
            System.out.println("Child Thread: " + i);
        }
    }
}

public class ThreadClassDemo {
    public static void main(String[] args) {
        MyThread t1 = new MyThread();
        t1.start(); // Registers thread with Thread Scheduler & invokes run() concurrently!

        for (int i = 1; i <= 3; i++) {
            System.out.println("Main Thread: " + i);
        }
    }
}
```

### Way 2: Implementing the `java.lang.Runnable` Interface *(Preferred!)*
```java
class MyTask implements Runnable {
    @Override
    public void run() {
        for (int i = 1; i <= 3; i++) {
            System.out.println("Runnable Worker: " + i);
        }
    }
}

public class RunnableDemo {
    public static void main(String[] args) {
        MyTask task = new MyTask();
        Thread t1 = new Thread(task); // Pass Runnable target to Thread constructor
        t1.start();
    }
}
```

> **Why is `implements Runnable` preferred over `extends Thread`?**
> Because Java does **not** support multiple class inheritance! If your class `extends Thread`, it cannot `extend` any other domain class (like `Person` or `BankAccount`). Implementing `Runnable` leaves your class free to `extend` another class while cleanly separating the **task (`Runnable`)** from the **worker (`Thread`)**.

---

## 3. Thread Life Cycle (States of a Thread)

```mermaid
flowchart LR
    NEW["1. NEW (Born)<br/>Thread t = new Thread()"] -- "t.start()" --> RUNNABLE["2. RUNNABLE (Ready)<br/>Waiting in Thread Scheduler queue"]
    RUNNABLE -- "Thread Scheduler<br/>allocates CPU" --> RUNNING["3. RUNNING<br/>Executing run() method"]
    RUNNING -- "Thread.yield() /<br/>Time-slice expires" --> RUNNABLE
    RUNNING -- "sleep(), wait(),<br/>join(), I/O lock" --> BLOCKED["4. BLOCKED / WAITING /<br/>TIMED_WAITING"]
    BLOCKED -- "Sleep ends / notify() /<br/>Lock acquired" --> RUNNABLE
    RUNNING -- "run() completes or<br/>uncaught exception" --> TERM["5. TERMINATED (Dead)<br/>Execution finished"]
```

---

## 4. Thread Synchronization (`synchronized` Keyword)
* **Race Condition Problem:** When multiple threads access and modify a **shared mutable resource** (like a single bank account balance or ticket counter) simultaneously, their operations interleave and corrupt data.
* **`synchronized` Solution:** Acquires an **intrinsic object lock (Monitor Lock)** so **only ONE thread at a time** can execute the synchronized method or block on that object while other threads wait in line.

```java
class BankAccount {
    private int balance = 1000;

    // Only one thread can enter withdraw() at a time for this account object
    public synchronized void withdraw(int amount, String user) {
        if (balance >= amount) {
            System.out.println(user + " is withdrawing " + amount);
            balance -= amount;
            System.out.println("Remaining balance: " + balance);
        } else {
            System.out.println("Insufficient funds for " + user);
        }
    }
}
```

---

## 🎯 Topic 54 — Mock Interview Q&A Bank

**Q1. What is the difference between calling `t.start()` vs. `t.run()` directly?**
> * **`t.start()`** allocates a **brand-new Call Stack**, registers the thread with the JVM **Thread Scheduler**, and executes `run()` **concurrently** as a separate thread.
> * **`t.run()`** does **NOT** create a new thread—it executes `run()` like a normal synchronous method call on the existing **`main` thread stack**!

**Q2. What happens if you call `t.start()` twice on the same `Thread` object?**
> It throws **`java.lang.IllegalThreadStateException`** at runtime—a thread that has already started or terminated cannot be restarted.

**Q3. What is the difference between `Thread.sleep(long ms)` and `Object.wait()`?**
> * **`Thread.sleep(ms)`** is a `static` method of `Thread` that pauses the current thread for a fixed time **WITHOUT releasing any `synchronized` lock** it holds.
> * **`wait()`** is a `final` method of `Object` (must be called inside a `synchronized` context) that pauses the thread **AND immediately releases the object lock** so other threads can enter and call `notify()`.

---
---

# 📌 Topic 55: Java 8 Essentials (Lambdas, Functional Interfaces & Streams)

## 1. Functional Interfaces & Lambda Expressions (`->`)
* **Functional Interface:** An interface with **exactly ONE abstract method** (`@FunctionalInterface`), though it can have any number of `default` or `static` methods.
  * *Built-in `java.util.function` Interfaces:*
    1. **`Predicate<T>`:** `boolean test(T t)` *(takes 1 input, returns `boolean` — used in `filter`)*
    2. **`Function<T, R>`:** `R apply(T t)` *(takes `T`, transforms & returns `R` — used in `map`)*
    3. **`Consumer<T>`:** `void accept(T t)` *(takes 1 input, returns nothing — used in `forEach`)*
    4. **`Supplier<T>`:** `T get()` *(takes no input, produces `T`)*
* **Lambda Expression (`->`):** An anonymous function (no name, no return type, no access modifier) that provides a concise implementation of a Functional Interface without writing boilerplate anonymous inner classes.

```java
@FunctionalInterface
interface MathOperation {
    int operate(int a, int b);
}

public class LambdaDemo {
    public static void main(String[] args) {
        // Concise Lambda Implementations
        MathOperation add = (a, b) -> a + b;
        MathOperation multiply = (a, b) -> a * b;

        System.out.println("Sum: " + add.operate(10, 20));        // 30
        System.out.println("Product: " + multiply.operate(10, 20)); // 200
    }
}
```

---

## 2. Method References (`::`) & `Optional<T>`
* **Method Reference (`::`):** Shorthand syntax when a Lambda expression simply calls an existing method directly (`System.out::println` instead of `x -> System.out.println(x)`).
* **`Optional<T>` (`java.util.Optional`):** A container object introduced in Java 8 to represent an optional value cleanly and **prevent `NullPointerException`** (`orElse()`, `ifPresent()`, `isPresent()`).

---

## 3. Java 8 Stream API Pipeline (`filter`, `map`, `collect`)
> **Stream (`java.util.stream.Stream`):** A functional pipeline for processing sequences of elements from a Collection **declaratively** without mutating the original source collection.

```mermaid
flowchart LR
    SRC["Source Collection<br/>List&lt;Integer&gt; nums"] --> INT["Intermediate Operations (Lazy)<br/>• filter(Predicate)<br/>• map(Function)<br/>• sorted() / distinct()"]
    INT --> TERM["Terminal Operation (Triggers Execution)<br/>• collect(Collectors.toList())<br/>• forEach(Consumer)<br/>• count() / reduce()"]
```

### Complete Stream API Code Example
```java
import java.util.*;
import java.util.stream.Collectors;

public class StreamApiDemo {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(10, 15, 20, 25, 30, 15, 20);

        // Find unique even numbers, double them, and collect into a new List
        List<Integer> result = numbers.stream()
                .distinct()                      // Removes duplicates: [10, 15, 20, 25, 30]
                .filter(n -> n % 2 == 0)         // Keeps evens: [10, 20, 30]
                .map(n -> n * 2)                 // Doubles each: [20, 40, 60]
                .collect(Collectors.toList());   // Terminal operation

        result.forEach(System.out::println);     // Method reference output: 20, 40, 60
    }
}
```

---

## 🎯 Topic 55 — Mock Interview Q&A Bank

**Q1. What is the difference between a `Collection` and a `Stream`?**
> * A **`Collection`** is an in-memory **data structure** focused on storing and accessing elements (`ArrayList`, `HashSet`), and can be traversed multiple times.
> * A **`Stream`** does **not store data**—it is a functional **processing pipeline** that computes elements lazily on demand, does not modify the original source, and **can be consumed only ONCE** (reusing a closed stream throws `IllegalStateException`).

**Q2. What is the difference between Intermediate and Terminal operations in Streams?**
> * **Intermediate Operations (`filter`, `map`, `sorted`, `distinct`):** Return a new `Stream` and are **lazy** (they do not execute until a terminal operation is invoked).
> * **Terminal Operations (`collect`, `forEach`, `count`, `reduce`, `findFirst`):** Trigger the entire pipeline execution and produce a final non-stream result or side effect.
Core_Java_Notes_Topics51_55.md
Displaying Core_Java_Notes_Topics51_55.md.