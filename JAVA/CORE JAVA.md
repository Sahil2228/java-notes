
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

## 1. Core Characteristics of Methods
1. A method executes **only when it is called** (except `main()`, which is invoked automatically by the JVM).
2. A method can be called **any number of times** (**Code Reusability**).
3. We call a method by writing its name and passing matching arguments:
   ```java
   methodName(actual_arguments);
   ```

---

## 2. Step-by-Step Method Calling Workflow

When one method (**Caller**, e.g., `main()`) calls another method (**Called**, e.g., `printDetails()`), Java executes 5 exact steps using **Stack Memory**:

```mermaid
sequenceDiagram
    participant Main as Caller Method: main()
    participant Print as Called Method: printDetails()
    Note over Main: 1. Prints "Main Start"
    Main->>Print: 2. Calls printDetails() -> main() PAUSES
    Note over Print: 3. Control transfers to printDetails()<br/>Executes statements top-to-bottom
    Print-->>Main: 4. Execution completes -> Control returns to main()
    Note over Main: 5. main() RESUMES & prints "Main End"
```

### The 5 Execution Steps
1. Execution of the **caller method** (`main`) **pauses** at the method-call line.
2. Control transfers from the **caller method** to the **called method** (`printDetails`), pushing a new **Stack Frame** onto Stack memory.
3. The **called method** executes its statements from top to bottom.
4. Once the called method finishes (or hits `return`), its stack frame is removed and control **returns back** to the caller method.
5. The **caller method resumes** from the very next statement after the call.

---

## 3. No-Argument Method vs. Parameterized Method

### A. No-Argument Method
* Declared **without** any parameters inside `()`.
* **Advantage:** Simple and quick to invoke (`sum();`).
* **Disadvantage:** The caller **cannot pass dynamic input** into the method; it runs on the same hardcoded values every time.

```java
package methods;

public class NoArgDemo {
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
* Declared **with** parameters inside `()` so callers can pass different inputs on every call.
* **Formal Arguments (Parameters):** Variables declared in the **method definition header** (`int a, int b`). They act as local variables of that method.
* **Actual Arguments (Arguments):** Real values, variables, or expressions passed at the **method call** (`10, 98`).

```java
package methods;

public class ParameterizedDemo {
	// 'int a' and 'int b' are FORMAL ARGUMENTS
	public static void add(int a, int b) {
		System.out.println("Addition: " + (a + b));
	}

	public static void main(String[] args) {
		// '10, 98' and '50, 25' are ACTUAL ARGUMENTS
		add(10, 98); // Output: Addition: 108
		add(50, 25); // Output: Addition: 75
	}
}
```

### No-Argument vs. Parameterized Comparison

| Feature | No-Argument Method | Parameterized Method |
| :--- | :--- | :--- |
| **Definition** | Empty parentheses `()` | Variables declared inside `(type v1, type v2)` |
| **Input Flexibility** | Fixed / hardcoded logic | Dynamic—accepts different data per call |
| **Reusability** | Low for varying inputs | High across different inputs |

---

## 4. Practical Trace & Pass-by-Value Rule

### Trace 1: `printDetails()` Control Flow
```java
package methods;

public class DetailsDemo {
	public static void printDetails() {
		System.out.println("Name: Alex");
		System.out.println("Age: 22");
		System.out.println("Gender: M");
	}

	public static void main(String[] args) {
		System.out.println("Main Start");
		printDetails();
		System.out.println("Main End");
	}
}
```
* **Output:**
```text
Main Start
Name: Alex
Age: 22
Gender: M
Main End
```

### Crucial Java Rule: Java is Strictly **Pass-by-Value**
When you pass a primitive variable (like `num`) into a method, Java passes a **copy** of its value—NOT the original variable itself. Modifying the formal parameter inside the method **never changes** the caller's original variable!

```java
public class PassByValueDemo {
	public static void modify(int x) {
		x = x + 50; // Modifies ONLY the local copy 'x'
		System.out.println("Inside modify: " + x); // 60
	}

	public static void main(String[] args) {
		int num = 10;
		modify(num);
		System.out.println("Inside main  : " + num); // Still 10!
	}
}
```

---

## 5. Common Mistakes & Traps

1. **Forgetting parentheses when calling a method:**
   * `printDetails;` $\rightarrow$ ❌ Compile-Time Error. Always include `()` $\rightarrow$ `printDetails();`.
2. **Expecting a `modify(num)` method to update `num` in `main()`:**
   * Because Java passes a **copy** of `num` (Pass-by-Value), `num` in `main()` stays `10` unless the method returns the new value and `main()` assigns it (`num = modify(num);`).
3. **Declaring a local variable inside the method body with the same name as a formal parameter:**
   ```java
   public static void add(int a, int b) {
       // int a = 5; // ❌ CTE: variable a is already defined!
   }
   ```

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between Formal Arguments and Actual Arguments?**
> * **Formal Arguments (Parameters)** are the variables declared inside the method header during definition (e.g., `void add(int a, int b)`).
> * **Actual Arguments (Arguments)** are the real values, variables, or expressions passed by the caller when invoking the method (e.g., `add(10, 98)`).

**Q2. Where are methods and their local variables stored during execution?**
> Every time a method is called, the JVM pushes a new **Stack Frame** onto **Stack Memory** containing that method's formal parameters and local variables. Once the method completes, its stack frame is popped (removed), and control returns to the caller's stack frame.

**Q3. Is Java Pass-by-Value or Pass-by-Reference?**
> Java is **strictly Pass-by-Value**. When passing a primitive variable, a copy of the value is passed—so changing the parameter inside the called method does not affect the original variable in the caller.

**Q4. What happens if the number, type, or order of Actual Arguments does not match the Formal Arguments?**
> The compiler throws a **Compile-Time Error**, unless Java can safely perform implicit widening (for example, passing an `int` to a `double` parameter).
# 📌 Topic 19: Type Casting (Primitive Widening & Narrowing)

## 1. Core Concept & Classification
> **Type Casting:** The process of converting data from one data type into another data type.

Type casting happens in **two ways**:
1. **Implicit Type Casting:** Done **automatically** by the Java compiler.
2. **Explicit Type Casting:** Done **manually** by the programmer using the **Type Cast Operator** `(datatype)`.

```mermaid
flowchart TD
    TC["Type Casting"] --> PRIM["1. Primitive Type Casting<br/>(Converting one primitive type into another)"]
    TC --> NONPRIM["2. Non-Primitive Type Casting<br/>(Object Casting — covered later in OOP)"]
    PRIM --> WID["Widening<br/>(Smaller -> Larger)"]
    PRIM --> NAR["Narrowing<br/>(Larger -> Smaller)"]
    WID --> W1["• Implicit (Automatic)<br/>• Explicit (Manual)"]
    NAR --> N1["• Explicit ONLY via (datatype)<br/>• Implicit is NOT allowed"]
```

---

## 2. Primitive Type Casting Chain

```text
byte  <  short  <  int  <  long  <  float  <  double
          ▲
          │
         char
```

> **Crucial Rule:** `boolean` **does NOT participate** in type casting. You cannot cast `boolean` to any number/char, nor cast any type to `boolean` (causes a Compile-Time Error).

---

## 3. Widening vs. Narrowing Comparison

| Feature | 1. Widening | 2. Narrowing |
| :--- | :--- | :--- |
| **Direction** | Smaller primitive type $\rightarrow$ Larger primitive type | Larger primitive type $\rightarrow$ Smaller primitive type |
| **Data Loss** | **No data loss** (larger container safely holds smaller data) | **Possible data loss** (decimals truncated or value overflows) |
| **Implicit (Automatic)?** | **Yes** — Compiler converts automatically | **No** — Compiler throws `possible lossy conversion` CTE |
| **Explicit (Manual)?** | Optional (helpful to avoid integer division truncation) | **Mandatory** using Type Cast Operator `(datatype)` |

---

## 4. Practical Implementation & Edge Cases

### A. Implicit & Explicit Widening
```java
package methods;

public class WideningDemo {
	public static void main(String[] args) {
		byte b = 10;
		int a = b;    // Implicit Widening (byte -> int)

		int x = 10;
		double d = x; // Implicit Widening (int -> double = 10.0)

		// Practical Use Case: Avoid integer division losing decimals
		int marks = 60 + 90 + 89 + 78 + 89; // 406
		int subjects = 5;

		// Without (double), 406 / 5 gives 81 (loses .2)!
		double percentage = (double) marks / subjects; // Explicit Widening -> 406.0 / 5 = 81.2
		System.out.println("Percentage: " + percentage);
	}
}
```
* **Output:**
```text
Percentage: 81.2
```

### B. Explicit Narrowing
* **Syntax:** `(target_datatype) variable / value / expression;`

```java
package methods;

public class NarrowingDemo {
	public static void main(String[] args) {
		double d = 10.2;
		// int a = d;    // ❌ CTE: incompatible types: possible lossy conversion
		int a = (int) d; // ✅ Explicit Narrowing -> a = 10 (.2 is truncated!)

		double percentage = 81.2;
		int finalPer = (int) percentage;
		System.out.println("a: " + a + " | Final Percentage: " + finalPer);
	}
}
```
* **Output:**
```text
a: 10 | Final Percentage: 81
```

---

### C. Tricky Interview Cases (From Eclipse Notes `methods/TypeCasting.java`)

#### Trap 1: `long` vs. `float` Literals
Why does `long l = (long) 9845678348;` fail while `float f = (float) 10.8;` works?

1. **The `long` Trap:**
   * Any whole number literal is treated as an **`int`** by default (max `2,147,483,647`).
   * `long l = 9845678348;` $\rightarrow$ ❌ **CTE: `integer number too large`**.
   * `long l = (long) 9845678348;` $\rightarrow$ ❌ **Still CTE!** Java tries to store `9845678348` in a temporary `int` *before* applying `(long)`, which fails immediately.
   * **Fix:** Append `L` so Java creates a `long` literal directly:
     ```java
     long l = 9845678348L; // ✅ Valid!
     ```

2. **The `float` Behavior:**
   * Any decimal literal (`10.8`) is treated as an 8-byte **`double`** by default, which holds `10.8` easily.
   * Therefore, **both** ways work for `float`:
     ```java
     float f1 = (float) 10.8; // ✅ Valid (Explicit Narrowing from double)
     float f2 = 10.8f;        // ✅ Valid (Directly a float literal)
     ```

#### Trap 2: Overflow Wrap-Around When Narrowing (`byte`)
`byte` only holds **`-128` to `127`**. If you force `130` into a `byte`:
```java
int a = 130;
byte b = (byte) a;
System.out.println(b); // Output: -126!
```
*Why `-126`?* After `127`, binary wraps around past `-128`: `128 -> -128`, `129 -> -127`, `130 -> -126`.

#### Trap 3: `char` $\leftrightarrow$ `byte` / `short` Conversion
Even though `short` and `char` are both **2 bytes**:
* `short` is **signed** (`-32,768` to `32,767`).
* `char` is **unsigned** (`0` to `65,535`).
Because neither range completely fits inside the other, converting between `byte`/`short` and `char` **always requires explicit casting**:
```java
char ch = 'A';          // 65
short s = (short) ch;   // ✅ Explicit cast required
char ch2 = (char) s;    // ✅ Explicit cast required
```

---

## 🎯 Interview Questions & Answers

**Q1. Why is Widening called "Implicit Casting" while Narrowing requires "Explicit Casting"?**
> In Widening, data moves from a smaller container into a larger container (e.g., `int` to `double`), so there is **zero risk of data loss**—the compiler converts it automatically. In Narrowing, data moves from a larger container into a smaller one (e.g., `double` to `int`), risking truncation or overflow, so Java forces the programmer to acknowledge the potential data loss using `(datatype)`.

**Q2. Can `char` be implicitly widened to `short` or `byte`, or vice versa?**
> **No!** Even though `short` and `char` are both 2 bytes, `short` holds negative numbers (`-32,768` to `32,767`) while `char` holds only non-negative numbers (`0` to `65,535`). Converting between `byte`/`short` and `char` always requires **explicit casting**. `char` can only implicitly widen to `int`, `long`, `float`, or `double`.

**Q3. Why does `long phone = (long) 9876543210;` give a Compile-Time Error even though explicit casting is used?**
> Because the compiler evaluates the literal `9876543210` as an `int` *before* executing `(long)`. Since it exceeds `Integer.MAX_VALUE`, compilation fails immediately. Writing `9876543210L` tells the compiler to treat the literal itself as a `long`.

**Q4. What happens if you narrow `int a = 130;` into a `byte` (`byte b = (byte) a;`)?**
> Since `byte` ranges from `-128` to `127`, `130` overflows and wraps around to **`-126`**.
# 📌 Topic 20: Parameterized Methods & Calling Rules

## 1. Core Concept & Syntax
> **Parameterized Method:** A method declared with one or more **formal arguments (parameters)** inside parentheses `(...)` so callers can pass dynamic input data into the method at runtime.

### Method Definition & Call Syntax
```java
// Definition: var1 and var2 act as LOCAL VARIABLES inside this method
modifiers returnType methodName(datatype var1, datatype var2) {
    // Method body
}

// Call: Pass literals, variables, or expressions as actual arguments
methodName(actual_arg1, actual_arg2);
```

### Advantage vs. Constraint
* **Advantage:** One method works dynamically on any inputs you pass (high reusability).
* **Constraint:** You **cannot** call a parameterized method without passing the required matching arguments.

---

## 2. The 3 Mandatory Rules for Calling a Parameterized Method

When invoking a parameterized method, the compiler checks three strict conditions:
1. **Count Match:** The **number** of actual arguments passed must exactly match the number of formal arguments declared.
2. **Type Match:** The **data type** of each actual argument must match (or **implicitly widen** to) the corresponding formal argument.
3. **Order (Sequence) Match:** Arguments must be passed in the **exact same order** as declared (`(String name, int age)` cannot be called as `(22, "Sahil")`).

### Call Validation Trace
Given the declaration:
```java
public static void demo(int a) { }
```

| Method Call | Valid / Invalid | Reason |
| :--- | :---: | :--- |
| `demo(10);` | ✅ **Valid** | `10` is `int` $\rightarrow$ exact match for `int a` |
| `demo('a');` | ✅ **Valid** | `'a'` (`char`) implicitly widens to `int` (`97`) |
| `demo(10.2);` | ❌ **CTE** | `10.2` is `double` $\rightarrow$ cannot implicitly narrow to `int` |
| `demo((int) 10.2);` | ✅ **Valid** | Explicitly narrowed to `int` (`10`) before passing |
| `demo(10, 20);` | ❌ **CTE** | Count mismatch (passed 2 arguments, expected 1) |

---

## 3. Practical Implementation Examples

### Example 1: Print Sum of Two Numbers (Accepting Literals, Variables & Expressions)
* **Package:** `methods`
* **File:** `Add.java`

```java
package methods;

public class Add {
	public static void add(int a, int b) {
		System.out.println("Sum: " + (a + b));
	}

	public static void main(String[] args) {
		add(14, 89); // Passing literal values

		int x = 20, y = 30;
		add(x, y + 5); // Passing a variable and an expression (20, 35)
	}
}
```
* **Output:**
```text
Sum: 103
Sum: 55
```

### Example 2: Accept a Character & Print Its ASCII Value
* **Package:** `methods`
* **File:** `Ascii.java`

```java
package methods;

public class Ascii {
	public static void printAscii(char ch) {
		// Explicit cast (int) displays the numeric ASCII/Unicode code instead of the character
		System.out.println("ASCII value of character '" + ch + "' is: " + (int) ch);
	}

	public static void main(String[] args) {
		printAscii('s');
		printAscii('A');
	}
}
```
* **Output:**
```text
ASCII value of character 's' is: 115
ASCII value of character 'A' is: 65
```

---

## 4. Common Mistakes & Traps

1. **Passing arguments in the wrong order:**
   * If `void register(String name, int age)` is called as `register(21, "Sahil");`, compilation fails—even though both a `String` and an `int` were passed!
2. **Writing data types inside the method call:**
   ```java
   // add(int 14, int 89); // ❌ CTE! Data types belong ONLY in the method definition, never in the call.
   add(14, 89);            // ✅ Correct
   ```
3. **Forgetting implicit widening works automatically:**
   * If a method takes `double`, you do **not** need `(double)` when passing an `int` (`test(10);` works automatically!).

---

## 🎯 Interview Questions & Answers

**Q1. Are formal arguments considered local variables or global variables?**
> Formal arguments are **local variables** of that method. They are created in the method's Stack Frame when called and destroyed as soon as the method finishes executing.

**Q2. If a method expects a `double` parameter (`void test(double d)`), can we call it with `test(10)` or `test('A')`?**
> **Yes!** Both `int` (`10`) and `char` (`'A'`) can be **implicitly widened** to `double` (`10.0` and `65.0`), so the compiler accepts both calls automatically.

**Q3. Can we declare a formal parameter as `final` (e.g., `void add(final int a, int b)`)?**
> **Yes.** Marking a formal parameter `final` prevents anyone from reassigning `a` inside the method body.

**Q4. Can we pass an expression like `add(5 + 3, 10 * 2)` as actual arguments?**
> **Yes!** Java evaluates the expressions first (`8` and `20`) and passes those resulting values into the method's formal parameters.
# 📌 Topic 21: Methods Returning Values & The `return` Statement

## 1. Returning Data Back to the Caller
When a method computes a result and needs to **send that value back** to the caller instead of just printing it:
1. Specify a **non-`void` return type** in the method header (`int`, `double`, `char`, `boolean`, `String`, etc.).
2. Use the **`return` keyword** followed by a matching value, variable, or expression.

### 2 Ways the Caller Consumes Returned Data
1. **Store in a Variable:** Save the result for later reuse.
   ```java
   int res = add(14, 89);
   System.out.println(res);
   ```
2. **Use Directly in an Expression or `println()`:**
   ```java
   int n = add(89, 15) * 67;
   System.out.println(n);
   System.out.println(getAscii('s'));
   ```

> **Crucial Rule (`void` vs. Non-`void`):**
> A method call can be stored in a variable, used in an expression, or passed inside `System.out.println(...)` **ONLY if its return type is non-`void`**. Calling a `void` method inside `System.out.println(voidMethod())` or `int x = voidMethod();` causes a **Compile-Time Error**.

---

## 2. Execution Flow Visualization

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
> **`return` Statement:** A control-transfer keyword that immediately **stops the current method's execution** and sends control (along with an optional value) back to the caller.

* **Syntax:** `return value / variable / expression;`

### The 4 Rules of `return`
1. **Mandatory for Non-`void` Methods:** If the return type is not `void`, every possible execution path in that method **must** end with a `return` statement returning a compatible type.
2. **Optional for `void` Methods:** Inside a `void` method, `return;` (with **no value**) is optional and simply exits the method early.
3. **Single Value Only:** A `return` statement can return **only ONE value** at a time.
4. **Must Be Last in Its Block:** Writing any statement immediately after an unconditional `return` inside the same `{ ... }` block causes an **Unreachable Statement Compile-Time Error**.

---

## 4. Practical Implementation Examples

### Example 1: Method Returning Sum & `char` Implicit Widening (`Add` & `Ascii`)
```java
package methods;

public class ReturnDemo {
	public static int add(int a, int b) {
		return a + b; // Computes sum and returns int to caller
	}

	public static int getAscii(char ch) {
		return ch; // Implicit widening: char 'ch' widens automatically to int return type
	}

	public static void main(String[] args) {
		// Way 1: Store returned value in a variable
		int res = add(14, 89);
		System.out.println("Sum: " + res);

		// Way 2: Use returned value directly inside an expression
		int n = add(89, 15) * 67;
		System.out.println("Expression result: " + n);

		// Way 2: Pass directly to println()
		System.out.println("ASCII of 's': " + getAscii('s'));
	}
}
```
* **Output:**
```text
Sum: 103
Expression result: 6968
ASCII of 's': 115
```

---

### Example 2: From Your Eclipse Project (`methods/Task.java`)
Demonstrates a non-`void` method (`per`) returning a `double` vs. a `void` method (`print`) that executes its body but returns nothing.

* **Package:** `methods`
* **File:** `Task.java`

```java
package methods;

public class Task {

	public static double per(int a, int b, int c, int d, int e) {
		// 5d forces double division so decimals are not truncated
		double per = (a + b + c + d + e) / 5d;
		return per;
	}

	public static void print() {
		System.out.println("hi");
	}

	public static void main(String[] args) {
		System.out.println(per(64, 64, 98, 64, 97));

		// String str = print(); -> CTE! 'void' returns nothing, so it cannot be stored in a variable.
		print(); // Valid: executes what is inside print(), returns nothing
	}
}
```
* **Output:**
```text
77.4
hi
```

---

## 5. Common Mistakes & Traps

1. **Missing `return` on one branch of `if-else`:**
   ```java
   public static String check(int n) {
       if (n > 0) {
           return "Positive";
       }
       // ❌ CTE: missing return statement (what if n <= 0?)
   }
   ```
   **Fix:** Always provide a fallback `return` outside `if` or inside `else`.
2. **Returning a larger type without casting:**
   * Trying to return a `double` (`return 10.5;`) from an `int` method causes a **Compile-Time Error**.
3. **Writing code after `return;`:**
   * Causes an `unreachable statement` Compile-Time Error.

---

## 🎯 Interview Questions & Answers

**Q1. In `public static int getAscii(char ch) { return ch; }`, why didn't we need `(int) ch` in the `return` statement?**
> Because the return type is `int` (4 bytes) and `ch` is `char` (2 bytes). Java automatically performs **implicit widening** from `char` to `int` when returning the value.

**Q2. Can a method have multiple `return` statements?**
> **Yes**, inside conditional branches (`if-else` or `switch`), as long as only **one** `return` statement executes per call and every possible path returns a value (for non-`void` methods). Writing two sequential `return` statements in the same block causes an Unreachable Statement CTE.

**Q3. Can we return an `int` value from a method whose return type is `double`?**
> **Yes**, because `int` implicitly widens to `double`. However, returning a `double` from a method with an `int` return type fails to compile unless explicitly cast with `(int)`.

**Q4. What happens if you call a non-`void` method like `add(10, 20);` without storing or printing its returned value?**
> It **compiles and runs completely fine**—the returned value (`30`) is simply ignored/discarded by the caller.
# 📌 Topic 22: Method Overloading & Compile-Time Binding

## 1. Core Concept & Rules
> **Method Overloading:** Creating multiple methods inside the same class with the **same method name** but **different formal parameter lists (method signatures)**.

### Rules to Achieve Method Overloading
1. **Same Method Name:** All overloaded methods must share the exact same name.
2. **Different Parameter List:** Parameters inside `(...)` **must differ** in at least one of three ways:
   * **Length (Number of parameters):** e.g., `add(int a, int b)` vs. `add(int a, int b, int c)`
   * **Data Type of parameters:** e.g., `add(int a, int b)` vs. `add(double a, double b)`
   * **Order (Sequence) of data types:** e.g., `login(String user, int id)` vs. `login(int id, String user)`
3. **Return Type & Modifiers:** Can be the same or different. **Changing ONLY the return type does NOT overload a method**—it throws a Compile-Time Error (`method is already defined`).

---

## 2. Compile-Time Binding (Static / Early Binding)
> **Compile-Time Binding:** The process where the **Java Compiler (`javac`)** connects a method call statement to its matching method definition **at compile time** by inspecting the **actual arguments** and **formal arguments**.

Because the compiler resolves which method will execute before the program even runs, Method Overloading is also known as **Compile-Time Polymorphism** or **Static Polymorphism**.

### Compiler Binding Resolution Diagram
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

### Compiler Resolution Priority Order
When matching a method call, `javac` checks in this order:
1. **Exact Type Match** *(e.g., `demo(3, 4)` matches `demo(int, int)`)*
2. **Implicit Widening** *(e.g., `demo('a')` widens `char` $\rightarrow$ `int` $\rightarrow$ `double` if no `char`/`int` overload exists)*
3. **Autoboxing / Varargs** *(only if no primitive widening match exists)*

---

## 3. Practical Implementation in Eclipse

### Example 1: Overloading by Parameter Count (`methods/Method_Overloading.java`)
* **Package:** `methods`
* **File:** `Method_Overloading.java`

```java
package methods;

public class Method_Overloading {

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
		System.out.println(add(1, 2));       // Binds to 2-arg add() -> 3
		System.out.println(add(1, 2, 3));    // Binds to 3-arg add() -> 6
		System.out.println(add(1, 2, 3, 4)); // Binds to 4-arg add() -> 10
	}
}
```
* **Output:**
```text
3
6
10
```

### Example 2: Overloading by Data Type & Parameter Order
```java
package methods;

public class OverloadTypesDemo {
	// Different data types
	public static void show(int a) {
		System.out.println("int: " + a);
	}

	public static void show(double d) {
		System.out.println("double: " + d);
	}

	// Different sequence/order of types
	public static void printInfo(String name, int id) {
		System.out.println("Name: " + name + ", ID: " + id);
	}

	public static void printInfo(int id, String name) {
		System.out.println("ID: " + id + ", Name: " + name);
	}

	public static void main(String[] args) {
		show(10);          // Calls show(int)
		show(10.5);        // Calls show(double)
		printInfo("Alex", 101);
		printInfo(102, "Riya");
	}
}
```

---

## 4. Common Mistakes & Interview Traps

1. **Changing ONLY the return type (Invalid Overloading):**
   ```java
   public static int calc(int a) { return a; }
   // public static double calc(int a) { return a; } // ❌ CTE: method calc(int) is already defined!
   ```
2. **Changing ONLY the parameter variable names:**
   * `void sum(int a, int b)` and `void sum(int x, int y)` have the **exact same signature** `(int, int)` $\rightarrow$ Compile-Time Error!
3. **Ambiguous Method Call Trap:**
   ```java
   public static void test(int a, double b) { }
   public static void test(double a, int b) { }

   // test(10, 20); // ❌ CTE: reference to test is ambiguous!
   ```
   *Why?* `10` can widen to `double` in the 2nd method, and `20` can widen to `double` in the 1st method—neither match is better! (Fix: pass `test(10, 20.0)`.)

---

## 🎯 Interview Questions & Answers

**Q1. Can we overload a method by changing ONLY its return type (e.g., `int add(int a, int b)` and `double add(int a, int b)`)?**
> **No!** The compiler ignores return types when distinguishing overloaded methods. Two methods with the exact same name and parameter types cause a **Compile-Time Error** (`method add(int, int) is already defined`).

**Q2. What happens if a class has both `demo(int a, double b)` and `demo(double a, int b)`, and you call `demo(10, 20)`?**
> The compiler throws an **Ambiguous Method Call Compile-Time Error** (`reference to demo is ambiguous`), because either `10` or `20` would have to be widened and neither method is more specific.

**Q3. Can we overload `static` methods, `private` methods, `final` methods, and `main()`?**
> **Yes, all of them!** Method overloading is resolved within the class at compile time, so `static`, `private`, `final`, and `main()` can all be overloaded as long as their parameter lists differ.

**Q4. Why is Method Overloading called Compile-Time Polymorphism?**
> Because one method name takes multiple forms (different parameter lists), and the **compiler (`javac`)** decides which exact form to bind at **compile time** based on the arguments passed.
# 📌 Topic 23: Class Members — Static vs. Non-Static Methods

## 1. Classification of Class Members
Every member declared inside a Java class belongs to one of two categories:

```mermaid
flowchart TD
    CM["Class Members"] --> ST["1. Static Members (Class-Level)<br/>Loaded once into Static Pool Area (SPA)"]
    CM --> NST["2. Non-Static Members (Object-Level)<br/>Belong to each Heap Object created via 'new'"]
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
> **Static Method:** A method declared with the `static` modifier. It belongs to the **class** rather than any individual object and can be called **without creating an object**.

### A. Calling a Static Method in the SAME Class (2 Ways)
1. **Directly by method name:** `print();`
2. **Using class name:** `Demo.print();` *(Recommended for readability)*

### B. Calling a Static Method in a DIFFERENT Class (Same Package)
* Must be called using **`ClassName.methodName();`** (calling `print();` directly fails because the compiler searches only the current class).

---

## 3. Non-Static Methods & How to Call Them
> **Non-Static Method (Instance Method):** A method declared **without** the `static` keyword. It belongs to an **Object (Instance)** of the class.

### Calling a Non-Static Method from a Static Context (like `main()`)
Whether inside the **same class** or a **different class**, calling a non-static method from `main()` requires **2 mandatory steps**:
1. **Create an Object** using the `new` keyword:
   ```java
   Demo d = new Demo();
   ```
2. **Call the method using the object reference variable and dot (`.`) operator:**
   ```java
   d.task();
   ```

### Quick Access Matrix (Static vs. Non-Static Calls)

| Where You Are Calling From | Calling a **Static** Method | Calling a **Non-Static** Method |
| :--- | :--- | :--- |
| **From a `static` method (e.g., `main`)** | ✅ Direct (`print()`) or `ClassName.print()` | ❌ Direct call gives CTE $\rightarrow$ **Must create Object** (`d.task()`) |
| **From a `non-static` method** | ✅ Direct (`print()`) or `ClassName.print()` | ✅ Direct (`task()`) *(runs on current object)* |

---

## 4. Practical Implementation in Eclipse

Your Eclipse project (`JavaBaiscs/src/methods/`) demonstrates both calling within the **same class** (`Demo.java`) and calling from a **different class** (`Test.java`).

### File 1: Same Class Calls (`methods/Demo.java`)
* **Package:** `methods`
* **File:** `Demo.java`

```java
package methods;

public class Demo {

	// Static method (class-level)
	public static void print() {
		System.out.println("Demo Static");
	}

	// Non-static method (object-level)
	public void task() {
		System.out.println("Demo nonstatic");
	}

	public static void main(String[] args) {
		print();             // Calling static method directly inside same class

		Demo d = new Demo(); // Step 1: Create object
		d.task();            // Step 2: Call non-static method via object reference
	}
}
```
* **Output:**
```text
Demo Static
Demo nonstatic
```

### File 2: Different Class Calls (`methods/Test.java`)
* **Package:** `methods`
* **File:** `Test.java`

```java
package methods;

public class Test {

	public static void main(String[] args) {
		System.out.println("Test main start");

		Demo.print();     // Calling static method of Demo using ClassName
		Demo.main(args);  // Even Demo's main() is static, so it can be called via Demo.main()

		Demo d = new Demo();
		d.task();         // Calling non-static method of Demo via object reference 'd'
	}
}
```
* **Output:**
```text
Test main start
Demo Static
Demo Static
Demo nonstatic
Demo nonstatic
```

---

## 5. Common Mistakes & Traps

1. **Calling a non-static method directly inside `main()`:**
   ```java
   public static void main(String[] args) {
       // task(); // ❌ CTE: non-static method task() cannot be referenced from a static context
   }
   ```
2. **Calling another class's static method without `ClassName.`:**
   * Writing `print();` inside `Test.java` fails with `cannot find symbol`—always write `Demo.print();`.
3. **Calling a static method via an object reference (`d.print();`):**
   * It compiles and runs, **but it is bad practice** because it misleads readers into thinking `print()` depends on an object. Always use `ClassName.methodName()`.

---

## 🎯 Interview Questions & Answers

**Q1. Why can't we call a non-static method directly inside `main()` without creating an object?**
> Because `main()` is `static` and executes before any object exists in Heap memory. Non-static methods belong to objects created via `new`, so the JVM needs an object reference to know which object to run the method on.

**Q2. Can we call a `static` method using an object reference (e.g., `Demo d = new Demo(); d.print();`)?**
> **Yes, it compiles and runs**, because every object keeps an internal link to its class. However, it is strongly discouraged—always use `ClassName.methodName()` (`Demo.print()`) for clarity.

**Q3. Why can a non-static method call another non-static method directly without `new`, whereas a static method cannot?**
> Because to enter a non-static method in the first place, an object **must already exist**, so calling another non-static method directly inside it automatically runs on that same current object.

**Q4. Can we call `main()` manually from another class?**
> **Yes!** `main()` is a `public static` method just like any other, so `Demo.main(args);` works normally from another class.
# 📌 Topic 24: Packages & The `import` Statement

## 1. Core Concept
> **Package:** A folder/directory mechanism in Java used to group related classes, interfaces, and sub-packages together—keeping large projects organized and preventing class-name conflicts.

### Visual Package Architecture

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

---

## 2. Rules for Same-Package vs. Cross-Package Access

1. **Same Package (No `import` Needed):**
   * Classes inside the **exact same package** can access each other directly without writing any `import` statement.
2. **Different Package (`import` Mandatory):**
   * To use a class from a **different package**, you must import it using the `import` keyword (placed right after `package` and before `class`).
3. **Import Syntax (2 Forms):**
   ```java
   import packageName.ClassName; // Specific import: imports one class (Recommended)
   import packageName.*;         // Wildcard import: imports all public classes in that package
   ```
4. **Public Visibility Requirement:**
   * Both the target **class** (`public class Example`) and the accessed **method/variable** (`public static void print()`) **must be `public`** to be accessible from another package!

---

## 3. Practical Example Across Two Packages

### File 1: `package1/Example.java`
* **Package:** `package1`
* **File:** `Example.java`

```java
package package1;

// Must be 'public' so classes in other packages can access it
public class Example {
	// Must be 'public' so other packages can call it
	public static void print() {
		System.out.println("Hello from package1.Example!");
	}
}
```

### File 2: `package2/Driver.java`
* **Package:** `package2`
* **File:** `Driver.java`

```java
package package2;

import package1.Example; // Brings Example from package1 into scope

public class Driver {
	public static void main(String[] args) {
		Example.print();
	}
}
```
* **Output:**
```text
Hello from package1.Example!
```

### Resolving Name Collisions (Fully Qualified Name)
What if two different packages both have a class with the same name (like `java.util.Date` and `java.sql.Date`)?
* Importing both with `*` or class name causes an **ambiguous reference** error.
* **Solution:** Import one and use the **fully qualified name** (`package.ClassName`) for the other—no `import` needed for the second one:
  ```java
  import java.util.Date;

  public class DateDemo {
  	public static void main(String[] args) {
  		Date utilDate = new Date();
  		java.sql.Date sqlDate = new java.sql.Date(0L);
  	}
  }
  ```

---

## 4. Common Mistakes & Traps

1. **Expecting `import java.util.*;` to import sub-packages:**
   * `*` imports **only** the classes directly inside `java.util`, **not** classes inside sub-folders like `java.util.stream` or `java.util.regex`. Sub-packages need their own `import`.
2. **Importing a non-`public` (`default`) class across packages:**
   * If `class Example` has no `public` modifier, importing it from `package2` throws a Compile-Time Error (`Example is not public in package1; cannot be accessed from outside package`).
3. **Writing `import` before `package`:**
   * Always write `package` first, then `import`, then `class`.

---

## 🎯 Interview Questions & Answers

**Q1. Why do we need to `import java.util.Scanner`, whereas we NEVER need to `import java.lang.System` or `java.lang.String`?**
> Because the **`java.lang` package is imported automatically by default** into every Java file by the compiler. All other packages (`java.util`, `java.io`, `java.sql`, etc.) must be imported explicitly.

**Q2. Does `import java.util.*;` import classes inside sub-packages like `java.util.regex`?**
> **No!** The wildcard `*` only imports classes directly inside `java.util`, **not** sub-packages. Sub-packages must be imported separately (`import java.util.regex.*;`).

**Q3. Can we import a class that has `default` (package-private) access into another package?**
> **No!** A class must be declared `public` to be imported and used from a different package.

**Q4. Can we use a class from another package without writing an `import` statement?**
> **Yes**, by using its **fully qualified class name** directly in your code—for example: `java.util.Scanner sc = new java.util.Scanner(System.in);`.
# 📌 Topic 25: Dynamic Read & The `Scanner` Class

## 1. What is Dynamic Read?
> **Dynamic Read:** Accepting input values from the end-user **at runtime** (from the keyboard while the program is running) instead of hardcoding fixed values in source code.

### Why Do We Need `Scanner`?
* `Scanner` is a predefined class in the **`java.util`** package.
* It provides **non-static methods** that read raw keyboard input (`System.in`) and convert it directly into Java types (`int`, `double`, `String`, `boolean`, etc.).

---

## 2. The 3 Mandatory Steps to Read User Input

```mermaid
flowchart LR
    S1["Step 1: Import Scanner<br/>import java.util.Scanner;"] --> S2["Step 2: Create Scanner Object<br/>Scanner sc = new Scanner(System.in);"]
    S2 --> S3["Step 3: Call Non-Static Method<br/>int age = sc.nextInt();"]
```

1. **Import `Scanner`:**
   ```java
   import java.util.Scanner;
   ```
2. **Create a `Scanner` object connected to keyboard (`System.in`):**
   ```java
   Scanner sc = new Scanner(System.in);
   ```
3. **Call the matching `nextXxx()` method on `sc`:**
   ```java
   int num = sc.nextInt();
   ```
*(Good Practice: Call `sc.close();` at the end when you are completely done reading input.)*

---

## 3. Complete `Scanner` Methods Reference Table

| No. | Return Type | Method Signature | What It Reads |
| :---: | :--- | :--- | :--- |
| **1** | `byte` | `sc.nextByte()` | Reads a `byte` integer |
| **2** | `short` | `sc.nextShort()` | Reads a `short` integer |
| **3** | `int` | `sc.nextInt()` | Reads an `int` integer |
| **4** | `long` | `sc.nextLong()` | Reads a `long` integer |
| **5** | `float` | `sc.nextFloat()` | Reads a `float` decimal |
| **6** | `double` | `sc.nextDouble()` | Reads a `double` decimal |
| **7** | `boolean` | `sc.nextBoolean()` | Reads `true` or `false` |
| **8** | `String` | `sc.next()` | Reads a **single word** (stops at space/whitespace) |
| **9** | `String` | `sc.nextLine()` | Reads an **entire line** including spaces (stops at Enter `\n`) |
| **10** | `char` | `sc.next().charAt(0)` | Reads a word via `next()` and picks its first character at index `0` |

---

## 4. Practical Implementation in Eclipse

### Example 1: Reading Two Numbers (`methods/Read.java`)
* **Package:** `methods`
* **File:** `Read.java`

```java
package methods;

import java.util.Scanner;

public class Read {
	public static void main(String[] args) {
		Scanner sc = new Scanner(System.in);

		int num1 = sc.nextInt();
		int num2 = sc.nextInt();

		System.out.println(num1 + num2);

		sc.close();
	}
}
```
* **Sample Input:** `15` *(Enter)* `25` *(Enter)*
* **Output:**
```text
40
```

---

### Example 2: Mixing `nextInt()` / `nextFloat()` with `nextLine()` (`methods/Personal.java`)
Your Eclipse project shows the **exact solution** to the famous `Scanner` newline buffer bug (`sc.nextLine();` right after `sc.nextFloat();`):

* **Package:** `methods`
* **File:** `Personal.java`

```java
package methods;

import java.util.Scanner;

public class Personal {
	public static void print() {
		Scanner sc = new Scanner(System.in);

		System.out.print("Enter your name: ");
		String str = sc.next();

		System.out.print("Enter your age: ");
		int age = sc.nextInt();

		System.out.print("Enter your height: ");
		float hgt = sc.nextFloat();

		// Consumes the leftover Enter (\n) left in the buffer by nextFloat()!
		sc.nextLine();

		System.out.println("Enter your college Name:");
		String clg = sc.nextLine();

		System.out.println("Your details are:");
		System.out.println(str + " , " + age + " , " + hgt + " , " + clg);

		sc.close();
	}

	public static void main(String[] args) {
		print();
	}
}
```

---

## 5. Common Mistakes & Traps

1. **The `nextLine()` Skip Bug (Very Common!):**
   * `nextInt()`, `nextDouble()`, `nextFloat()`, and `next()` read only the token—leaving the **Enter key (`\n`)** sitting in the input buffer.
   * If you immediately call `sc.nextLine()`, it consumes that leftover `\n` and returns `""` without letting the user type!
   * **Fix:** Add one extra `sc.nextLine();` to clear the buffer before reading the actual line.
2. **Looking for `sc.nextChar()`:**
   * `Scanner` has **no `nextChar()` method**. Always use `sc.next().charAt(0)`.
3. **Entering wrong data type at runtime:**
   * Typing `"hello"` when `sc.nextInt()` is waiting throws **`java.util.InputMismatchException`**.
4. **Calling `Scanner` methods statically (`Scanner.nextInt()`):**
   * `nextInt()` is **non-static**, so it must be called on a `Scanner` object (`sc.nextInt()`).

---

## 🎯 Interview Questions & Answers

**Q1. Why is there no `nextChar()` method in the `Scanner` class, and how do we read a `char`?**
> `Scanner` reads input tokens as `String`s and does not define a `nextChar()` method. To read a single character, we read a word using `sc.next()` and extract the character at index `0` using `.charAt(0)`: `char ch = sc.next().charAt(0);`.

**Q2. What is the difference between `sc.next()` and `sc.nextLine()`?**
> * `sc.next()` reads only up to the **first space** (single word). Typing `"Rahul Sharma"` captures only `"Rahul"`.
> * `sc.nextLine()` reads the **entire line including spaces** until Enter (`\n`) is pressed, capturing `"Rahul Sharma"`.

**Q3. Famous Interview Bug: What happens when you call `sc.nextLine()` immediately after `sc.nextInt()`?**
> `sc.nextInt()` reads the integer but leaves the trailing newline (`\n`) from pressing Enter inside the input buffer. The following `sc.nextLine()` immediately reads that leftover `\n` and returns an empty string `""` without waiting for user input. Adding a dummy `sc.nextLine();` clears the buffer.

**Q4. What exception occurs if the user enters `"abc"` when `sc.nextInt()` is expecting an integer?**
> The JVM throws **`java.util.InputMismatchException`** at runtime.

**Q5. Which package contains the `Scanner` class, and what does `System.in` represent?**
> `Scanner` belongs to **`java.util`**, and `System.in` represents the **standard input stream** (keyboard).

# 📌 Topic 25.1: Control Flow — Decision-Making Statements (`if-else` & `switch`)

## 1. What is Control Flow?
Normally, Java executes code **sequentially from top to bottom**, one line after another. **Decision-making statements** let your program choose which block of code to execute based on conditions at runtime.

```mermaid
flowchart TD
    DEC["Decision-Making Statements"] --> IF["1. if Family<br/>(Boolean conditions / ranges)"]
    DEC --> SW["2. switch Statement<br/>(Exact value matching)"]
    IF --> I1["if (condition)"]
    IF --> I2["if - else"]
    IF --> I3["if - else if - else ladder"]
    IF --> I4["Nested if"]
```

---

## 2. The `if` Statement Family

### A. Simple `if` & `if-else`
* The condition inside `if (...)` **must strictly evaluate to a `boolean`** (`true` or `false`).
```java
if (age >= 18) {
	System.out.println("You can vote!");
} else {
	System.out.println("You are not eligible.");
}
```

### B. `if - else if - else` Ladder (`decision/Task1.java`)
Used when checking **multiple mutually exclusive conditions** from top to bottom. The **first** `true` block runs, and all remaining blocks are skipped.

* **Package:** `decision` *(From your Eclipse project)*
* **File:** `Task1.java`

```java
package decision;

public class Task1 {

	public static void checkDivisibility(int num) {
		// Check combined condition FIRST, before individual 5 or 11 checks!
		if (num % 5 == 0 && num % 11 == 0) {
			System.out.println("Number is divisible by 5 and 11");
		} else if (num % 5 == 0) {
			System.out.println("Number is divisible by 5.");
		} else if (num % 11 == 0) {
			System.out.println("Number is divisible by 11.");
		} else {
			System.out.println("Number is not divisible by 5 and 11");
		}
	}

	public static void main(String[] args) {
		checkDivisibility(55); // Output: Number is divisible by 5 and 11
		checkDivisibility(45); // Output: Number is divisible by 5.
	}
}
```

### C. Classic Condition Example: Leap Year (`problems/LeapYear.java`)
* **Rule:** A year is a leap year if it is divisible by `400`, **OR** (divisible by `4` AND **not** divisible by `100`).
  *(For example, `2100` is divisible by `4`, but NOT a leap year because it is divisible by `100` and not `400`!)*

* **Package:** `problems` *(From your Eclipse project)*
* **File:** `LeapYear.java`

```java
package problems;

public class LeapYear {

	public static void Leap(int year) {
		if (year % 400 == 0 || (year % 4 == 0 && year % 100 != 0)) {
			System.out.println(year + " is a Leap year.");
			return;
		}
		System.out.println(year + " is not a Leap year.");
	}

	public static void main(String[] args) {
		Leap(2100); // Output: 2100 is not a Leap year.
		Leap(2024); // Output: 2024 is a Leap year.
	}
}
```

---

## 3. The `switch` Statement
Used when comparing **one variable/expression** against multiple fixed constant values—much cleaner than a long `if-else-if` ladder.

```mermaid
flowchart TD
    EXP["Evaluate switch(expression)"] --> C1{"Matches case 1?"}
    C1 -- "Yes" --> B1["Execute Case 1 -> break exits switch"]
    C1 -- "No" --> C2{"Matches case 2?"}
    C2 -- "Yes" --> B2["Execute Case 2 -> break exits switch"]
    C2 -- "No" --> DEF["Execute default block"]
```

### Rules of `switch`
1. **Allowed Data Types:** `byte`, `short`, `char`, `int`, **`String`** (Java 7+), **`enum`**, and wrapper types (`Byte`, `Short`, `Character`, `Integer`).
2. **Disallowed Data Types:** **`long`, `float`, `double`, and `boolean`** are **NOT allowed** in `switch` (Compile-Time Error).
3. **Constant Cases Only:** Every `case` label must be a compile-time constant (literal or `final` constant) with **no duplicates**.
4. **The `break` Fall-Through Rule:** Without `break;`, execution **falls through** into the next `case` block automatically even if its label doesn't match!
5. **`default` Block:** Runs if no `case` matches (optional; usually placed last).

### Practical Example (`decision/Switch.java` Concept)
```java
package decision;

public class SwitchDemo {

	public static void task(int choice) {
		switch (choice) {
		case 1:
			System.out.println("Account Balance Check");
			break;
		case 2:
			System.out.println("Cash Withdrawal");
			break;
		case 3:
			System.out.println("Deposit Cash");
			break;
		default:
			System.out.println("Invalid choice.");
		}
	}

	public static void main(String[] args) {
		task(2); // Output: Cash Withdrawal
	}
}
```

*(Modern Java 14+ Switch Expression Tip: Using arrow syntax `case 1 -> System.out.println("Balance");` automatically prevents fall-through without needing `break;`!)*

---

## 4. `if-else-if` vs. `switch` Comparison

| Feature | `if - else if - else` | `switch` |
| :--- | :--- | :--- |
| **Conditions Tested** | Relational (`<`, `>`, `<=`), ranges (`10` to `100`), logical (`&&`, `||`) | **Equality (`==` / `.equals()`) against fixed constants only** |
| **Data Types Supported** | Any `boolean` expression | `byte`, `short`, `char`, `int`, `String`, `enum` |
| **Fall-Through Behavior** | No fall-through (only matching block runs) | Falls through without `break;` |

---

## 🎯 Interview Questions & Answers

**Q1. Which data types are allowed and NOT allowed in a Java `switch` statement?**
> * **Allowed:** `byte`, `short`, `char`, `int` (plus their Wrapper classes), `String`, and `enum`.
> * **Not Allowed:** `long`, `float`, `double`, and `boolean` (causes a Compile-Time Error).

**Q2. What happens if you forget `break;` inside a `switch` `case`?**
> **Fall-through occurs!** Once a matching `case` executes, Java continues running all subsequent `case` statements below it until it hits a `break;` or the closing `}` of the `switch`.

**Q3. What happens if you write `if (x = 5)` in Java?**
> In C/C++ it compiles, but in **Java** it throws a **Compile-Time Error** (`int cannot be converted to boolean`) because `if` strictly requires a `boolean` result. *(Trap: `if (flag = true)` compiles because assigning a `boolean` returns a `boolean`!)*

**Q4. In `Task1.java`, why must `if (num % 5 == 0 && num % 11 == 0)` come BEFORE `else if (num % 5 == 0)`?**
> Because `55 % 5 == 0` is also `true`! If `num % 5 == 0` came first, `55` would stop at the first `else if` and never reach the combined check. Always put the **most specific** condition at the top of an `if-else-if` ladder.

# 📌 Topic 25.2: Control Flow — Looping Statements (`for`, `while`, `do-while`) & Number Programs

## 1. What is a Loop?
> **Loop:** A control structure that repeatedly executes a block of code as long as a given boolean condition remains `true`.

Every standard loop has **3 core parts**:
1. **Initialization** *(starting value, e.g., `int i = 1;`)*
2. **Condition** *(checked every iteration; stops loop when `false`)*
3. **Update** *(increment/decrement, e.g., `i++`, to move toward termination)*

---

## 2. The 3 Loops Compared

| Feature | `while` Loop | `do-while` Loop | `for` Loop |
| :--- | :--- | :--- | :--- |
| **Type** | **Entry-Controlled** (checks condition *before* body) | **Exit-Controlled** (checks condition *after* body) | **Entry-Controlled** (checks condition *before* body) |
| **Minimum Executions** | **0 times** (if condition is initially `false`) | **At least 1 time** (even if condition is `false`) | **0 times** |
| **Semicolon `;` After Condition?** | ❌ No | ✅ **Mandatory** (`while (cond);`) | ❌ No |
| **Best Use Case** | When number of iterations is **unknown** (e.g., digit extraction `while (num > 0)`) | **Menu-driven / repeat-prompt** programs (`Do you want to continue? Y/N`) | When number of iterations is **known** (`1` to `n`, arrays) |

```mermaid
flowchart LR
    subgraph W ["while (Entry-Controlled)"]
        WC{"Condition?"} -- "true" --> WB["Run Body & Update"] --> WC
        WC -- "false" --> WE["Exit Loop"]
    end
    subgraph DW ["do-while (Exit-Controlled)"]
        DWB["Run Body (At least once)"] --> DWC{"Condition?"}
        DWC -- "true" --> DWB
        DWC -- "false" --> DWE["Exit Loop"]
    end
```

### `break` vs. `continue`
* **`break;`:** **Immediately terminates** the entire loop and jumps to the line after the loop.
* **`continue;`:** **Skips only the current iteration** and jumps directly to the next iteration (update/condition check).

---

## 3. Practical Loops from Your Eclipse Project (`looping/` Package)

### Example 1: `do-while` Repeat Prompt (`looping/ApologySheela.java`)
* **Package:** `looping`
* **File:** `ApologySheela.java`

```java
package looping;

import java.util.Scanner;

public class ApologySheela {

	public static void enhancedsorryprinting() {
		Scanner sc = new Scanner(System.in);
		char ch;
		// Runs at least once, then asks user whether to repeat
		do {
			System.out.println("Sorry sheela");
			System.out.print("Repeat? (Y/N): ");
			ch = sc.next().charAt(0);
		} while (ch == 'Y' || ch == 'y');

		System.out.println("Love you.");
		sc.close();
	}

	public static void main(String[] args) {
		enhancedsorryprinting();
	}
}
```

---

### Example 2: Prime Number & Prime Range (`looping/Prime.java`)
* **Why check only up to $\sqrt{n}$ (`Math.sqrt(n)`)?** Because if $n$ has any factor larger than $\sqrt{n}$, its pair factor must be smaller than or equal to $\sqrt{n}$—saving massive loop iterations!
* **Important Edge Case:** Numbers `< 2` (`0`, `1`, negatives) are **NOT prime**.

* **Package:** `looping`
* **File:** `Prime.java`

```java
package looping;

public class Prime {

	static boolean isPrime(int n) {
		if (n < 2) {
			return false;
		}
		for (int i = 2; i <= Math.sqrt(n); i++) {
			if (n % i == 0) {
				return false; // Found a divisor -> not prime
			}
		}
		return true;
	}

	static void Range(int start, int end) {
		for (int n = start; n <= end; n++) {
			if (isPrime(n)) {
				System.out.print(n + " ");
			}
		}
	}

	public static void main(String[] args) {
		Range(1, 20); // Output: 2 3 5 7 11 13 17 19
	}
}
```

---

### Example 3: Factorial (Loop vs. Recursion) & Fibonacci (`looping/`)
* **Recursion** is when a method calls itself with a smaller input until reaching a **base case** (`n == 0 || n == 1`).

```java
package looping;

public class FactorialAndFib {

	// Iterative Factorial
	public static int factLoop(int num) {
		int fact = 1;
		for (int i = num; i >= 1; i--) {
			fact *= i;
		}
		return fact;
	}

	// Recursive Factorial (from Programming/Factorial.java)
	public static int factRecursive(int n) {
		if (n == 0 || n == 1) {
			return 1; // Base case stops recursion
		}
		return n * factRecursive(n - 1);
	}

	// Fibonacci Series: 0, 1, 1, 2, 3, 5, 8...
	public static void fib(int terms) {
		int a = 0, b = 1;
		for (int i = 0; i < terms; i++) {
			System.out.print(a + " ");
			int next = a + b;
			a = b;
			b = next;
		}
	}

	public static void main(String[] args) {
		System.out.println("5! = " + factLoop(5)); // 120
		fib(7);                                   // 0 1 1 2 3 5 8
	}
}
```

---

### Example 4: Digit Extraction — Reverse, Palindrome & Armstrong (`Programming/`)

> **Golden Digit Extraction Pattern:**
> 1. Get last digit: `int digit = n % 10;`
> 2. Remove last digit: `n /= 10;`
> 3. **Save `int original = n;`** before the loop if you need to compare against the original number afterward! *(Note: In your Eclipse `Programming/Palindrome.java`, `n` became `0` at the end, so `rev == n` returned `false` for `121`! Saving `original = n` fixes it.)*

```java
package Programming;

public class NumberLogicDemo {

	// 1. Reverse & Palindrome Check (Fixed by saving original)
	public static boolean isPalindrome(int n) {
		int original = n; // Must save original before loop reduces n to 0!
		int rev = 0;
		while (n > 0) {
			int digit = n % 10;
			rev = rev * 10 + digit;
			n /= 10;
		}
		return rev == original;
	}

	// 2. Armstrong Number (e.g., 153 = 1^3 + 5^3 + 3^3)
	public static boolean isArmstrong(int n) {
		int original = n, temp = n, digits = 0, sum = 0;
		while (temp > 0) {
			digits++;
			temp /= 10;
		}
		temp = original;
		while (temp > 0) {
			int digit = temp % 10;
			sum += (int) Math.pow(digit, digits);
			temp /= 10;
		}
		return sum == original;
	}

	public static void main(String[] args) {
		System.out.println("121 Palindrome? " + isPalindrome(121)); // true
		System.out.println("153 Armstrong?  " + isArmstrong(153));  // true
	}
}
```

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between `while` and `do-while`?**
> `while` is **entry-controlled** (checks the condition first, so the body may run `0` times). `do-while` is **exit-controlled** (runs the body first and checks the condition at the end, guaranteeing **at least 1 execution**).

**Q2. What is the difference between `break` and `continue`?**
> * `break` **exits the loop completely**.
> * `continue` **skips the rest of the current iteration** and moves straight to the next iteration.

**Q3. How do you write an infinite loop using `for` and `while`?**
> * `while (true) { ... }`
> * `for (;;) { ... }` *(both condition and update are optional in a `for` header; an empty condition defaults to `true`)*.

**Q4. Why is `1` NOT a prime number, and why do we loop up to `Math.sqrt(n)` when checking primes?**
> By definition, a prime number has **exactly two distinct positive divisors** (`1` and itself)—`1` has only one divisor. Looping up to `Math.sqrt(n)` works because if `n` has a factor larger than $\sqrt{n}$, it must pair with a factor smaller than or equal to $\sqrt{n}$.

**Q5. What is a common bug when writing a Palindrome or Armstrong number program?**
> Forgetting to store `int original = n;` before modifying `n /= 10;` in the `while` loop. By the end of the loop, `n` becomes `0`, causing `rev == n` to fail!

# 📌 Topic 25.3: Arrays in Java (`1D`, `2D` & Heap Memory Model)

## 1. Core Concept & Characteristics
> **Array:** A **fixed-size, indexed container object** in Java that stores a collection of **homogeneous (same data type)** elements in contiguous memory inside the **Heap Area**.

### Key Characteristics of Java Arrays
1. **Arrays Are Objects:** Every array (`int[]`, `String[]`) is created dynamically in **Heap** using `new` and implicitly inherits **`java.lang.Object`**.
2. **Homogeneous Only:** An `int[]` stores only `int` values (or values that implicitly widen to `int` like `byte`, `short`, `char`).
3. **Fixed Size:** Once created (`new int[5]`), its size **cannot grow or shrink**.
4. **Zero-Based Indexing:** Valid indices run from **`0` to `arr.length - 1`**. Accessing `arr[-1]` or `arr[arr.length]` throws **`ArrayIndexOutOfBoundsException`** at runtime.
5. **Automatic Default Values:** `new int[5]` fills slots with `0` (`0.0` for `double`, `false` for `boolean`, `'\u0000'` for `char`, `null` for objects).
6. **`arr.length` vs. `str.length()`:**
   * Arrays use a `final` **variable** (`arr.length`) — *no parentheses*.
   * `String` uses a **method** (`str.length()`) — *with parentheses*.

---

## 2. 1D Array Heap Memory Model

```java
int[] a = new int[3];
a[0] = 10; a[1] = 20; a[2] = 30;
```

```mermaid
flowchart LR
    STACK["Stack Memory<br/>int[] a = 0x100"] --> HEAP["Heap Array Object (0x100)<br/>length = 3<br/>[ index 0: 10 | index 1: 20 | index 2: 30 ]"]
```

---

## 3. Practical Implementation in Eclipse (`array/` Package)

### Example 1: Array Traversal, Sum & Reverse (`array/ReverseArray.java`)
Your Eclipse project demonstrates two classic array-reversal techniques—creating a reversed copy (`reverse1`) vs. **in-place two-pointer swapping** (`reverse2`):

* **Package:** `array`
* **File:** `ReverseArray.java`

```java
package array;

import java.util.Arrays;

public class ReverseArray {

	// Approach 1: Create a new array and copy elements backward
	public static int[] reverse1(int[] arr) {
		int[] nums = new int[arr.length];

		for (int i = arr.length - 1, j = 0; i >= 0; i--, j++) {
			nums[j] = arr[i];
		}
		return nums;
	}

	// Approach 2 (Optimal O(1) space): Two-pointer in-place swap
	public static void reverse2(int[] nums) {
		int i = 0, j = nums.length - 1;
		while (i < j) {
			int temp = nums[i];
			nums[i] = nums[j];
			nums[j] = temp;
			i++;
			j--;
		}
	}

	public static void main(String[] args) {
		int[] arr = { 1, 2, 3, 4, 5, 6, 7 };
		System.out.println("Original : " + Arrays.toString(arr));
		System.out.println("Copy Rev : " + Arrays.toString(reverse1(arr)));
		reverse2(arr);
		System.out.println("In-Place : " + Arrays.toString(arr));
	}
}
```
* **Output:**
```text
Original : [1, 2, 3, 4, 5, 6, 7]
Copy Rev : [7, 6, 5, 4, 3, 2, 1]
In-Place : [7, 6, 5, 4, 3, 2, 1]
```

### Example 2: Min, Max & Bubble Sort (`Array1DDemo.java`)
```java
package array;

import java.util.Arrays;

public class Array1DDemo {
	public static void main(String[] args) {
		int[] nums = { 22, 5, 88, 9, 14 };

		// 1. Find Max & Min
		int max = nums[0], min = nums[0];
		for (int val : nums) {
			if (val > max) max = val;
			if (val < min) min = val;
		}
		System.out.println("Max: " + max + " | Min: " + min);

		// 2. Bubble Sort (Ascending)
		for (int i = 0; i < nums.length - 1; i++) {
			for (int j = 0; j < nums.length - 1 - i; j++) {
				if (nums[j] > nums[j + 1]) {
					int temp = nums[j];
					nums[j] = nums[j + 1];
					nums[j + 1] = temp;
				}
			}
		}
		System.out.println("Sorted: " + Arrays.toString(nums));
	}
}
```

---

## 4. 2D & Jagged Arrays
* A **2D array** in Java is an **array of 1D arrays** (`int[][] matrix = new int[rows][cols];`).
* **Jagged Array:** A 2D array where each row can have a **different column length**:
  ```java
  int[][] jagged = new int[2][];
  jagged[0] = new int[2]; // Row 0 has 2 columns
  jagged[1] = new int[4]; // Row 1 has 4 columns
  ```

```java
package array;

public class Array2DDemo {
	public static void main(String[] args) {
		int[][] matrix = {
			{ 10, 20, 30 },
			{ 40, 50, 60 },
			{ 70, 80, 90 }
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

## 🎯 Interview Questions & Answers

**Q1. What happens if you write `int[] arr = new int[-3];`?**
> It compiles without error (`-3` is a valid `int`), but at runtime the JVM throws **`java.lang.NegativeArraySizeException`**.

**Q2. What happens if you print an array reference directly (`System.out.println(arr);`)?**
> Arrays do not override `Object.toString()`, so it prints the internal type code + `@` + hex hashCode (for example, **`[I@2f92e0f4`**). Use **`Arrays.toString(arr)`** to print readable elements!

**Q3. Can an array store heterogeneous objects in Java?**
> **Yes, if you declare an `Object[]` array!** Since every class extends `Object`, `Object[] data = {"Java", 101, 99.5, true};` works via Upcasting.

**Q4. Can we resize an array after it is created?**
> **No.** Arrays have a fixed length. If you need a dynamically resizing container, create a new larger array and copy elements (`Arrays.copyOf`) or use **`ArrayList`**.
# 📌 Topic 26: Object-Oriented Fundamentals — Objects, Classes & Blueprints

## 1. What is an Object?
> **Object:** A physical block of memory allocated inside the **Heap Area** at runtime that stores a heterogeneous collection of variables (**state**) and methods (**behavior**). Every object has its own unique **Reference (Memory Address)**.

* **Why do we need Objects?** To represent **real-world entities** (such as a Phone, Book, Student, or Pen) inside software.
* **Key Rule:** Any real-world entity that has **States (Properties)** and **Behaviors (Actions)** is modeled as an **Object**.

---

## 2. Real World vs. Software World Mapping

### Example 1: `Phone` Entity
In the real world, a phone has hardware properties and actions. In software, properties become **Variables** and actions become **Methods** stored together inside a single Heap object (`0x1`):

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

---

### Example 2: `Book` Entity — Multiple Heterogeneous Objects
An object stores **heterogeneous data** (different data types like `String` and `double` bundled together). Every individual book gets its own separate memory block in the Heap:

| Real-World Entity | Software World (Heap Object) | Reading Object Properties |
| :--- | :--- | :--- |
| **Book 1**<br/>Title: *Harry Potter* (`HP`)<br/>Author: `JD`<br/>Price: `2500.00` | **Address: `0x1`**<br/>`title` = `"HP"`<br/>`author` = `"JD"`<br/>`price` = `2500.00` | `0x1.title` $\rightarrow$ `HP`<br/>`0x1.author` $\rightarrow$ `JD`<br/>`0x1.price` $\rightarrow$ `2500.00` |
| **Book 2**<br/>Title: *Sheela Ki Jawani* (`SKJ`)<br/>Author: *Atharva Deshmukh* (`AD`)<br/>Price: `4000.00` | **Address: `0x2`**<br/>`title` = `"SKJ"`<br/>`author` = `"AD"`<br/>`price` = `4000.00` | `0x2.title` $\rightarrow$ `SKJ`<br/>`0x2.author` $\rightarrow$ `AD`<br/>`0x2.price` $\rightarrow$ `4000.00` |
| **Book 3**<br/>Title: *Shakila Ki Prem Katha* (`SKP`)<br/>Author: `Sheela`<br/>Price: `1000.00` | **Address: `0x3`**<br/>`title` = `"SKP"`<br/>`author` = `"Sheela"`<br/>`price` = `1000.00` | `0x3.title` $\rightarrow$ `SKP`<br/>`0x3.author` $\rightarrow$ `Sheela`<br/>`0x3.price` $\rightarrow$ `1000.00` |

---

## 3. Blueprint & The Role of `class`
> **Blueprint:** A logical design template that defines **what** an object will contain before any object is actually created—including its variables (names and data types) and its methods (behaviors).

### Rule for Creating an Object
1. If a blueprint **already exists** $\rightarrow$ directly create an object from it.
2. If a blueprint **does NOT exist** $\rightarrow$ **first create the blueprint** using the **`class`** keyword, then create objects from it.

### Dual Purpose of a `class` in Java
1. **Execution Container:** Provides `main()` to run a Java program.
2. **Object Blueprint:** Serves as a template for creating real-world objects (such as `class Book`, `class Pen`, `class Student`).

---

## 4. `class` vs. Object Comparison

| Feature | `class` (Blueprint) | Object (Instance) |
| :--- | :--- | :--- |
| **Nature** | **Logical entity** (design / template) | **Physical entity** (occupies actual RAM) |
| **Memory Allocation** | **Zero memory** allocated for objects when defining a class | **Memory is allocated** in the **Heap Area** on creation |
| **How Created** | Defined using the `class` keyword | Created using the `new` operator + Constructor |
| **Multiplicity** | Defined **once** as a template | **Any number of objects** can be created from one class |
| **Real-World Analogy** | Architectural plan of a house | Actual built houses constructed from that plan |

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between a Class and an Object in simple words?**
> A **class** is a logical blueprint or template (like a house design plan) that takes no object memory on its own. An **object** is a real, physical instance created from that blueprint (like the built house) that occupies memory in the **Heap Area** and holds actual data.

**Q2. Why is an Object called a "heterogeneous collection of data" whereas an Array is "homogeneous"?**
> An Array can only store elements of the **same data type** (e.g., all `int`s). An Object bundles together variables of **different data types** (for example, a `Book` object combines `String title`, `String author`, and `double price` in one unit).

**Q3. Can we create an object in Java without a `class`?**
> **No.** Every object in Java must be instantiated from a `class` blueprint so the JVM knows how much Heap memory to allocate and what variables and methods belong to it.

**Q4. Does creating a `class` allocate memory for its instance variables?**
> **No.** Defining a `class` only describes the blueprint. Memory for an object's instance variables is allocated in the **Heap Area** only when an object is created using `new`.
# 📌 Topic 27: Object Creation (`new` Operator), Constructors & Reference Variables

## 1. Two-Step Process to Create an Object
1. **Define a `class`** (or use an existing predefined/user-defined class).
2. **Instantiate an object** using the **`new` operator** followed by a **Constructor call**:
   ```java
   new ClassName();
   // ▲      ▲
   // │      └── Constructor Calling Statement
   // └───────── Unary 'new' Operator
   ```

---

## 2. Deep Dive: `new` Operator & Constructor

### A. The `new` Operator
* It is a **unary operator** in Java.
* Performs **Runtime Memory Allocation** by creating a fresh memory block (Object) inside the **Heap Area** during program execution.
* **Return Value:** Returns the **Reference (Memory Address)** of that newly created Heap object (for example, `Book@2f92e0f4`).

### B. The Constructor Call (`ClassName()`)
* A constructor is a special member whose **name strictly matches the `ClassName`**.
* It runs automatically when `new ClassName()` executes to initialize the newly created object.

```java
// Step 1: Blueprint Class
class Book {
}

// Step 2: Object Creation
public class Test {
	public static void main(String[] args) {
		// Creates a Book object in Heap and prints its reference (e.g., Book@15db9742)
		System.out.println(new Book());
	}
}
```

> **Important Rules:**
> 1. You can create an object of a class **inside the same class** or **inside a different class**.
> 2. From a single class, you can create **any number of objects** (`new Book()`, `new Book()`, etc.)—each gets a distinct Heap address.

---

## 3. Reference Variable (Non-Primitive Variable)
If you only write `new Book();`, the object is created in Heap, its address is returned, and then lost—you have no way to refer back to that object! To save and reuse the object's address, store it in a **Reference Variable**.

> **Reference Variable:** A non-primitive variable declared with a class type (`Book b1`) that stores the **memory address (reference)** of an object in Heap memory.

### Syntax & Memory Diagram (Stack $\rightarrow$ Heap)
```java
Book b1 = new Book();
// ▲  ▲       ▲
// │  │       └── Allocates Object in Heap (e.g., 0x1) & returns 0x1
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

## 4. Two Important Reference Scenarios (Interview Traps)

### Scenario A: Two Separate Objects vs. Two References to the Same Object
```java
// Case 1: Two SEPARATE objects in Heap (0x1 and 0x2)
Book b1 = new Book();
Book b2 = new Book();
System.out.println(b1 == b2); // false (different Heap addresses)

// Case 2: Two references pointing to the SAME object (both hold 0x1)
Book b3 = b1;
System.out.println(b1 == b3); // true (same Heap address!)
```

### Scenario B: `null` Reference & Anonymous Object
* **Unassigned / `null` Reference:** `Book b = null;` means `b` currently points to **no object** in Heap. Printing `b` displays `null`, but trying to access a member (`b.title`) throws **`NullPointerException`** at runtime.
* **Anonymous Object:** `new Book();` without storing it in a variable. Useful only for a one-time single action, after which the object becomes unreachable and is cleaned up by the Garbage Collector.

---

## 🎯 Interview Questions & Answers

**Q1. What exactly happens in memory when `Book b1 = new Book();` executes?**
> 1. `new Book()` allocates a fresh memory block in the **Heap Area** for the `Book` object.
> 2. All **non-static variables** of `Book` are loaded inside that Heap object with their default values.
> 3. The `Book()` constructor executes to initialize the object.
> 4. The `new` operator returns the Heap memory address (`0x1`), which gets stored inside `b1` in **Stack Memory**.

**Q2. What is an Anonymous Object in Java? When would you use it?**
> Creating an object with `new Book();` without assigning it to a reference variable creates an **Anonymous Object**. It is useful when you only need to use an object **once** (for a single method call), after which it immediately becomes eligible for Garbage Collection.

**Q3. Where are Reference Variables stored in memory—Stack or Heap?**
> * A **local reference variable** declared inside a method (like `Book b1` inside `main()`) is stored in **Stack Memory**, while the actual object it points to lives in **Heap Memory**.
> * A **global reference variable** declared inside a class lives inside the Heap object (or Static Pool Area if `static`).

**Q4. If `Book b1 = new Book();` and `Book b2 = b1;`, how many objects exist in Heap memory?**
> **Only ONE object** exists in Heap memory (`0x1`), and **two reference variables** (`b1` and `b2`) in Stack memory point to that exact same object.
# 📌 Topic 28: Non-Static (Instance) Variables & Practical `Pen` Task

## 1. Core Concept & Syntax
> **Non-Static Variable (Instance / Object Variable):** A global variable declared directly inside a class body (outside all methods) **without** the `static` keyword.

### Syntax
```java
class Demo {
	datatype identifier; // Declared inside class body, without 'static'
}
```

---

## 2. The 5 Characteristics of Non-Static Variables
1. **Allocated Inside the Object:** Memory is created **inside the Heap object** every time `new` executes—which is why they are called **Object Variables** or **Instance Variables**.
2. **Cannot Be Accessed Without an Object:** Accessing a non-static variable directly inside a `static` method (like `main()`) without an object reference throws a **Compile-Time Error** (`non-static variable cannot be referenced from a static context`).
3. **Separate Copy Per Object:** Every object gets its **own independent copy**. Updating `p1.price` does **not** change `p2.price`.
4. **Automatic Default Initialization:** If not assigned explicitly, the JVM assigns default values (`null` for objects/`String`, `0` for integers, `0.0` for decimals, `false` for `boolean`, `'\u0000'` for `char`).
5. **Accessed via Object Reference:** From outside (such as `main()`), read or update them using `refVar.variableName`.

### Multi-Object Heap Memory Visualization
```java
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

## 3. Practical Implementation in Eclipse: `Pen` Task

**Task:** Design a blueprint for a `Pen` object having properties `type`, `colour`, and `price`. Create **3 objects** of `Pen`, initialize each object's variables, and print all properties.

### File 1: Blueprint Class (`object/Pen.java`)
* **Package:** `object`
* **File:** `Pen.java`

```java
package object;

public class Pen {

	// Non-static (Instance) variables -> each Pen object gets its own copy
	String type;
	String colour;
	double price;
}
```

### File 2: Driver Class (`object/PenDriver.java`)
* **Package:** `object`
* **File:** `PenDriver.java`

```java
package object;

public class PenDriver {

	public static void main(String[] args) {
		// Step 1: Create 3 independent Pen objects in Heap
		Pen p1 = new Pen();
		Pen p2 = new Pen();
		Pen p3 = new Pen();

		// Step 2: Initialize properties for Pen 1
		p1.type = "ball";
		p1.colour = "black";
		p1.price = 10;

		// Step 3: Initialize properties for Pen 2
		p2.type = "gel";
		p2.colour = "red";
		p2.price = 20;

		// Step 4: Initialize properties for Pen 3
		p3.type = "ball";
		p3.colour = "blue";
		p3.price = 100;

		// Step 5: Print properties of all 3 objects
		System.out.println(p1.type);
		System.out.println(p1.colour);
		System.out.println(p1.price);
		System.out.println("========================");

		System.out.println(p2.type);
		System.out.println(p2.colour);
		System.out.println(p2.price);
		System.out.println("========================");

		System.out.println(p3.type);
		System.out.println(p3.colour);
		System.out.println(p3.price);
		System.out.println("========================");
	}
}
```

### Output
```text
ball
black
10.0
========================
gel
red
20.0
========================
ball
blue
100.0
========================
```

---

## 4. Drawback of Manual Initialization
Notice in `PenDriver.java` that initializing just 3 objects took 9 separate lines (`p1.type = ...`, `p1.colour = ...`). If a class has 10 properties and you create 100 objects, manual initialization becomes repetitive and easy to forget.
**Solution:** Use **Constructors** (covered in the next topic) to initialize all properties in a single line at the moment of object creation!

---

## 🎯 Interview Questions & Answers

**Q1. Why are Non-Static variables called "Instance Variables" whereas Static variables are called "Class Variables"?**
> * **Non-static variables** get a **separate memory copy inside every instance (object)** created with `new`. Modifying `p1.price` does not affect `p2.price`.
> * **Static variables** have **only one shared copy** for the entire class—changing a static variable affects the whole class.

**Q2. What happens if you create two objects `Pen p1 = new Pen();` and `Pen p2 = new Pen();`, set `p1.price = 20;`, and then print `p2.price`?**
> It prints **`0.0`**, because `p1` and `p2` point to two completely separate Heap objects, and `p2.price` still holds its JVM-assigned default value (`0.0`).

**Q3. Why does accessing a non-static variable directly inside `main()` (without `p1.`) cause a Compile-Time Error?**
> Because `main()` is `static` and runs without any object context, whereas non-static variables only exist inside Heap objects created via `new`.

**Q4. What is the drawback of initializing object variables manually one by one (`p1.type = ...; p1.price = ...;`)?**
> It creates repetitive boilerplate code and risks leaving fields uninitialized at their default values (`null` / `0`). Parameterized constructors solve this cleanly at object creation time.
# 📌 Topic 29: Constructors — Default vs. Programmer-Defined

## 1. What is a Constructor?
> **Constructor:** A special **non-static member (initializer)** of a class that executes automatically when an object is created using `new`. Its main job is to **load and initialize the object's non-static (instance) variables**.

### The 3 Core Characteristics of a Constructor
1. **Non-Static Initializer:** Runs automatically during `new ClassName()` object instantiation.
2. **Exact Name Match:** The constructor's name **must strictly match** the `ClassName` (case-sensitive).
3. **No Return Type:** A constructor returns nothing—so it has **no return type, not even `void`**. *(If you add `void`, Java treats it as a regular method instead of a constructor!)*

### Syntax & Allowed Modifiers
```java
AccessModifier ClassName() {
	// Initialization logic
}
```
* **Allowed Access Modifiers:** `public`, `protected`, `default` (no keyword), `private`.
* **Illegal Non-Access Modifiers:** `static`, `final`, and `abstract` are **never allowed** on constructors (Compile-Time Error).

---

## 2. Classification of Constructors

```mermaid
flowchart TD
    CON["Java Constructors"] --> DEF["1. Default Constructor<br/>(Added automatically by Compiler javac)"]
    CON --> PROG["2. Programmer-Defined Constructor<br/>(Written explicitly by Developer)"]
    PROG --> NOARG["a) No-Argument Constructor<br/>ClassName() { }"]
    PROG --> PARAM["b) Parameterized Constructor<br/>ClassName(datatype v1, datatype v2) { }"]
```

---

## 3. Default Constructor (Compiler-Generated)
> **Default Constructor:** When a programmer **does NOT write any constructor** inside a class, the Java Compiler (`javac`) automatically inserts a **no-argument constructor** during compilation.

### Key Rules of the Default Constructor
1. The compiler can **only** generate a **no-argument** constructor (never a parameterized one).
2. Its access modifier matches the class (`public` if the class is `public`; `default` otherwise), and its body contains `super();`.
3. **Crucial Rule:** The moment a programmer writes **even ONE constructor** (no-arg OR parameterized), the compiler **stops adding** the default constructor!

### Before Compilation vs. After Compilation

| Developer Source Code (`.java`) | Compiler Generated Code (`.class`) |
| :--- | :--- |
| ```java<br/>class Book {<br/>}<br/>``` | ```java<br/>class Book {<br/>    Book() {<br/>        super();<br/>    }<br/>}<br/>``` |
| ```java<br/>public class Pen {<br/>}<br/>``` | ```java<br/>public class Pen {<br/>    public Pen() {<br/>        super();<br/>    }<br/>}<br/>``` |

---

## 4. Programmer-Defined Constructors (No-Arg vs. Parameterized)

### A. No-Argument Constructor
* Written by the programmer with empty parentheses `ClassName() { ... }`.
* **Drawback:** Every object created using it gets the **exact same hardcoded values**.

### B. Parameterized Constructor
* Written by the programmer with parameters `ClassName(datatype v1, datatype v2) { ... }`.
* **Advantage:** Allows every object to be initialized with **unique, dynamic values at creation time** in a single line!

### Clean Example: No-Arg vs. Parameterized Constructor
```java
package constructor;

public class Book {
	String title;
	double price;

	// 1. Programmer-defined No-Argument Constructor
	public Book() {
		title = "Unknown";
		price = 0.0;
	}

	// 2. Programmer-defined Parameterized Constructor
	public Book(String t, double p) {
		title = t;
		price = p;
	}

	public static void main(String[] args) {
		Book b1 = new Book();                // Calls No-Arg Constructor
		Book b2 = new Book("Java", 500.0);   // Calls Parameterized Constructor

		System.out.println(b1.title + " - " + b1.price); // Unknown - 0.0
		System.out.println(b2.title + " - " + b2.price); // Java - 500.0
	}
}
```

---

## 5. Constructor vs. Method (Interview Classic)

| Feature | Constructor | Method |
| :--- | :--- | :--- |
| **Purpose** | Initializes a newly created **object** | Defines **behavior / action** of a class or object |
| **Name** | Must strictly match **`ClassName`** | Can be any valid identifier name |
| **Return Type** | **No return type** (not even `void`) | **Must** specify a return type (`void`, `int`, etc.) |
| **When Invoked** | Automatically invoked via **`new`** | Explicitly invoked by programmer (`obj.m1()`) |
| **Compiler Default** | Compiler adds a default no-arg constructor if none exist | Compiler never adds default methods |
| **Modifiers Allowed** | Only `public`, `protected`, `default`, `private` | Can also use `static`, `final`, `abstract`, etc. |

---

## 6. Common Mistakes & Traps

1. **Adding `void` to a constructor (`public void Book() { }`):**
   * Java treats it as a **normal method**, NOT a constructor!
2. **Defining ONLY a parameterized constructor and still calling `new Book()`:**
   ```java
   class Student {
       Student(String name) { }
   }
   // Student s = new Student(); // ❌ CTE! Compiler did NOT generate default Student()!
   ```
3. **Marking a constructor `static`, `final`, or `abstract`:**
   * Always causes a Compile-Time Error.

---

## 🎯 Interview Questions & Answers

**Q1. What happens if you write `public void Book() { }` inside `class Book`?**
> It compiles cleanly, because Java treats `void Book()` as a **regular non-static method** that happens to share the class name—NOT a constructor! Meanwhile, the compiler still inserts the real default constructor `Book()`.

**Q2. If you define ONLY a parameterized constructor `public Book(String title)` in `class Book`, what happens when you write `Book b = new Book();` in `main()`?**
> You get a **Compile-Time Error** (`constructor Book in class Book cannot be applied to given types`). Because you defined a constructor yourself, the compiler **no longer generates** the default no-arg constructor.

**Q3. Can a constructor be `private`? Where is it used in real-world Java?**
> **Yes!** A constructor can use `public`, `protected`, `default`, or `private`. Making a constructor `private` prevents outside classes from creating objects with `new`, which is used in the **Singleton Design Pattern** and utility classes like `java.lang.Math`.

**Q4. Can constructors be `static`, `final`, or `abstract`?**
> **No, never.** Constructors initialize object instances (so `static` is invalid), are not inherited/overridden (so `final` is meaningless), and must execute upon `new` (so `abstract` is illegal).
# 📌 Topic 30: The `this` Keyword & Object Initialization Workflow

## 1. What is the `this` Keyword?
> **`this` Keyword:** A predefined non-static reference variable available inside every constructor and non-static method that **always holds the memory address (reference) of the current object** under execution.

### Why Do We Need `this`? (The Shadowing Problem)
When a constructor's formal parameter names match the class's instance variable names (`title`, `author`, `price`), the local parameter **shadows** the instance variable:
* `title = title;` $\rightarrow$ Assigns the local parameter back to itself! The Heap object's `title` remains `null`.
* `this.title = title;` $\rightarrow$ Stores the local parameter `title` into the **current Heap object's** `title` field!

### The 2 Rules for Using `this`
1. **Same Name (Shadowing):** If the parameter (local variable) name and instance variable name are the **same**, `this.variableName` is **mandatory** to access the object's variable.
2. **Different Name:** If the parameter name and instance variable name are **different** (e.g., `String t` vs. `String title`), `title = t;` works directly without `this`.

---

## 2. Practical Implementation in Eclipse (`object/Book.java` & `object/BookDriver.java`)

### File 1: Blueprint Class (`object/Book.java`)
* **Package:** `object`
* **File:** `Book.java`

```java
package object;

public class Book {

	String title;
	String author;
	double price;

	// Parameterized constructor: 'this' distinguishes object fields from parameters
	public Book(String title, String author, double price) {
		this.title = title;
		this.author = author;
		this.price = price;
	}
}
```

### File 2: Driver Class (`object/BookDriver.java`)
* **Package:** `object`
* **File:** `BookDriver.java`

```java
package object;

public class BookDriver {

	public static void main(String[] args) {
		Book b1 = new Book("Harry potter", "JD", 2500);
		Book b2 = new Book("Sheela ki jiwani", "Atharva Deshmukh", 4000);
		Book b3 = new Book("Shakila ki Jiwani", "Sheela", 1000);

		System.out.println(b1.title);
		System.out.println(b1.author);
		System.out.println(b1.price);
		System.out.println("================================");

		System.out.println(b2.title);
		System.out.println(b2.author);
		System.out.println(b2.price);
		System.out.println("================================");

		System.out.println(b3.title);
		System.out.println(b3.author);
		System.out.println(b3.price);
		System.out.println("================================");
	}
}
```

### Output
```text
Harry potter
JD
2500.0
================================
Sheela ki jiwani
Atharva Deshmukh
4000.0
================================
Shakila ki Jiwani
Sheela
1000.0
================================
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
        O1["Object 0x1 (this = 0x1)<br/>title = 'Harry potter'<br/>author = 'JD'<br/>price = 2500.0"]
        O2["Object 0x2 (this = 0x2)<br/>title = 'Sheela ki jiwani'<br/>author = 'Atharva Deshmukh'<br/>price = 4000.0"]
        O3["Object 0x3 (this = 0x3)<br/>title = 'Shakila ki Jiwani'<br/>author = 'Sheela'<br/>price = 1000.0"]
    end
    B1 --> O1
    B2 --> O2
    B3 --> O3
```

---

## 3. Hidden JVM Steps During Object Initialization
Whenever `new ClassName(...)` runs, before your constructor body executes, the JVM performs **3 hidden steps** inside the newly allocated Heap object:

1. **Loads all non-static variables** into the Heap object.
2. **Assigns default values** (`null`, `0`, `0.0`, `false`) to all non-static variables.
3. **Executes all non-static initializers** from top to bottom:
   * Single-line initializers (like `String libraryName = "ABC";` in `grommingobject/Book.java`)
   * Multi-line non-static `{ ... }` blocks (like `{ System.out.println("rectangle created."); }` in `grommingobject/Rectangle.java`)
4. **Finally runs the constructor body** (`this.title = title;`, etc.).

---

## 4. Common Mistakes & Traps

1. **Forgetting `this.` when parameter names match instance variables (`title = title;`):**
   * **No compile-time error**, which makes it a sneaky logical bug! The parameter assigns to itself, leaving the object's `title` as `null`.
2. **Using `this` inside `main()` or any `static` method:**
   * Causes a Compile-Time Error (`non-static variable this cannot be referenced from a static context`).
3. **Trying to reassign `this` (`this = new Book(...);`):**
   * Illegal (`cannot assign a value to final variable this` Compile-Time Error). `this` always remains locked to the current object.

---

## 🎯 Interview Questions & Answers

**Q1. Can we use the `this` keyword inside `main()` or any `static` method?**
> **No!** Writing `this` inside a `static` method throws a **Compile-Time Error** (`non-static variable this cannot be referenced from a static context`), because `static` methods belong to the class and execute without any current object.

**Q2. What happens if you forget `this.` when parameter names match instance variables (`title = title;`)?**
> There is **no compile-time error**! The local parameter assigns its value back to itself, leaving the Heap object's `title` at its default value (`null`).

**Q3. Can we print `this` inside a constructor (`System.out.println(this);`)?**
> **Yes!** It prints the exact reference string (`ClassName@hexHashCode`) of the object currently being constructed—which matches `System.out.println(b1);` in `main()`.

**Q4. In what order do non-static initializers and constructors execute when `new` is called?**
> First, non-static variables are loaded with default values; second, all single-line and `{ ... }` multi-line non-static initializers run top-to-bottom; and third, the constructor body executes.
# 📌 Topic 31: Constructor Overloading & Constructor Chaining (`this()`)

## 1. Constructor Overloading
> **Constructor Overloading:** Creating **multiple constructors inside the same class** with the **same name (`ClassName`)** but **different formal parameter lists** (differing in parameter count, data type, or order).

### Why Do We Need Constructor Overloading?
It gives users flexibility to create objects depending on how much data they know at creation time—for example, creating a `Pen` with just defaults, with only `colour`, with `colour + type`, or with all details (`colour + type + price`).

### The Problem Without Chaining (Duplicate Code)
```java
public class Pen {
	String brand;
	String colour;
	String type;
	double price;

	public Pen() {
		brand = "cello"; // Repeated in every constructor!
	}

	public Pen(String colour) {
		brand = "cello"; // Repeated!
		this.colour = colour;
	}

	public Pen(String colour, String type) {
		brand = "cello"; // Repeated!
		this.colour = colour;
		this.type = type;
	}
}
```

---

## 2. Constructor Chaining & Call to `this()`
> **Constructor Chaining:** The process where **one constructor calls another constructor** to reuse common initialization logic and eliminate duplicate code.

Java provides **two constructor-chaining statements**:
1. **`this(args...);`** — Calls another overloaded constructor of the **same class**.
2. **`super(args...);`** — Calls a constructor of the **immediate parent (super) class**.

### The 4 Strict Rules of `this()`
1. **Constructor-Only:** `this(...)` can **only** be written inside a **constructor body** (never inside a normal method).
2. **Must Be the First Statement:** `this(...)` **must be the very first line** inside the constructor body. Writing any statement before `this()` causes a **Compile-Time Error** (therefore, at most **one** `this()` can exist per constructor).
3. **No Recursive Calls:** A constructor cannot call itself directly (`Pen() { this(); }`) or form a loop (`A -> B -> A`), which causes a **`recursive constructor invocation`** Compile-Time Error.
4. **The $n - 1$ Rule:** If a class has **$n$ constructors**, at most **$n - 1$ constructors** can use `this()`—at least **one** constructor must end the chain without `this()`.

---

## 3. Practical Implementation in Eclipse (`constructor/Pen.java`)

Your Eclipse project cleanly solves the duplicate-code problem using `this()` chaining in `constructor/Pen.java`:

* **Package:** `constructor`
* **File:** `Pen.java`

```java
package constructor;

public class Pen {
	String brand;
	String colour;
	String type;
	double price;

	// 1. Base Constructor (Terminates chain -> n - 1 rule)
	public Pen() {
		brand = "cello";
	}

	// 2. Chains to Pen()
	public Pen(String colour) {
		this(); // Must be 1st statement -> sets brand = "cello"
		this.colour = colour;
	}

	// 3. Chains to Pen(String colour)
	public Pen(String colour, String type) {
		this(colour); // Chains -> Pen(colour) -> Pen()
		this.type = type;
	}

	// 4. Chains to Pen(String colour, String type)
	public Pen(String colour, String type, double price) {
		this(colour, type); // Chains all the way up to Pen()
		this.price = price;
	}
}
```

### Testing `Pen` (`constructor/PenDriver.java`)
```java
package constructor;

public class PenDriver {
	public static void main(String[] args) {
		Pen p = new Pen("Blue", "Gel", 25.0);
		System.out.println(p.brand + " | " + p.colour + " | " + p.type + " | " + p.price);
	}
}
```
* **Output:**
```text
cello | Blue | Gel | 25.0
```

### Visual Constructor Chaining Sequence (`new Pen("Blue", "Gel", 25.0)`)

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
    Note over C1: Executes: brand = "cello"
    C1-->>C2: Returns control
    Note over C2: Executes: this.colour = "Blue"
    C2-->>C3: Returns control
    Note over C3: Executes: this.type = "Gel"
    C3-->>C4: Returns control
    Note over C4: Executes: this.price = 25.0
    C4-->>Main: Returns fully initialized Pen object!
```

---

## 4. Common Mistakes & Traps

1. **Writing a statement before `this()`:**
   ```java
   public Pen(String colour) {
       System.out.println("Creating pen"); // ❌ CTE: call to this must be first statement in constructor
       this();
       this.colour = colour;
   }
   ```
2. **Creating a circular chain (`A()` calls `this(10)` and `A(int x)` calls `this()`):**
   * Causes a **`recursive constructor invocation`** Compile-Time Error.
3. **Confusing `this` with `this()`:**
   * `this` is a reference variable (`this.colour`); `this()` is a constructor call.

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between `this` keyword and `this()` statement?**
> * **`this`** is a **reference variable** holding the memory address of the current object (used to resolve variable shadowing like `this.colour = colour`).
> * **`this()`** is a **constructor-calling statement** used inside a constructor to call another overloaded constructor of the same class (Constructor Chaining).

**Q2. Can we use both `this()` and `super()` inside the same constructor?**
> **No!** Both `this()` and `super()` must be the **very first statement** inside a constructor. Since two statements cannot both occupy line 1, using both together causes a Compile-Time Error.

**Q3. If a class has 4 constructors, what is the maximum number of constructors that can have `this()`?**
> **$4 - 1 = 3$ constructors.** If all 4 constructors used `this()`, they would form an infinite loop and throw a **`recursive constructor invocation`** Compile-Time Error.

**Q4. Why must `this()` be the first statement in a constructor?**
> To guarantee that the base/common initialization completes cleanly before the current constructor builds its own specific initialization on top of it.
# 📌 Topic 32: Non-Static Methods & Non-Static Context

## 1. Core Concept
> **Non-Static Method (Instance Method):** A method declared inside a class **without** the `static` keyword. It belongs to an **object (instance)** of that class rather than the class itself.

### Why Do We Need Non-Static Methods?
Non-static methods represent the **behaviors (actions)** of an object. Their main job is to access and work on that object's **non-static variables (properties)**:
1. **Reading** object data *(e.g., display / getter methods)*
2. **Writing / Updating** object data *(e.g., setter methods)*
3. **Validating** object data *(e.g., `login.validate()` checking its `username` and `password`)*
4. **Calculating** with object data *(e.g., `rectangle.area()` computing `length * breadth`)*

```mermaid
flowchart LR
    subgraph HEAP ["Heap Area (Multiple Object Copies)"]
        subgraph O1 ["Rectangle 1 (0x1)"]
            R1["length = 20.0, breadth = 21.3<br/>area() -> 426.0"]
        end
        subgraph O2 ["Rectangle 2 (0x2)"]
            R2["length = 87.0, breadth = 67.0<br/>area() -> 5829.0"]
        end
        subgraph O3 ["Login Object (0x3)"]
            L1["username = 'admin'<br/>password = '123'<br/>validate() -> true"]
        end
    end
```

---

## 2. The 6 Characteristics of Non-Static Methods
1. **Object-Level Association:** Tied to an instance of the class (invoked on an object created via `new`).
2. **Object Required from Static Context:** Cannot be called directly from `main()` or any `static` method without an object reference (causes a Compile-Time Error).
3. **Invoked via Object Reference:** Called using `objectRef.methodName(args);`.
4. **Works on Every Object's Own State:** Calling `r1.area()` uses `r1`'s `length` and `breadth`; calling `r2.area()` uses `r2`'s `length` and `breadth`.
5. **Non-Static Context:** Any block belonging to a non-static member—specifically a **non-static method body**, **constructor body**, or **non-static initializer block `{ ... }`**—is called a **Non-Static Context**.
6. **Direct Access Inside a Non-Static Context:** Inside a non-static context, you can access **BOTH `static` and `non-static` members of the same class directly** by name (no object creation needed, because `this` object is already active!).

---

## 3. Practical Implementation in Eclipse

### Example 1: `Rectangle` Area Calculation (`grommingobject/Rectangle.java` & `RectangleDriver.java`)
Your Eclipse project demonstrates non-static initializer blocks, constructors, and non-static behavior (`area()`) on multiple `Rectangle` objects:

* **Package:** `grommingobject`
* **File:** `Rectangle.java`

```java
package grommingobject;

public class Rectangle {

	// Non-static initializer block (runs every time an object is created, before constructor)
	{
		System.out.println("rectangle created.");
	}

	double length;
	double breath;

	public Rectangle(double length, double breath) {
		super();
		this.length = length;
		this.breath = breath;
		System.out.println("constructor started");
	}

	// Non-static method: operates directly on THIS object's length & breath
	public double area() {
		return length * breath;
	}
}
```

* **Package:** `grommingobject`
* **File:** `RectangleDriver.java`

```java
package grommingobject;

public class RectangleDriver {

	public static void main(String[] args) {
		Rectangle r1 = new Rectangle(20.0, 21.3);
		System.out.println(r1.area()); // Computes area for r1

		Rectangle r2 = new Rectangle(87, 67);
		System.out.println(r2.area()); // Computes area for r2
	}
}
```

* **Output:**
```text
rectangle created.
constructor started
426.0
rectangle created.
constructor started
5829.0
```

---

### Example 2: Object Validation (`Login`)
```java
package methods;

public class Login {
	String username;
	String password;

	public Login(String username, String password) {
		this.username = username;
		this.password = password;
	}

	// Non-static method validating THIS object's own credentials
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

## 4. Static Context vs. Non-Static Context (Summary)

| Feature | Static Context (`static` method / `static` block) | Non-Static Context (Instance method / Constructor / `{ }` block) |
| :--- | :--- | :--- |
| **Has `this` reference?** | ❌ No | ✅ Yes (`this` points to active object) |
| **Direct access to `static` members?** | ✅ Yes | ✅ Yes |
| **Direct access to `non-static` members?** | ❌ No (requires `new` + object ref) | ✅ Yes (accesses current `this` object's members) |

---

## 🎯 Interview Questions & Answers

**Q1. What is a "Non-Static Context" in Java, and what makes it special?**
> A **Non-Static Context** is any execution block tied to an object instance—specifically a **non-static method**, a **constructor**, or a **non-static initializer block**. Because an object (`this`) is guaranteed to exist whenever execution enters a non-static context, you can directly access both **static** and **non-static** members of that class without creating a new object.

**Q2. When should you make a method `static` vs. `non-static` in real-world Java development?**
> * Make a method **`non-static`** if it reads, validates, or modifies an object's **instance variables** (e.g., `r1.area()`, `account.withdraw(500)`).
> * Make a method **`static`** if it is a general utility operation that only depends on its input arguments and touches no object fields (e.g., `Math.max(10, 20)`).

**Q3. Where is the bytecode of a non-static method stored in JVM memory?**
> Even though every object can invoke its non-static methods, the JVM does **not** copy method bytecode inside every Heap object (that would waste RAM). Method bytecode is stored **once** in the **Method Area (Metaspace)**, and when `r1.area()` runs, the JVM silently passes `r1`'s address as the hidden **`this`** reference.
# 📌 Topic 33: The `static` Modifier — Static Variables & Static Methods

## 1. What is `static`?
> **`static`:** A reserved keyword and **non-access modifier** used to create **class-level members** that belong to the **class as a whole** rather than any individual object.

### The 4 `static` Members in Java
1. **Static Variables** *(Class Variables)*
2. **Static Methods** *(Class Methods)*
3. **Static Initializers** *(Single-line & `static { ... }` blocks)*
4. **Static Nested Classes** *(A `static` class declared inside another class)*

*(What CANNOT be `static`? Top-level outer classes, Constructors, and Local variables inside methods.)*

---

## 2. Static Methods
> **Static Method:** A method declared using the `static` keyword.

### Characteristics & Calling Rules
1. Registered in the class's **Static Pool Area (SPA)** when the class loads.
2. Can be called **without creating any object**.
3. **Inside the Same Class:** Call directly (`print();`) or via class name (`Demo.print();`).
4. **From a Different Class:** Call using **`ClassName.methodName();`** (preferred). Calling via an object reference (`d.print();`) compiles, but is discouraged.

---

## 3. Static Variables (Class Variables)
> **Static Variable:** A global variable declared directly inside a class body (outside all methods) using the `static` keyword.

### The 6 Characteristics of Static Variables
1. **Automatic Default Values:** Assigned default values (`0`, `0.0`, `null`, `false`, `'\u0000'`) by the JVM if not explicitly initialized.
2. **Accessible Anywhere in Class:** Accessed directly by name inside the same class, or via `ClassName.varName` from another class (or when shadowed by a local variable).
3. **Single Shared Memory Copy:** Allocated **only ONCE** in the **Static Pool Area (SPA)** no matter how many objects are created (`0`, `1`, or `1,000`). If any object modifies a static variable, **every object sees the updated value**!
4. **No Object Needed:** Can be read and updated without `new` (`Bank.totalAccounts`).
5. **Also Called Class Variables:** Because they belong to the class itself.
6. **Not Stored Inside Objects:** Static variables are **never** stored inside individual Heap objects—they live in the Static Pool Area (SPA).

### Static vs. Non-Static Variables Comparison

| Feature | Static Variable (Class Variable) | Non-Static Variable (Instance Variable) |
| :--- | :--- | :--- |
| **Declaration** | Inside class body **with `static`** | Inside class body **without `static`** |
| **Memory Location** | **Static Pool Area (SPA)** | Inside each **Heap Object** |
| **Memory Copies** | **Only 1 copy** shared by the entire class | **Separate copy** inside every object created |
| **Object Needed?** | ❌ No (`ClassName.var`) | ✅ Yes (`obj.var`) |
| **Best Use Case** | Common/shared properties (`collegeName`, `totalAccounts`) | Unique per-object properties (`studentName`, `rollNo`) |

---

## 4. Practical Example: Shared Static Counter vs. Unique Instance Data
```java
package statics;

public class Student {
	// Shared across ALL Student objects (only 1 copy in SPA)
	static String collegeName = "NHITM";
	static int totalStudents = 0;

	// Unique to EACH Student object
	String name;

	public Student(String name) {
		this.name = name;
		totalStudents++; // Increments the single shared counter
	}

	public static void main(String[] args) {
		Student s1 = new Student("Sahil");
		Student s2 = new Student("Swasti");

		System.out.println(s1.name + " -> " + Student.collegeName);
		System.out.println(s2.name + " -> " + Student.collegeName);
		System.out.println("Total Students Created: " + Student.totalStudents); // 2

		// Changing static variable through s1 affects s2 as well!
		Student.collegeName = "IIT Bombay";
		System.out.println(s2.name + " now sees: " + s2.collegeName);
	}
}
```
* **Output:**
```text
Sahil -> NHITM
Swasti -> NHITM
Total Students Created: 2
Swasti now sees: IIT Bombay
```

---

## 5. Common Mistakes & Traps

1. **Declaring a `static` variable inside a method (`main()`):**
   ```java
   public static void main(String[] args) {
       // static int x = 10; // ❌ CTE: illegal start of expression (local variables cannot be static!)
   }
   ```
2. **Expecting each object to have its own separate `static` variable:**
   * If `s1` changes a `static` variable, `s2` immediately sees the change because there is only **one** copy.
3. **Thinking `null` object reference crashes when accessing a `static` member:**
   * `Demo d = null; System.out.println(d.staticVar);` does **NOT** throw `NullPointerException`—the compiler replaces `d.staticVar` with `Demo.staticVar` at compile time!

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between a Static Variable and a Non-Static Variable?**
> * **Static Variable:** Declared with `static`; stored **once** in the Static Pool Area (SPA); shared across all objects (modifying it affects every object); used for common/shared class data.
> * **Non-Static Variable:** Declared without `static`; allocated a **separate copy inside every Heap object**; modifying it affects only that specific object; used for unique object properties.

**Q2. Can we declare a `static` variable inside `main()` or any method?**
> **No!** Local variables inside methods cannot be `static`. Writing `static int x = 10;` inside a method causes a **Compile-Time Error**.

**Q3. If `Demo d = null;`, what happens when you execute `System.out.println(d.staticVar);` or `d.staticMethod();`?**
> **It does NOT throw a `NullPointerException`!** Because `staticVar` and `staticMethod()` are `static`, the compiler binds them to the class type (`Demo.staticVar` / `Demo.staticMethod()`) at compile time and ignores that `d` is `null` at runtime.

**Q4. Can a `static` method access a non-static variable directly?**
> **No.** A `static` method has no `this` object reference, so it must first create an object using `new` (or receive an object reference as a parameter) to access non-static members.
# 📌 Topic 34: Static Initializers & Complete JVM Memory Architecture

## 1. Types of Static Initializers
> **Static Initializer:** A static construct used to initialize `static` variables or run one-time class setup logic automatically when a class loads into JVM memory.

There are **two types**:

### A. Single-Line Static Initializer
Declaring and initializing a `static` variable on the same line:
```java
class Demo {
	static int a = 50; // Single-line static initializer
}
```

### B. Multi-Line Static Initializer (Static Block)
A `static { ... }` block written directly inside the class body:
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

### The 3 Characteristics of Static Blocks
1. **Runs During Class Loading:** Executes automatically when the **Class Loader** loads the `.class` file into RAM—**even before `main()` starts**!
2. **Runs Only ONCE:** Executes **strictly once** per class load in the entire lifetime of the program.
3. **Top-to-Bottom Execution Order:** If a class has multiple static variables and static blocks, they execute sequentially from **top to bottom** in the order they appear in the `.java` file.

---

## 2. Complete JVM Memory Trace (Method Area, Static Area, Heap & Stack)

Let's trace this program through every area of JVM memory:

```java
class Demo {
	static int a;   // Static variable (default = 0 in Static Pool Area)
	int age;        // Non-static variable (default = 0 inside Heap Object)
}

public class DemoDriver {
	public static void main(String[] args) {
		Demo d = new Demo();
		d.age = 10;

		System.out.println(d.age);   // 10 (Fetched from Heap Object 0x1)
		System.out.println(Demo.a);  // 0  (Fetched from Demo's Static Area)
		System.out.println(d.a);     // 0  (Fetched via one-way link from Object 0x1 -> Demo's Static Area)
	}
}
```

### Visual JVM Memory Architecture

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
1. **Class Loading (`DemoDriver`):** JVM loads `DemoDriver` bytecode into the **Method Area** and registers `main()` in `DemoDriver`'s **Static Area**.
2. **`main()` Pushed to Stack:** JVM calls `main()`, creating a stack frame in the **Stack Area**.
3. **Class Loading (`Demo`):** Upon reaching `Demo d = new Demo();`, the Class Loader loads `Demo` into the **Method Area** and allocates `static int a = 0` inside `Demo`'s **Static Area** (once only).
4. **Object Creation (`new Demo()`):** Allocates a `Demo` object at `0x1` in the **Heap Area** with `int age = 0`. Local variable `d` in `main()`'s stack frame stores `0x1`.
5. **Accessing Members:**
   * `d.age = 10;` updates `age` inside Heap object `0x1` to `10`.
   * `d.age` $\rightarrow$ **`10`**
   * `Demo.a` $\rightarrow$ **`0`**
   * `d.a` $\rightarrow$ **`0`** (Object `0x1` follows its internal class link to `Demo`'s Static Area).

---

## 3. Complete Initialization Execution Order Trace

When a class has static blocks, non-static blocks, a constructor, and `main()`, they run in this exact order:

```java
package jvmtrace;

public class OrderDemo {
	static {
		System.out.println("1. Static block (runs ONCE during class load)");
	}

	{
		System.out.println("3. Non-static block (runs BEFORE constructor on every 'new')");
	}

	public OrderDemo() {
		System.out.println("4. Constructor body");
	}

	public static void main(String[] args) {
		System.out.println("2. main() starts");
		new OrderDemo();
		System.out.println("--- Creating 2nd object ---");
		new OrderDemo();
	}
}
```
* **Output:**
```text
1. Static block (runs ONCE during class load)
2. main() starts
3. Non-static block (runs BEFORE constructor on every 'new')
4. Constructor body
--- Creating 2nd object ---
3. Non-static block (runs BEFORE constructor on every 'new')
4. Constructor body
```

---

## 🎯 Interview Questions & Answers

**Q1. Which executes first in Java: a `static` block or the `main()` method?**
> The **`static` block** always executes first! Static initializers execute during the **class-loading phase**, whereas `main()` is called by the JVM *after* the class has finished loading.

**Q2. Can we print something on the console in Java without writing a `main()` method?**
> * In **JDK 1.6 and earlier:** Yes—putting `System.out.println("Hello"); System.exit(0);` inside a `static` block worked without `main()`.
> * From **JDK 1.7 onward:** **No**—the JVM checks for `public static void main(String[] args)` *before* running static blocks and immediately throws `Main method not found` if it is missing.

**Q3. In what order do Static Blocks, Non-Static Blocks, and Constructors execute when creating objects?**
> 1. **Static Initializers / Static Blocks** (top-to-bottom, **once** when class loads)
> 2. **Non-Static Initializers / Instance Blocks** (top-to-bottom, **every time** `new` is called)
> 3. **Constructor Body** (**every time** `new` is called, right after non-static blocks finish)

**Q4. Can a `static` block access a non-static variable directly?**
> **No**, because a `static` block executes during class loading before any object exists in Heap memory.
# 📌 Topic 35: Object-Oriented Programming (OOP) & Encapsulation

## 1. Core Concept & Bottom-Up Design
> **Object-Oriented Programming (OOP):** A programming paradigm used to build real-world software (such as Uber, Ola, Flipkart) by modeling applications around **real-world entities**, storing their **properties (data)** and **behaviors (actions)** together.

### Bottom-Up Design (3 Steps)
1. **Analyse the Real-World Object:** Identify its **Properties / Attributes** (variables) and **Actions / Behaviors** (methods).
2. **Design the Blueprint:** Write a `class` containing those variables and methods.
3. **Instantiate the Class:** Create physical objects in Heap memory using `new`.

### The 4 Pillars of OOP
1. **Encapsulation**
2. **Inheritance**
3. **Polymorphism**
4. **Abstraction**

---

## 2. Encapsulation & Data Hiding
> **Encapsulation:** Wrapping/binding **data members (variables)** and **function members (methods)** together inside a single unit (`class`) and protecting the data using access modifiers (`private`).

### Real-World Example: `ATM` Class
```mermaid
flowchart TB
    subgraph ATM ["Class: ATM (Encapsulated Unit)"]
        ATTR["Properties / Attributes (Data Members)<br/>• private int atmId<br/>• private String location<br/>• private double money"]
        BEH["Behaviours / Actions (Function Members)<br/>• public void withdraw()<br/>• public void deposit()<br/>• public void balanceCheck()"]
    end
```

### Advantage: Data Hiding
> **Data Hiding:** Marking an object's sensitive fields **`private`** so external classes cannot read or corrupt them directly, and providing **controlled, validated access** exclusively through `public` **Getters** and **Setters**.

```mermaid
flowchart LR
    EXT["External Code / User"] -- "❌ Direct Access Blocked<br/>(private variables)" --> PRIV["private rollNo, name, age, collegeName"]
    EXT -- "✅ Controlled Read / Modify" --> GS["Public Getters & Setters<br/>getAge() / setAge()"]
    GS -- "Validates & Updates" --> PRIV
```

### 2 Key Advantages of Data Hiding
1. **Security:** Blocks direct unauthorized modification of object state (e.g., someone cannot write `s1.age = -5;`).
2. **Validation:** Setter methods can check rules before updating a field (e.g., rejecting `age < 18`).

---

## 3. Practical Implementation in Eclipse (`encapsulation/Student.java` & `StudentDriver.java`)

### File 1: Encapsulated Student Class (`encapsulation/Student.java`)
* **Package:** `encapsulation`
* **File:** `Student.java`

```java
package encapsulation;

public class Student {

	// 1. Private Data Members (Data Hiding)
	private int rollNo;
	private String name;
	private int age;
	private String collegeName;

	// 2. Public Getters & Setters (Controlled Access)
	public int getRollno() {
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

	// Setter with validation logic
	public void setAge(int age) {
		if (age < 18) {
			System.out.println("Invalid");
			return; // Rejects invalid age without changing this.age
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
```
*(Convention Tip: For `boolean` fields—like `private boolean warranty;` in your `encapsulation/Laptop.java`—Java uses **`isWarranty()`** instead of `getWarranty()` as the standard getter name!)*

### File 2: Driver Class (`encapsulation/StudentDriver.java`)
* **Package:** `encapsulation`
* **File:** `StudentDriver.java`

```java
package encapsulation;

public class StudentDriver {

	public static void displayStudentsDetails(Student s) {
		System.out.println(s.getRollno());
		System.out.println(s.getName());
		System.out.println(s.getAge());
		System.out.println(s.getCollegeName());
		System.out.println("==========================");
	}

	public static void updateAge(Student s, int age) {
		s.setAge(age);
	}

	public static void main(String[] args) {
		Student s = new Student();

		s.setRollNo(42);
		s.setName("Sahil");
		s.setAge(22);
		s.setCollegeName("NHITM");

		displayStudentsDetails(s);

		// Testing validation: age < 18 is rejected!
		updateAge(s, 15);
		System.out.println("Age after invalid update attempt: " + s.getAge());
	}
}
```

### Output
```text
42
Sahil
22
NHITM
==========================
Invalid
Age after invalid update attempt: 22
```

---

## 4. Common Mistakes & Traps

1. **Forgetting `private` on fields:**
   * If you write `int age;` without `private` and add getters/setters, external code in the same package can still bypass your validation via `s.age = -10;`!
2. **Returning a mutable object reference directly without care (advanced awareness):**
   * Always think carefully before exposing sensitive fields publicly.

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between Encapsulation and Data Hiding?**
> * **Encapsulation** is the bundling of data (variables) and methods that operate on that data together inside a single unit (`class`).
> * **Data Hiding** is a security benefit achieved *through* encapsulation by marking fields `private` so external code cannot touch them directly and must go through controlled `public` getters/setters.

**Q2. How can you make a class Read-Only or Write-Only in Java?**
> * **Read-Only Class:** Make all fields `private` and provide **only `public` getter methods** (no setters).
> * **Write-Only Class:** Make all fields `private` and provide **only `public` setter methods** (no getters).

**Q3. What is a Java Bean class?**
> A standard Java class following 3 conventions:
> 1. Has a `public` no-argument constructor
> 2. Declares all fields as `private`
> 3. Provides `public` `getXxx()` / `isXxx()` and `setXxx()` methods for accessing fields

**Q4. Why do we use getter and setter methods instead of making fields `public`?**
> Because `public` fields let any code assign invalid values (like `age = -5` or `balance = -1000`). Setters enforce **validation rules**, and getters/setters let you change internal field storage later without breaking code that calls your methods.

# 📌 Topic 36: Object Relationships & `HAS-A` Relationship (Early vs. Lazy Instantiation)

## 1. What is a Relationship?
> **Relationship:** A connection established between two or more classes/objects so they can share data, collaborate, and reuse functionality.

```mermaid
flowchart TD
    REL["Relationships in Java"] --> HASA["1. HAS-A Relationship<br/>(Association — Object Dependency)"]
    REL --> ISA["2. IS-A Relationship<br/>(Inheritance — Parent & Child)"]
    HASA --> COMP["a) Composition<br/>(Strong Association / Owned Lifecycle)"]
    HASA --> AGG["b) Aggregation<br/>(Weak Association / Independent Lifecycle)"]
```

---

## 2. `HAS-A` Relationship & How to Achieve It
> **`HAS-A` Relationship:** When one object (**Depending / Container Object**) holds a reference to and depends on another object (**Dependent / Content Object**).
> * *Real-World Examples:* A **Car HAS-A Engine**, a **Person HAS-A Passport**, a **Phone HAS-A SIM**.

### How to Implement `HAS-A` in Java (2 Steps)
1. **Declare a reference variable** of the dependent class inside the container class (`private Engine e;`).
2. **Instantiate the dependent object** (`new Engine(...)`) and store its reference inside the container object.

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

### Technique 1: Early Instantiation (Created Automatically Together)
The dependent object (`Engine`) is created **immediately at the exact moment** the container object (`Car`) is created, using an initializer.

* **Package:** `encapsulation` *(From your Eclipse project)*
* **Files:** `Engine.java`, `Car.java`, `CarDriver.java`

```java
package encapsulation;

public class Engine {
	private double hp;

	public Engine(double hp) {
		this.hp = hp;
	}

	public double getHp() {
		return hp;
	}

	public void setHp(double hp) {
		this.hp = hp;
	}
}
```

```java
package encapsulation;

public class Car {
	private String brand;
	private String colour;
	private String type;

	// Early Instantiation: Engine object is created automatically whenever Car is created
	private Engine e = new Engine(148.0);

	public Car(String brand, String colour, String type) {
		super();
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
```

```java
package encapsulation;

public class CarDriver {
	public static void main(String[] args) {
		Car c = new Car("BMW", "Matt Grey", "15 Litre");

		// Method chaining across HAS-A objects: c.getE() returns Engine -> .getHp() returns 148.0
		System.out.println(c.getE().getHp());
	}
}
```
* **Output:**
```text
148.0
```

---

### Technique 2: Lazy Instantiation (Created On-Demand via Helper Method)
The dependent object (`Passport`) is **NOT** created when the container object (`Person`) is instantiated (`p` starts as `null`). Instead, it is created **later on demand** only when a dedicated **Helper Method** is called.

* **Package:** `encapsulation` *(From your Eclipse project)*
* **Files:** `Passport.java`, `Person.java`, `PersonDriver.java`

```java
package encapsulation;

public class Passport {
	private String pId;

	public Passport(String pId) {
		this.pId = pId;
	}

	public String getpId() {
		return pId;
	}

	public void setpId(String pId) {
		this.pId = pId;
	}
}
```

```java
package encapsulation;

public class Person {
	private String name;
	private int age;
	private String address;

	// Starts as null (Lazy Instantiation)
	private Passport p;

	public Person(String name, int age, String address) {
		super();
		this.name = name;
		this.age = age;
		this.address = address;
	}

	// Helper Method: creates Passport only when explicitly requested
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
```

```java
package encapsulation;

public class PersonDriver {
	public static void main(String[] args) {
		Person p1 = new Person("Sahil", 22, "xyz");
		System.out.println(p1.getP()); // null (Passport not created yet)

		// Trigger Lazy Instantiation
		p1.createPassport("wejfowkojb545464");
		System.out.println(p1.getP().getpId());
	}
}
```
* **Output:**
```text
null
wejfowkojb545464
```

---

## 4. Composition vs. Aggregation (Types of `HAS-A`)

| Feature | Composition (Strong `HAS-A`) | Aggregation (Weak `HAS-A`) |
| :--- | :--- | :--- |
| **Association Strength** | **Strong association** (Part-Of relationship) | **Weak association** (Has-A relationship) |
| **Lifecycle Dependency** | Dependent object **cannot exist** without its owner. Destroying the owner destroys the content. | Dependent object **can exist independently**. Destroying the container does NOT destroy the content. |
| **Typical Instantiation** | Usually **Early Instantiation** (created inside owner) | Usually **Lazy Instantiation** or passed from outside |
| **Real-World Example** | **House & Room**, **Car & Engine** | **Department & Teacher**, **Phone & SIM** |

---

## 5. Common Mistakes & Traps

1. **Calling `p1.getP().getpId()` before Lazy Instantiation runs:**
   * If `p1.getP()` is `null` and you try to chain `.getpId()` on it before calling `p1.createPassport(...)`, Java throws **`NullPointerException`**! Always check `if (p1.getP() != null)` in real apps.

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between Early Instantiation and Lazy Instantiation?**
> * **Early Instantiation:** The dependent object is created immediately when the container object is created (`private Engine e = new Engine(148.0);`), so it is always ready to use.
> * **Lazy Instantiation:** The dependent object stays `null` initially and is created only when explicitly needed via a helper method or setter (`p1.createPassport(...)`), saving memory when the object isn't always required.

**Q2. How do Composition and Aggregation differ in terms of object lifecycle?**
> In **Composition** (like a `House` and a `Room`), the container owns the dependent object—destroying the `House` destroys the `Room`. In **Aggregation** (like a `Department` and a `Teacher`, or a `Phone` and a `SIM`), both objects have independent lifecycles—if the `Department` closes, the `Teacher` still exists.

**Q3. Why should you prefer `HAS-A` (Composition) over `IS-A` (Inheritance) when two classes don't have a true parent–child relationship?**
> Because `IS-A` tightly couples a child class to its parent (and Java allows extending only one class), whereas `HAS-A` gives flexible code reuse without breaking encapsulation or limiting inheritance.
# 📌 Topic 37: `IS-A` Relationship & Inheritance

## 1. Core Concept
> **`IS-A` Relationship:** A parent–child relationship between two types where the **parent class** represents a **generalized entity** and the **child class** represents a **specialized entity** (e.g., a **Neurologist IS-A Doctor**, a **Dog IS-A Animal**).

```mermaid
flowchart BT
    CHILD["Child / Subclass / Derived Class:<br/>Neurologist (Specialized Object)<br/>• String surgeon<br/>• neurologySurgery()"] -- "IS-A (extends)" --> PARENT["Parent / Superclass / Base Class:<br/>Doctor (Generalized Object)<br/>• int dlNo<br/>• checkup(), ecg()"]
```

> **Inheritance:** The OOP mechanism by which one class (**Subclass / Child / Derived Class**) acquires all accessible properties (variables) and behaviors (methods) of another class (**Superclass / Parent / Base Class**), enabling **code reusability** and **polymorphism**.

### How to Achieve Inheritance in Java (2 Keywords)
1. **`extends`:** Used between **two classes** (`class B extends A`) or **two interfaces** (`interface B extends A`).
2. **`implements`:** Used between a **class and an interface** (`class B implements A`).

---

## 2. Member Access Rules & Heap Memory Model

```java
package isA;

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
		// System.out.println(a.b);       // ❌ CTE: Superclass CANNOT access subclass members!
	}
}
```

### Visual Heap Structure for `B b = new B();` (`0x1`)
When you create a subclass object `new B()`, the JVM allocates **one single combined object** in Heap memory layered from root superclass to subclass:

```mermaid
flowchart TB
    subgraph HEAP ["Single Combined Heap Object (0x1) for 'new B()'"]
        L1["java.lang.Object members (toString(), equals(), etc.)"]
        L2["Class A members (int a = 10)"]
        L3["Class B members (int b = 20)"]
    end
```

### Access Summary Rules
* **Subclass object (`b`):** Can access **both** parent members (`static` & `non-static`) and child members.
* **Subclass name (`B.staticVar`):** Can access `static` members inherited from the parent class.
* **Superclass object/reference (`a`):** Can access **only** its own (and parent `Object`) members—**never** child members (`a.b` $\rightarrow$ Compile-Time Error).

### What CANNOT Be Inherited?
1. **`private` members** of the parent class *(invisible outside the parent class—accessible only if the parent provides `public`/`protected` getters/setters)*.
2. **Constructors** *(not class members; instead, parent constructors are invoked by the child constructor using `super()`)*.

---

## 3. Common Mistakes & Traps

1. **Assuming `new B()` creates two separate objects in Heap (one for `A` and one for `B`):**
   * **False!** It creates **one combined object** in Heap containing both `A` and `B` non-static members.
2. **Trying to access a child field using a parent object/reference:**
   * `A a = new A(); System.out.println(a.b);` $\rightarrow$ Compile-Time Error (`A` knows nothing about `B`).
3. **Using `IS-A` when `HAS-A` makes more sense:**
   * `Car extends Engine` is bad design because a Car is **not** an Engine—a Car **HAS-A** Engine!

---

## 🎯 Interview Questions & Answers

**Q1. What is the default superclass of every class in Java?**
> **`java.lang.Object`** is the implicit root superclass of every predefined and user-defined class in Java, which is why every object automatically inherits methods like `toString()`, `equals()`, and `hashCode()`.

**Q2. Are Constructors inherited in Java?**
> **No!** Constructors are **not** inherited because they are special initializers named after their own specific class. However, a subclass constructor automatically invokes its parent class constructor via **`super()`**.

**Q3. Can a Subclass access `private` variables or methods of its Superclass?**
> **No.** `private` members are strictly visible only inside the class where they are declared. A subclass can only interact with `private` superclass data if the superclass exposes `public` or `protected` methods (getters/setters).

**Q4. When you create an object of a subclass (`new B()`), how many objects are created in Heap memory?**
> **Only ONE object** is created in Heap memory, containing the combined instance layers of `Object`, `A`, and `B`.
# 📌 Topic 38: `super()` Statement vs. `super` Keyword

## 1. Call to `super()` Statement
> **`super()` Statement:** A constructor-calling statement written inside a subclass constructor to invoke the **immediate parent class constructor**, ensuring parent class non-static fields are initialized inside the child object.

### The 4 Characteristics of `super()`
1. **Constructor-Only:** `super(...)` can **only** be used inside a **constructor body** (never in a normal method).
2. **Must Be First Instruction:** `super(...)` **must be the very first statement** inside the constructor.
3. **Mutually Exclusive with `this()`:** You **cannot** use both `super()` and `this()` in the same constructor because both demand to be line 1.
4. **Implicit vs. Explicit:**
   * If you write neither `super(...)` nor `this(...)`, the **compiler automatically inserts `super();`** (no-arg) as the first line.
   * **Trap:** If the parent class defines **only parameterized constructors** (no no-arg constructor), the child constructor **must explicitly write `super(args...);`**, otherwise compilation fails!

---

## 2. Practical Implementation in Eclipse: `super()` Chaining (`isA/Person.java`, `Student.java`, `StudentDriver.java`)

### File 1: Parent Class (`isA/Person.java`)
* **Package:** `isA`
* **File:** `Person.java`

```java
package isA;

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
```

### File 2: Child Class (`isA/Student.java`)
* **Package:** `isA`
* **File:** `Student.java`

```java
package isA;

public class Student extends Person {
	int rollNo;
	String schoolName;
	char sec;

	public Student() {
		super(); // Calls Person()
	}

	public Student(String name, int age, int rollNo, String schoolName, char sec) {
		super(name, age); // Calls Person(String, int) to initialize parent fields!
		this.rollNo = rollNo;
		this.schoolName = schoolName;
		this.sec = sec;
	}
}
```

### File 3: Driver Class (`isA/StudentDriver.java`)
* **Package:** `isA`
* **File:** `StudentDriver.java`

```java
package isA;

public class StudentDriver {
	public static void main(String[] args) {
		Student s1 = new Student("Sahil", 22, 49, "NHITM", 'a');
		System.out.println(s1.name + " | " + s1.age + " | " + s1.rollNo + " | " + s1.schoolName + " | " + s1.sec);
	}
}
```
* **Output:**
```text
Sahil | 22 | 49 | NHITM | a
```

### Constructor Chaining Flow (`new Student(...)`)

```mermaid
sequenceDiagram
    participant Main as main(): new Student(...)
    participant Stu as Student(name, age, rollNo, ...)
    participant Per as Person(name, age)
    participant Obj as Object()

    Main->>Stu: Invokes Student constructor
    Stu->>Per: 1st line: super(name, age)
    Per->>Obj: 1st line: super()
    Obj-->>Per: Returns
    Note over Per: Sets this.name & this.age
    Per-->>Stu: Returns
    Note over Stu: Sets rollNo, schoolName, sec
    Stu-->>Main: Returns initialized Student object!
```

---

## 3. The `super` Keyword
> **`super` Keyword:** A predefined non-static reference variable used inside a **subclass non-static context** (non-static method or constructor) to directly access **immediate parent class members** (`super.variable` or `super.method()`), especially when a child class defines a variable or method with the **exact same name** (shadowing/overriding).

### Practical Implementation in Eclipse (`isA/A.java`, `B.java`, `Driver.java`)
* **Package:** `isA`
* **Files:** `A.java`, `B.java`, `Driver.java`

```java
package isA;

public class A {
	static int p = 500;
	int age = 40;
	int a = 10;

	public A() {
		super();
	}
}
```

```java
package isA;

public class B extends A {
	static int p = 1500;
	int age = 78; // Shadows parent's 'age'
	int b = 20;

	public B() {
		super();
	}

	public void printAge() {
		System.out.println(age);       // 78  (Subclass 'age')
		System.out.println(super.age); // 40  (Parent class 'age' accessed via super)
		System.out.println(a);         // 10  (Inherited directly from A)
		System.out.println(B.p);       // 1500 (Static variable of B)
	}
}
```

```java
package isA;

public class Driver {
	public static void main(String[] args) {
		B b1 = new B();
		System.out.println(b1.b);
		System.out.println(b1.a);
		b1.printAge();
	}
}
```
* **Output:**
```text
20
10
78
40
10
1500
```

---

## 4. Master Comparison Tables

### Table A: `super` Keyword vs. `super()` Statement

| Feature | `super` Keyword | `super()` Statement |
| :--- | :--- | :--- |
| **Definition** | Reference variable pointing to the immediate parent class instance context | Constructor-calling statement invoking the immediate parent class constructor |
| **What It Accesses** | Parent **variables** (`super.age`) & **methods** (`super.m1()`) | Parent **constructors only** (`super()` / `super(args)`) |
| **Position in Body** | Can be placed **on any line** inside a subclass non-static method or constructor | **Must be the first statement** inside a subclass constructor |
| **If Omitted** | Child members shadow parent members | Compiler **automatically inserts `super();`** on line 1 |

### Table B: `super()` Statement vs. `this()` Statement

| Feature | `super()` | `this()` |
| :--- | :--- | :--- |
| **Purpose** | Calls the **immediate parent class** constructor | Calls another constructor of the **same class** |
| **Requires Inheritance?** | Yes (subclass calling superclass) | No (works within the same class) |
| **Position** | **Must be the first statement** in constructor | **Must be the first statement** in constructor |
| **Chaining Direction** | Chains **upward** to superclass | Chains **horizontally** within same class |

---

## 🎯 Interview Questions & Answers

**Q1. Can we use the `super` keyword inside `main()` or any `static` method?**
> **No!** Just like `this`, `super` is a non-static reference tied to an active object instance. Using `super` inside a `static` method throws a **Compile-Time Error** (`non-static variable super cannot be referenced from a static context`).

**Q2. What happens if `class A` defines `public A(int x)` (with NO no-arg constructor), and `class B extends A` defines no constructors?**
> Compilation fails with a **Compile-Time Error**! Because `B` has no constructor, `javac` inserts a default constructor `B() { super(); }`, which attempts to call a no-arg `A()` constructor that does not exist in `class A`.

**Q3. Can we write `super.super.age` in Multilevel Inheritance (`C extends B extends A`) to reach grandparent `A`?**
> **No!** Java strictly forbids `super.super` (`<identifier> expected` Compile-Time Error) to prevent bypassing immediate parent encapsulation.

**Q4. Can a subclass constructor call `super()` and `this()` together?**
> **No.** Both statements must occupy the very first line of the constructor, so they can never appear together inside the same constructor.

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
* A chain of inheritance where a subclass acts as a parent for another subclass (`A` $\rightarrow$ `B` $\rightarrow$ `C` $\rightarrow$ `D`).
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
* **Multiple Inheritance:** One child class inheriting from **two or more immediate parent classes** at the same time (`class C extends A, B` ❌).
* **Hybrid Inheritance:** Any combination of two or more inheritance types (e.g., Hierarchical + Multiple).

```mermaid
flowchart TD
    subgraph DIAMOND ["The Diamond Problem (Multiple Inheritance via Classes)"]
        OBJ["Object / Root Class<br/>m1()"]
        P1["Parent Class A<br/>defines m1()"]
        P2["Parent Class B<br/>defines m1()"]
        CH["Child Class C extends A, B ❌<br/>Ambiguity: Which m1() & which super() runs?"]
        OBJ --> P1
        OBJ --> P2
        P1 --> CH
        P2 --> CH
    end
```

### Why Java Does NOT Support Multiple / Hybrid Inheritance Using Classes
1. **Method Ambiguity (The Diamond Problem):** If both parent classes (`A` and `B`) define a method `m1()` with different bodies, and child `C` inherits both, calling `c.m1()` creates **ambiguity**—the JVM wouldn't know which parent's version to execute!
2. **Constructor Chaining Ambiguity:** When `super();` runs inside `C()`'s constructor, the JVM wouldn't know whether to call `A()` or `B()` first.
3. **Java's Solution:** Java achieves **Multiple Inheritance** and **Hybrid Inheritance** cleanly using **Interfaces** (`class C implements InterfaceA, InterfaceB`) because interfaces have **no constructors**, and methods only provide contracts (covered in Interfaces).

---

## 3. Summary Table & Cyclic Inheritance Trap

| Inheritance Type | Supported with `class`? | Supported with `interface`? |
| :--- | :---: | :---: |
| **1. Single-Level** | ✅ Yes | ✅ Yes |
| **2. Multilevel** | ✅ Yes | ✅ Yes |
| **3. Hierarchical** | ✅ Yes | ✅ Yes |
| **4. Multiple** | ❌ No *(Diamond Problem)* | ✅ Yes (`implements A, B`) |
| **5. Hybrid** | ❌ No *(via classes)* | ✅ Yes *(via interfaces)* |

### Cyclic Inheritance Trap (Illegal)
A class **cannot extend itself** (`class A extends A`) or form a cycle (`class A extends B` and `class B extends A`). Java immediately throws a **`cyclic inheritance`** Compile-Time Error.

---

## 🎯 Interview Questions & Answers

**Q1. If `class B extends A`, does `B` inherit directly from `Object` as well? Isn't that Multiple Inheritance?**
> **No!** When `class B extends A`, `class A` implicitly extends `Object`, making it **Multilevel Inheritance** (`Object` $\rightarrow$ `A` $\rightarrow$ `B`), NOT Multiple Inheritance. A class inherits directly from `Object` only when it does not explicitly `extend` any other class.

**Q2. Why doesn't Java support Multiple Inheritance using classes?**
> To avoid **The Diamond Problem** (ambiguity when two parent classes define the same method signature) and **constructor chaining ambiguity** (which parent `super()` constructor to run first).

**Q3. How does Java achieve Multiple Inheritance?**
> Through **Interfaces**, using the `implements` keyword (`class SmartPhone implements Camera, MusicPlayer`).

**Q4. Since Java 8 introduced `default` methods with bodies inside Interfaces, can the Diamond Problem happen with Interfaces now?**
> **Yes**, if a class implements two interfaces that both define the exact same `default` method signature. Java forces the implementing class to **explicitly override that method** and choose which one to call using `InterfaceA.super.methodName();`, eliminating silent ambiguity.
# 📌 Topic 40: Non-Primitive Type Casting (Upcasting & Downcasting)

## 1. Core Concept & Mandatory Prerequisite
> **Non-Primitive Type Casting (Derived / Object Casting):** Converting a reference variable from one class/interface type into another class/interface type.
> * **Mandatory Prerequisite:** Non-primitive type casting is possible **ONLY when an `IS-A` (Inheritance) relationship exists** between the two types! Casting between unrelated classes throws a Compile-Time Error.

```mermaid
flowchart TD
    NPTC["Non-Primitive Type Casting<br/>(Requires IS-A Relationship)"] --> UP["1. Upcasting<br/>(Child Reference -> Parent Reference)<br/>• Implicit & Explicit<br/>• Always Safe (No ClassCastException)"]
    NPTC --> DOWN["2. Downcasting<br/>(Parent Reference -> Child Reference)<br/>• Explicit ONLY via (ChildType)<br/>• Risk of ClassCastException at Runtime"]
```

---

## 2. Upcasting (Generalization)
> **Upcasting:** Storing the reference of a **Subclass (Child) object** inside a **Superclass (Parent) reference variable**.
> * **How to Do It:** **Implicitly** (`Person p = new Student();` or `Person p = s;`) or **Explicitly** (`Person p = (Person) s;`).

### Crucial Rule of Upcasting (Member Visibility)
* **Once upcasted, you CANNOT access child-specific members** through the parent reference variable—only members declared in the **parent class** (and its superclasses like `Object`) are visible!

### Why Do We Need Upcasting? (Generalized Container)
Upcasting lets a **single parent-type variable or method parameter** hold **any subclass object** dynamically!

```mermaid
flowchart LR
    M["Mini@123"] --> C["Cab c;<br/>(Generalized Container)"]
    S["Sedan@456"] --> C
    U["SUV@789"] --> C
```
*(For example, a single `Cab c;` container can hold `new Mini()`, `new Sedan()`, or `new SUV()` depending on which cab the user selects!)*

### Practical Implementation in Eclipse (`nonprimitiveTypeCasting/Test.java`)
*(Note: In your Eclipse package `nonprimitiveTypeCasting`, the subclass file is named `GermalShepherd.java`.)*

```java
package nonprimitiveTypeCasting;

public class Animal {
	int a = 10;
}

public class Dog extends Animal {
	int d = 20;
}

public class GermalShepherd extends Dog {
	int g = 30;
}
```

* **Package:** `nonprimitiveTypeCasting`
* **File:** `Test.java`

```java
package nonprimitiveTypeCasting;

public class Test {

	public static void main(String[] args) {
		// 1. Subclass Reference (Full visibility: Object + Animal + Dog + GermalShepherd)
		GermalShepherd g1 = new GermalShepherd();
		System.out.println(g1.toString()); // Object class
		System.out.println(g1.a);          // Animal class (10)
		System.out.println(g1.d);          // Dog class (20)
		System.out.println(g1.g);          // GermalShepherd class (30)

		// 2. Upcasted to Animal (Only Object & Animal members visible!)
		Animal a1 = g1;
		System.out.println(a1.toString()); // Object class
		System.out.println(a1.a);          // Animal class (10)
		// System.out.println(a1.d);       // ❌ CTE: d is hidden behind Animal reference
		// System.out.println(a1.g);       // ❌ CTE: g is hidden behind Animal reference

		// 3. Upcasted to Object (Only Object members visible!)
		Object o1 = new Dog();
		System.out.println(o1.toString()); // Object class
		// System.out.println(o1.a);       // ❌ CTE
		// System.out.println(o1.d);       // ❌ CTE
	}
}
```

---

## 3. Downcasting, `ClassCastException` & `instanceof` Operator

### A. What is Downcasting?
> **Downcasting:** Converting an upcasted **Parent reference variable** back into a **Child reference type** to regain access to child-specific members.
* **Mandatory Syntax:** Downcasting is **never implicit**—it **must be performed explicitly** using `(ChildClass)`:
  ```java
  Animal a = new Dog(); // Upcasting
  // System.out.println(a.d); // ❌ CTE

  Dog d = (Dog) a;            // Explicit Downcasting
  System.out.println(d.d);    // ✅ Prints 20!
  ```

### B. `ClassCastException` (Runtime Trap)
> **`ClassCastException`:** A runtime exception (`java.lang.ClassCastException`) thrown by the JVM when you try to downcast a parent reference to a subclass type, **but the actual Heap object does NOT contain an instance of that subclass**.

```java
Animal a = new Animal(); // Heap object contains ONLY [Object, Animal] — NO Dog!
Dog d = (Dog) a;         // ✅ Compiles (Dog IS-A Animal),
                         // ❌ THROWS ClassCastException at Runtime!
```

### C. Safe Downcasting Using `instanceof` Operator
> **`instanceof` Operator:** A binary relational operator that checks at runtime whether an object reference actually points to an instance of the specified class (or its subclasses), returning `true` or `false`.

* **Syntax:** `objectRef instanceof ClassName`

### Practical Implementation in Eclipse (`nonprimitiveTypeCasting/Driver.java`)
* **Package:** `nonprimitiveTypeCasting`
* **File:** `Driver.java`

```java
package nonprimitiveTypeCasting;

public class Driver {

	// Generalized method accepting ANY object via Upcasting to Object
	public static void print(Object o) {
		System.out.println(o.toString());

		// Safe Downcasting using instanceof prevents ClassCastException!
		if (o instanceof Animal) {
			Animal a = (Animal) o;
			System.out.println(a.a);
		}
		if (o instanceof Dog) {
			Dog d = (Dog) o;
			System.out.println(d.d);
		}
		if (o instanceof GermalShepherd) {
			GermalShepherd g = (GermalShepherd) o;
			System.out.println(g.g);
		}
	}

	public static void main(String[] args) {
		print(new Dog()); // Prints toString(), 10, 20 (safely skips GermalShepherd!)
	}
}
```

---

## 4. Upcasting vs. Downcasting Summary

| Feature | Upcasting | Downcasting |
| :--- | :--- | :--- |
| **Direction** | Child reference $\rightarrow$ Parent reference | Parent reference $\rightarrow$ Child reference |
| **Implicit or Explicit?** | **Implicit** (or optional explicit) | **Explicit ONLY** via `(ChildType)` |
| **Member Access** | Loses access to child-specific members | Regains access to child-specific members |
| **Risk of `ClassCastException`?** | ❌ **Never** (always safe) | ✅ **Yes** (if Heap object isn't an instance of target child) |

---

## 🎯 Interview Questions & Answers

**Q1. If `Animal a = new Dog();`, does upcasting create a new object or modify the existing Heap object?**
> **Neither!** Upcasting only changes the **reference variable type** (`Animal`) in Stack memory. The physical object in Heap memory remains untouched as a `Dog` instance.

**Q2. Why does `GermalShepherd g = (GermalShepherd) a;` compile without errors when `Animal a = new Dog();`, yet crash at runtime?**
> At **compile time**, the compiler only verifies whether `GermalShepherd` has an `IS-A` relationship with `Animal`—which is true. At **runtime**, the JVM inspects the actual Heap object (`new Dog()`), sees it does not contain `GermalShepherd`, and throws **`ClassCastException`**.

**Q3. How do you prevent `ClassCastException` during downcasting?**
> Always guard the downcast with an **`instanceof`** check (`if (a instanceof Dog) { Dog d = (Dog) a; }`).

**Q4. What does `null instanceof Object` return?**
> It always returns **`false`** (it never throws a `NullPointerException`).
# 📌 Topic 41: Polymorphism, Method Overriding & Runtime Binding

## 1. Polymorphism Overview
> **Polymorphism:** Derived from two Greek words—**Poly** (*Many*) and **Morphs** (*Forms*). It is the ability of a single method or object reference to take **multiple forms / behaviors**.

```mermaid
flowchart TD
    POLY["Polymorphism"] --> CTP["1. Compile-Time Polymorphism<br/>(Static / Early Binding)"]
    POLY --> RTP["2. Run-Time Polymorphism<br/>(Dynamic / Late Binding / Dynamic Method Dispatch)"]
    CTP --> CTP1["Achieved via: Method Overloading<br/>Resolved by: Compiler (javac)"]
    RTP --> RTP1["Achieved via: Inheritance + Upcasting + Method Overriding<br/>Resolved by: JVM at Runtime"]
```

---

## 2. Method Overriding & Its Rules
> **Method Overriding:** Inheriting a non-static method from a parent class (superclass) and **providing a new implementation body** for it in the child class (subclass) while keeping the method declaration the same.

* **Annotation Tip:** Adding `@Override` above the child method is strongly recommended—it tells the compiler to verify you are genuinely overriding a parent method (catching spelling mistakes at compile time!).

### Rules to Achieve Method Overriding
1. **Inheritance (`IS-A`) is mandatory.**
2. **Same Method Signature:** Method name and formal parameter list must be **identical** to the parent method.
3. **Return Type Rule:** Must be the **same return type** (for primitives) or a **covariant return type** (a child class of the parent's return type—e.g., parent returns `Animal`, child returns `Dog`).
4. **Visibility Rule:** The overriding method in the child class must have **equal or higher visibility** than the parent method (never weaker!):
   $$\text{private (cannot override)} \quad | \quad \text{default} \le \text{protected} \le \text{public}$$
5. **Methods That CANNOT Be Overridden:**
   * **`private` methods** *(invisible to child classes)*
   * **`static` methods** *(bound at compile time to the class; rewriting one in a child is **Method Hiding**, not Overriding)*
   * **`final` methods** *(explicitly locked against modification)*
   * **Constructors** *(not inherited)*

---

## 3. Compile-Time Binding (CTB) vs. Run-Time Binding (RTB)

When you call an overridden method using an **upcasted parent reference** (`Animal a = new Dog(); a.sound();`):
1. **At Compile Time (`CTB`):** The compiler (`javac`) checks the **reference type (`Animal`)** to verify `sound()` exists in `Animal` and provisionally binds the call to `Animal.sound()`.
2. **At Run Time (`RTB` / Dynamic Method Dispatch):** The JVM inspects the **actual Heap object (`new Dog()`)**, overrides the compile-time link, and executes **`Dog`'s `sound()` method**!

### Practical Implementation in Eclipse (`ploymorphism/` Package)
*(Note: Package name in your Eclipse project is `ploymorphism`.)*

```java
package ploymorphism;

public class Animal {
	public void sound() {
		System.out.println("Animal sound.");
	}
}

public class Dog extends Animal {
	@Override
	public void sound() {
		System.out.println("Dog Sound.");
	}
}

public class Cat extends Animal {
	@Override
	public void sound() {
		System.out.println("Meow Meow");
	}
}

public class PersianCat extends Cat {
	@Override
	public void sound() {
		System.out.println("Meow ghop ghop");
	}
}
```

* **Package:** `ploymorphism`
* **File:** `Driver.java`

```java
package ploymorphism;

public class Driver {
	public static void main(String[] args) {
		Animal a = new Dog();
		a.sound();  // CTB -> Animal, RTB -> Dog        => Output: Dog Sound.

		Animal a1 = new Cat();
		a1.sound(); // CTB -> Animal, RTB -> Cat        => Output: Meow Meow

		Animal a2 = new PersianCat();
		a2.sound(); // CTB -> Animal, RTB -> PersianCat => Output: Meow ghop ghop
	}
}
```

### Output
```text
Dog Sound.
Meow Meow
Meow ghop ghop
```

---

## 4. Method Overloading vs. Method Overriding (Interview Classic)

| Feature | Method Overloading | Method Overriding |
| :--- | :--- | :--- |
| **Polymorphism Type** | **Compile-Time** (Static / Early Binding) | **Run-Time** (Dynamic / Late Binding) |
| **Where It Happens** | Within the **same class** | Between **Parent and Child classes** (`IS-A` required) |
| **Method Name** | Same | Same |
| **Parameter List** | **Must be DIFFERENT** | **Must be IDENTICAL** |
| **Return Type** | Can be same or different | Must be same (or covariant subtype) |
| **Visibility (`public`/`protected`)** | No restriction | Must be **equal or higher** than parent |
| **`static` / `private` / `final`?** | ✅ Can be overloaded | ❌ Cannot be overridden |
| **Resolved By** | **Compiler (`javac`)** based on reference/args | **JVM** at runtime based on actual Heap object |

---

## 🎯 Interview Questions & Answers

**Q1. What are the 3 ingredients required to achieve Run-Time Polymorphism in Java?**
> **Inheritance (`IS-A`)** + **Upcasting** (`Parent ref = new Child();`) + **Method Overriding**.

**Q2. What happens if you redefine a `static` method with the same signature in a subclass?**
> That is **Method Hiding**, NOT Method Overriding! Because `static` methods undergo **Compile-Time Binding** based on the **reference type** rather than the Heap object type, calling `a.staticMethod()` on `Animal a = new Dog();` still runs `Animal`'s static method.

**Q3. Why can't you reduce the visibility of an overridden method (e.g., changing `public void sound()` in `Animal` to `protected void sound()` in `Dog`)?**
> Because of Upcasting (`Animal a = new Dog();`). Callers using `Animal` expect `public` access to `sound()`. Allowing `Dog` to restrict it would break callers at runtime, so Java blocks it with a Compile-Time Error.

**Q4. Can we override variables (fields) in Java?**
> **No!** Only non-static **methods** are polymorphic (resolved at runtime). Instance variables undergo **variable hiding/shadowing** and are always resolved at **compile time** based on the **reference type** (`Animal a = new Dog();` accesses `Animal`'s variable, not `Dog`'s!).
# 📌 Topic 42: Access Modifiers Master Visibility Matrix

## 1. The 4 Access Modifiers in Java
Access modifiers control **where** a class or class member (variable, method, constructor) can be accessed across classes and packages—from most restrictive (`private`) to least restrictive (`public`):

$$\text{private} \;<\; \text{default (package-private)} \;<\; \text{protected} \;<\; \text{public}$$

---

## 2. Master Visibility Matrix

| Access Modifier | Inside Same Class | Outside Class (Same Package) | Outside Package (Subclass via Inheritance) | Outside Package (Non-Subclass) |
| :--- | :---: | :---: | :---: | :---: |
| **`private`** | ✅ | ❌ | ❌ | ❌ |
| **`default`** *(no keyword)* | ✅ | ✅ | ❌ | ❌ |
| **`protected`** | ✅ | ✅ | ✅ *(via child ref / inheritance)* | ❌ |
| **`public`** | ✅ | ✅ | ✅ | ✅ |

---

## 3. Detailed Behavior of Each Modifier

1. **`private`:**
   * Highest restriction—visible **only inside the exact class** where it is declared.
   * Foundation of **Encapsulation / Data Hiding** (exposed safely via `public` getters/setters).
   * *Note:* Cannot be used on top-level classes.
2. **`default` (Package-Private):**
   * Applied automatically when **no access keyword** is written (you never write the word `default` before a class/method for access control).
   * Visible anywhere inside the **same package**, but completely invisible outside that package (even to subclasses!).
3. **`protected`:**
   * Visible everywhere in the **same package**, **plus** inside subclasses located in **other packages**.
   * **Crucial Cross-Package Trap:** Inside a subclass (`package2.Child extends package1.Parent`), you can access a `protected` parent member directly or through a **child reference** (`Child c = new Child(); c.protField;`), **NOT** through a direct parent object (`Parent p = new Parent(); p.protField;` $\rightarrow$ Compile-Time Error!).
4. **`public`:**
   * Lowest restriction—accessible globally from **any class in any package**.

---

## 4. Where Each Modifier Can Be Applied

| Target | `public` | `protected` | `default` | `private` |
| :--- | :---: | :---: | :---: | :---: |
| **Top-level `class` / `interface` / `enum`** | ✅ | ❌ | ✅ | ❌ |
| **Variables, Methods, Constructors, Inner Classes** | ✅ | ✅ | ✅ | ✅ |
| **Local Variables (inside a method)** | ❌ | ❌ | *(block-scoped only)* | ❌ |

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between `default` and `protected` access modifiers?**
> Both allow access everywhere within the **same package**. However, outside the package, **`default`** members cannot be accessed at all (not even by subclasses), whereas **`protected`** members **can** be accessed by subclasses in other packages via inheritance.

**Q2. Can a top-level class be `private` or `protected`?**
> **No.** Top-level classes can only be **`public`** or **`default`** (package-private). Marking a top-level class `private` or `protected` causes a Compile-Time Error (only nested/inner classes can use `private` and `protected`).

**Q3. In a different package (`pkg2`), `class Child extends pkg1.Parent`. Can `Child` access a `protected` variable of `Parent` using `Parent p = new Parent(); p.x;`?**
> **No!** Outside `Parent`'s package, a subclass can access `Parent`'s `protected` member **only via inheritance** (directly as `x` / `this.x` or using a `Child` reference `c.x`)—never through a plain `Parent` reference.

**Q4. Can we apply `private` or `public` to a local variable inside `main()`?**
> **No.** Local variables exist only inside their `{ ... }` method/block scope, so access modifiers (`public`, `private`, `protected`) cannot be applied to them (causes a Compile-Time Error).

# 📌 Topic 42.1: Abstraction (`abstract` Classes & `abstract` Methods)

## 1. Core Concept
> **Abstraction:** Hiding complex internal implementation details and showing only the **essential functionality (method overview / signature)** to the user.
> * *Real-World Examples:* Pressing a car's brake pedal (you know it stops the car, without needing to see the hydraulic pipes); clicking "Book Cab" in Uber without seeing the internal dispatch logic.

### 2 Ways to Achieve Abstraction in Java
1. **`abstract` Class** $\rightarrow$ **Partial Abstraction ($0\%$ to $100\%$)**
2. **`interface`** $\rightarrow$ **Complete Abstraction ($100\%$)**

---

## 2. Concrete vs. Abstract Methods

| Feature | Concrete (Complete) Method | Abstract (Incomplete) Method |
| :--- | :--- | :--- |
| **Structure** | Has **both** header and `{ ... }` implementation body | Has **only** header ending with `;` (NO `{ }` body) |
| **`abstract` Keyword** | Not used | **Mandatory** (`public abstract void book();`) |
| **Where Allowed** | Normal classes and `abstract` classes | **Only inside `abstract` classes** (or interfaces) |

---

## 3. Rules of an `abstract` Class
1. **Keyword Mandatory:** If a class contains **even ONE `abstract` method**, the class **must** be marked `abstract` (otherwise Compile-Time Error). *(An `abstract` class can also have zero abstract methods to block direct instantiation.)*
2. **No Direct Instantiation:** You **cannot** create an object of an `abstract` class (`new Cab();` $\rightarrow$ ❌ CTE), because it is incomplete. However, you **can create reference variables** (`Cab c;`) for **Upcasting / Run-Time Polymorphism**.
3. **Subclass Responsibility (2 Options):** Any class extending an `abstract` class **must** either:
   * Override and implement **ALL** inherited `abstract` methods, **OR**
   * Declare the subclass itself as **`abstract`** (passing the responsibility to a grandchild class).
4. **Allowed Members Inside an `abstract` Class:**
   * Both concrete and abstract methods
   * `static`, `non-static`, and `final` variables
   * **Constructors** *(invoked via `super()` when a concrete child object is created!)*
   * `static` and non-static initializer blocks
5. **Illegal Keyword Combinations with `abstract`:**
   * `abstract` + `final` $\rightarrow$ ❌ CTE (`final` blocks inheritance/overriding; `abstract` requires it)
   * `abstract` + `static` $\rightarrow$ ❌ CTE (`static` methods cannot be overridden)
   * `abstract` + `private` $\rightarrow$ ❌ CTE (`private` methods are invisible to subclasses)

---

## 4. Practical Implementation in Eclipse (`abstraction/` Package)

Your Eclipse project models an Uber/Ola `Cab` booking system using an `abstract` parent class `Cab` and specialized concrete subclasses (`Mini`, `Sedan`, `Suv`):

* **Package:** `abstraction`
* **Files:** `Cab.java`, `Mini.java`, `Sedan.java`, `Suv.java`, `Driver.java`

```java
package abstraction;

public abstract class Cab {
	// Abstract method: forces every cab type to define its own booking behavior
	public abstract void Book();
}
```

```java
package abstraction;

public class Mini extends Cab {
	@Override
	public void Book() {
		System.out.println("Mini Booked");
	}
}

public class Sedan extends Cab {
	@Override
	public void Book() {
		System.out.println("Sedan Booked");
	}
}

public class Suv extends Cab {
	@Override
	public void Book() {
		System.out.println("SUV booked.");
	}
}
```

```java
package abstraction;

public class Driver {
	public static void main(String[] args) {
		// Cab c = new Cab(); // ❌ CTE: Cannot instantiate abstract class

		// Upcasting to abstract parent reference -> Run-Time Polymorphism!
		Cab a1 = new Mini();
		a1.Book();

		Cab a2 = new Sedan();
		a2.Book();

		Cab a3 = new Suv();
		a3.Book();
	}
}
```

### Output
```text
Mini Booked
Sedan Booked
SUV booked.
```

---

## 5. Multilevel Abstraction Flow (`Vehicles` $\rightarrow$ `RoyalEnfield` $\rightarrow$ `EnfieldModels`)

If a subclass implements only *some* inherited abstract methods, it must stay `abstract` until a concrete grandchild completes the rest:

```mermaid
classDiagram
    class Vehicles {
        <<abstract>>
        +price()
        +noOfWheels()*
    }
    class RoyalEnfield {
        <<abstract>>
        +noOfWheels()
        +models()*
    }
    class EnfieldModels {
        +models()
    }
    Vehicles <|-- RoyalEnfield
    RoyalEnfield <|-- EnfieldModels
```

---

## 🎯 Interview Questions & Answers

**Q1. If we cannot create an object of an `abstract` class using `new`, why does Java allow constructors inside an `abstract` class?**
> Whenever a concrete child class is instantiated (`new Mini()`), its constructor calls **`super()`**, which executes the `abstract` parent class constructor to initialize any parent instance variables!

**Q2. Can an `abstract` class have zero `abstract` methods?**
> **Yes!** Marking a class with only concrete methods as `abstract` prevents developers from creating standalone objects of that base class directly while still letting subclasses inherit its concrete methods.

**Q3. Can we declare an `abstract` method as `static`, `final`, or `private`?**
> **No, never.** An `abstract` method must be overridden in a child class—`static` (class-bound), `final` (locked), and `private` (hidden from child) all block overriding and cause Compile-Time Errors.

**Q4. Why can't we instantiate an `abstract` class directly with `new Cab()`?**
> Because an `abstract` class is an incomplete blueprint (its abstract methods have no body). If `new Cab()` were allowed, calling `c.Book()` would have no code to execute.

# 📌 Topic 42.2: Interfaces (`interface` & `implements`) & Abstract Class vs. Interface

## 1. Core Concept
> **Interface:** A pure blueprint / behavioral contract declared with the **`interface`** keyword that specifies **what a class must do** without dictating **how it does it**—achieving **$100\%$ abstraction** and **Multiple Inheritance** in Java.

### Implicit Modifiers Added Automatically by `javac`
1. **Variables:** Every variable inside an interface is **implicitly `public static final`** (a global constant)—so it **must be initialized at declaration**.
   ```java
   interface Config {
   	int MAX_USERS = 100; // Compiler treats as: public static final int MAX_USERS = 100;
   }
   ```
2. **Methods (Pre-Java 8):** Every regular method inside an interface is **implicitly `public abstract`**.
   ```java
   interface Payment {
   	void pay(); // Compiler treats as: public abstract void pay();
   }
   ```

> **Classic Compile-Time Trap (Look at `abstraction/UPI.java` in your Eclipse project!):**
> Because interface methods are implicitly **`public`**, any class implementing the interface **MUST write `public`** when overriding them! If you write `void pay() { }` without `public`, Java assigns weaker `default` visibility and throws a **Compile-Time Error** (`attempting to assign weaker access privileges`).

### Java 8 & Java 9 Interface Enhancements
* **Java 8 `default` Methods (`default void log() { ... }`):** Concrete instance methods so new features can be added to existing interfaces without breaking older implementing classes.
* **Java 8 `static` Methods (`static void helper() { ... }`):** Utility methods belonging to the interface itself, invoked strictly via `InterfaceName.helper()` (not inherited by implementing classes).
* **Java 9 `private` Methods (`private void common() { ... }`):** Helper methods used internally to share logic between multiple `default` methods inside the same interface.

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
package abstraction;

interface Camera {
	void capture();
}

interface MusicPlayer {
	void play();
}

// Multiple Inheritance via interfaces using 'implements'
class SmartPhone implements Camera, MusicPlayer {
	@Override
	public void capture() {
		System.out.println("Capturing 4K photo");
	}

	@Override
	public void play() {
		System.out.println("Playing audio");
	}
}

public class PhoneDriver {
	public static void main(String[] args) {
		Camera cam = new SmartPhone(); // Interface reference (Loose coupling)
		cam.capture();

		MusicPlayer mp = new SmartPhone();
		mp.play();
	}
}
```
* **Why Multiple Inheritance Works Here:**
  1. **No Constructor Ambiguity:** Interfaces have **no constructors**, so `super()` never faces conflicting parent constructors.
  2. **No Method Ambiguity:** Even if both interfaces declare `void start();`, `SmartPhone` writes **one unified implementation** `public void start()`.

### Corrected Eclipse Example (`abstraction/Payment.java` & `UPI.java`)
* **Package:** `abstraction`

```java
package abstraction;

public interface Payment {
	void pay(); // Implicitly public abstract
}
```

```java
package abstraction;

public class UPI implements Payment {
	@Override
	public void pay() { // 'public' is MANDATORY here!
		System.out.println("UPI payment successful.");
	}
}
```

---

## 3. Master Comparison: `abstract` Class vs. `interface`

| Feature | `abstract` Class | `interface` |
| :--- | :--- | :--- |
| **Keyword** | `abstract class ClassName` | `interface InterfaceName` |
| **Abstraction Level** | **Partial ($0\%$ to $100\%$)** | **Complete ($100\%$)** *(before Java 8 `default`/`static`)* |
| **Methods Allowed** | Both **concrete** and **`abstract`** methods | Implicitly **`public abstract`** *(plus `default`, `static`, `private` in Java 8/9+)* |
| **Variables Allowed** | Any modifier (`private`, `protected`, `static`, non-final, etc.) | Implicitly **`public static final` constants ONLY** |
| **Constructors** | ✅ **Allowed** (called via `super()`) | ❌ **Not Allowed** |
| **Initializer Blocks** | ✅ Allowed | ❌ Not Allowed |
| **Inheritance Keyword** | Subclass uses **`extends`** | Class uses **`implements`**; Interface uses **`extends`** |
| **Multiple Inheritance** | ❌ **Not supported** (1 parent class max) | ✅ **Supported** (`implements A, B, C`) |
| **When to Choose** | Related classes sharing **common state/code** | Unrelated classes sharing a **common behavioral contract** |

---

## 🎯 Interview Questions & Answers

**Q1. Why do you get a Compile-Time Error if you write `void pay() { }` without `public` inside a class implementing `interface Payment`?**
> Because every method in an interface is **implicitly `public abstract`**. Omitting `public` in the implementing class gives it `default` package-private visibility, violating the overriding rule that subclass visibility cannot be weaker than the parent/interface method.

**Q2. What is a Marker Interface? Give 2 examples.**
> A **Marker (Tagging) Interface** is an empty interface with **zero methods and zero constants**, used to signal special capabilities to the JVM at runtime. Examples: **`java.io.Serializable`** and **`java.lang.Cloneable`**.

**Q3. What is a Functional Interface?**
> An interface containing **strictly ONE abstract method** (SAM — Single Abstract Method), optionally marked with `@FunctionalInterface`, used as the target for **Java 8 Lambda Expressions** (e.g., `Runnable`, `Comparable`, `Comparator`).

**Q4. Can an interface extend a class, or can an interface implement another interface?**
> **No** to both! An interface can **only `extend` one or more interfaces** (`interface C extends A, B`), and a class **`implements`** interfaces (`class Impl implements A, B`).
# 📌 Topic 43: The `java.lang.Object` Class & Its Core Methods

## 1. Overview of `java.lang.Object`
* Defined in the **`java.lang`** package (automatically imported into every Java file).
* It is the **implicit root superclass** of every predefined and user-defined class in Java.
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

## 2. Deep Dive: `toString()`, `equals()` & `hashCode()`

### A. `toString()`
* **Default `Object` Behavior:** Returns `ClassName@HexadecimalHashCode` (e.g., `Student@2f92e0f4`).
  *(Java never exposes the raw physical RAM address—the hex number comes from the object's `hashCode()`.)*
* **Implicit Call:** Whenever you print an object reference (`System.out.println(s1);`), Java automatically calls `s1.toString()`.
* **Why Override?** To display **meaningful object data** (like `rollNo`, `name`, `age`) instead of `Student@2f92e0f4`.

### B. `equals(Object obj)`
* **Default `Object` Behavior:** Uses `==` internally (`return (this == obj);`), comparing **memory references** rather than object content!
* **Why Override?** To compare **actual object state/values** (e.g., checking whether two `Student` objects have identical `rollNo`, `name`, and `age`).

### C. `hashCode()`
* **Default `Object` Behavior:** Generates an integer hash code derived from the object's memory identity.
* **Why Override? (`equals()`–`hashCode()` Contract):**
  * If `s1.equals(s2)` is **`true`**, then `s1.hashCode() == s2.hashCode()` **MUST also be `true`**!
  * Essential for hash-based collections (`HashSet`, `HashMap`) to store and find objects correctly.

### `==` Operator vs. `.equals()` Method (Interview Classic)

| Feature | `==` Operator | `.equals()` Method |
| :--- | :--- | :--- |
| **Type** | Relational **operator** | **Method** defined in `java.lang.Object` |
| **For Primitives** | Compares **actual values** (`10 == 10` $\rightarrow$ `true`) | Cannot be called on primitives |
| **For Objects (Default)** | Compares **memory references (addresses)** | Same as `==` unless overridden |
| **For Objects (Overridden)** | Still compares **memory addresses** | Compares **object content / fields** (e.g., `String`, `Student`) |

---

## 3. Practical Implementation (`Student` Overriding All Three Methods)

```java
package objects;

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
			return true; // Same memory reference -> definitely equal
		if (obj == null || getClass() != obj.getClass())
			return false; // Null or different class -> not equal
		Student other = (Student) obj; // Downcast to compare fields
		return age == other.age && Objects.equals(name, other.name) && rollNo == other.rollNo;
	}

	public static void main(String[] args) {
		Student s1 = new Student(1, "Sahil", 23);
		Student s2 = new Student(1, "Sahil", 23);

		System.out.println(s1);             // Implicitly calls s1.toString()
		System.out.println(s1 == s2);       // false (two different Heap objects)
		System.out.println(s1.equals(s2));  // true  (same content!)
		System.out.println(s1.hashCode() == s2.hashCode()); // true (contract satisfied!)
	}
}
```
* **Output:**
```text
Student [rollNo=1, name=Sahil, age=23]
false
true
true
```

---

## 🎯 Interview Questions & Answers

**Q1. Why are `wait()`, `notify()`, `notifyAll()`, and `getClass()` declared `final` inside the `Object` class?**
> Because they are core JVM thread-coordination and runtime-type-identification primitives. Making them `final` prevents subclasses from overriding them and breaking thread synchronization or type safety.

**Q2. What happens if you override `equals()` in a class without overriding `hashCode()`?**
> Two objects with identical data will return `true` for `s1.equals(s2)`, yet produce **different `hashCode()` integers**. When used in a `HashSet` or as keys in a `HashMap`, duplicate objects get inserted and lookups fail.

**Q3. If `s1.hashCode() == s2.hashCode()` is `true`, must `s1.equals(s2)` also be `true`?**
> **Not necessarily!** Due to hash collisions, two unequal objects can occasionally share the same `hashCode()`. However, the reverse is strictly required: if `s1.equals(s2)` is `true`, their `hashCode()` values **must** be equal.

**Q4. Why do we check `if (obj == null || getClass() != obj.getClass())` before downcasting inside `equals(Object obj)`?**
> Checking `obj == null` avoids a `NullPointerException`, and checking `getClass()` (or `instanceof`) prevents a `ClassCastException` if someone passes an unrelated object like `s1.equals("Sahil")`.
# 📌 Topic 44: `String`, `StringBuffer` & `StringBuilder`

## 1. Core Characteristics of Each Class

### 1. `String` (Immutable)
* **Immutable:** Once a `String` object is created, its character content **cannot be modified**. Any modification (`concat()`, `toUpperCase()`, `+`) creates a **brand-new `String` object** in memory.
* **Memory Storage (SCP vs. Heap):**
  * **String Literals (`String s1 = "Java";`):** Stored in a special memory region inside Heap called the **String Constant Pool (SCP)** so identical literals reuse the exact same object (saving RAM).
  * **`new String("Java")`:** Always allocates a **new separate object in regular Heap memory** (and places `"Java"` in SCP if it isn't already there).
* **Thread-Safe:** Inherently thread-safe because its content can never change.

```mermaid
flowchart LR
    subgraph STACK ["Stack"]
        S1["s1"]
        S2["s2"]
        S3["s3"]
    end
    subgraph HEAP ["Heap Memory"]
        subgraph SCP ["String Constant Pool (SCP)"]
            LIT["&quot;Java&quot; (0x10)"]
        end
        OBJ["new String(&quot;Java&quot;) (0x20)"]
    end
    S1 --> LIT
    S2 --> LIT
    S3 --> OBJ
```
* `s1 == s2` $\rightarrow$ **`true`** (same SCP address `0x10`)
* `s1 == s3` $\rightarrow$ **`false`** (`0x10` vs `0x20`)
* `s1.equals(s3)` $\rightarrow$ **`true`** (`String` overrides `equals()` to compare text content!)

---

### 2. `StringBuffer` (Mutable & Thread-Safe)
* **Mutable:** Modifies characters **in-place** (`append()`, `insert()`, `delete()`, `reverse()`) without creating extra objects on every change.
* **Thread-Safe (Synchronized):** Its methods are **`synchronized`**, allowing only one thread at a time to modify it. Because of lock overhead, it is **slower than `StringBuilder`**.
* **Storage:** Standard **Heap memory** (default initial capacity: **16 characters**).
* **Best Use Case:** Frequent string modifications in **multi-threaded** code.

---

### 3. `StringBuilder` (Mutable & High-Performance)
* **Mutable:** Modifies characters directly in Heap memory without creating new objects.
* **Not Thread-Safe (Not Synchronized):** Has zero synchronization overhead, making it the **fastest** choice for string modifications.
* **Storage:** Standard **Heap memory** (default initial capacity: **16 characters**).
* **Best Use Case:** Frequent string modifications (such as building strings inside loops) in **single-threaded** code.

---

## 2. Master Comparison Table

| Feature | `String` | `StringBuffer` | `StringBuilder` |
| :--- | :--- | :--- | :--- |
| **Mutability** | **Immutable** | **Mutable** | **Mutable** |
| **Thread Safety** | **Thread-safe** *(inherently)* | **Thread-safe** | **Not thread-safe** |
| **Synchronization** | Not applicable | **Synchronized** | **Not synchronized** |
| **Performance** | **Slowest** for repeated edits | **Moderate** *(lock overhead)* | **Fastest** for repeated edits |
| **Memory Storage** | **String Constant Pool (SCP)** / Heap | **Heap** *(default capacity: 16)* | **Heap** *(default capacity: 16)* |
| **Introduced In** | **Java 1.0** | **Java 1.0** | **Java 1.5 (Java 5)** |

---

## 3. Immutability Proof & Essential Methods

```java
package stringdemo;

public class StringVsBuilderDemo {
	public static void main(String[] args) {
		// 1. String Immutability
		String s = "Hello";
		s.concat(" World");           // Creates new "Hello World" object, NOT assigned to s!
		System.out.println(s);        // Output: Hello

		s = s.concat(" World");       // Reassigned to the new object
		System.out.println(s);        // Output: Hello World

		// 2. StringBuilder Mutability (modifies in-place)
		StringBuilder sb = new StringBuilder("Hello");
		sb.append(" World");          // Modifies same object!
		System.out.println(sb);       // Output: Hello World
	}
}
```

### Frequently Used `String` Methods
* `length()`, `charAt(index)`, `substring(start, end)`, `trim()` *(removes leading/trailing spaces)*
* `equals(str)`, `equalsIgnoreCase(str)`, `contains(str)`
* `toUpperCase()`, `toLowerCase()`, `replace(old, new)`, `split(regex)`

---

## 🎯 Interview Questions & Answers

**Q1. Why did Java designers make `String` immutable?**
> 1. **String Constant Pool (SCP) Savings:** Multiple variables can safely share the exact same `"Java"` literal in SCP without one variable corrupting the text for others.
> 2. **Security:** Strings hold database URLs, usernames, passwords, and file paths—immutability prevents tampering after validation.
> 3. **HashCode Caching:** Because content never changes, `hashCode()` is cached once, making `String` ideal as a `HashMap` key.
> 4. **Thread Safety:** Immutable objects can be shared across threads with zero synchronization overhead.

**Q2. How many objects are created when you execute `String s = new String("Hello");` (assuming `"Hello"` is not yet in SCP)?**
> **Two objects** are created:
> 1. One `"Hello"` literal in the **String Constant Pool (SCP)** (for future literal reuse).
> 2. One separate `"Hello"` object in **regular Heap memory** (referenced by `s`).

**Q3. Why are `StringBuffer` and `StringBuilder` not stored in the String Constant Pool?**
> Because the SCP shares objects across variables—if two variables pointed to the same mutable `StringBuffer` in SCP and one appended text, the other variable's value would silently change! Hence, mutable classes reside only in standard Heap memory.

**Q4. When should you use `String` vs. `StringBuilder` vs. `StringBuffer`?**
> Use **`String`** for fixed text that rarely changes; **`StringBuilder`** for heavy string building in single-threaded code (fastest); and **`StringBuffer`** only when multiple threads modify the same buffer concurrently.


# 📌 Topic 44.1: The `final` Keyword & Creating Immutable Classes

## 1. The `final` Non-Access Modifier
> **`final`:** A Java keyword used to restrict modification. Its exact meaning depends on whether you apply it to a **variable**, a **method**, or a **class**.

| Applied To | Effect of `final` | Example |
| :--- | :--- | :--- |
| **`final` Variable** | Value **cannot be reassigned** once initialized (**Constant**) | `final double PI = 3.14159;` |
| **`final` Method** | **Cannot be overridden** by any subclass | `public final void showRules() { }` |
| **`final` Class** | **Cannot be inherited (extended)** by any subclass | `public final class String { }` |

---

## 2. Deep Dive: `final` Variables & Interview Traps

### A. Blank `final` Variable
A `final` instance variable declared **without** an initial value is called a **Blank `final` Variable**.
* **Rule:** Every constructor in the class **must** initialize it (or an instance initializer `{ ... }` block must), otherwise the compiler throws an error (`variable might not have been initialized`).
* **Static Blank `final`:** Must be initialized inside a `static { ... }` block.

```java
public class Citizen {
	// Blank final variable: unique per citizen, cannot be changed once set!
	final String aadhaarNumber;

	public Citizen(String aadhaarNumber) {
		this.aadhaarNumber = aadhaarNumber; // Valid: initialized once in constructor
	}
}
```

### B. The `final` Reference Variable Trap (Huge Interview Favorite!)
If a reference variable is `final`, **you cannot point it to a DIFFERENT object**, **BUT you CAN still modify the internal state of that object** (if the object is mutable)!

```java
final StringBuilder sb = new StringBuilder("Hello");
sb.append(" Java");                 // ✅ VALID! Modifies internal content of the same object
System.out.println(sb);             // Output: Hello Java

// sb = new StringBuilder("New");   // ❌ CTE: cannot assign a value to final variable sb!
```

---

## 3. `final` Methods & `final` Classes
* **`final` Method:** Prevents subclasses from changing critical logic (`@Override` fails with CTE). *(Note: `final` methods ARE inherited and CAN be overloaded.)*
* **`final` Class:** Prevents inheritance completely (`class MyString extends String` fails with CTE). Examples in JDK: **`String`**, **`Integer`**, **`Double`**, **`Math`**, **`System`**.
* **Illegal Combinations:** `final` + `abstract` is **never allowed** on a class or method because `abstract` demands overriding/inheritance while `final` forbids it.

---

## 4. How to Create a Custom Immutable Class (Top Interview Question!)
> **Immutable Class:** A class whose object's state **cannot be changed** after creation (just like `java.lang.String`).

### The 5-Step Recipe for an Immutable Class
1. Declare the **class as `final`** (so subclasses cannot override getters to fake mutability).
2. Make all fields **`private` and `final`** (data hiding + single initialization).
3. Provide **NO setter methods**.
4. Initialize all fields via a **parameterized constructor** (making a **defensive copy** of any mutable object passed in, like `Date` or `List`).
5. In getter methods, return **defensive copies** for any mutable fields (so callers cannot mutate the internal object).

```java
package immutability;

// 1. Class is final
public final class Employee {
	// 2. Fields are private & final
	private final int id;
	private final String name;

	// 3. Initialized once in constructor
	public Employee(int id, String name) {
		this.id = id;
		this.name = name; // String is already immutable
	}

	// 4. Only getters (NO setters!)
	public int getId() {
		return id;
	}

	public String getName() {
		return name;
	}
}
```

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between `final` variable vs. Immutable object?**
> * Making a reference variable **`final`** (`final StringBuilder sb`) locks the **reference** so it cannot point to another object, but the object's internal data can still change (`sb.append()`).
> * An **Immutable object** (`String`, `Integer`) ensures the **data inside the object itself** can never be modified after creation.

**Q2. What is a Blank `final` variable, and where can it be initialized?**
> A `final` variable not initialized at declaration. An instance blank `final` variable must be initialized inside **an instance initializer block `{ }` or every constructor**; a `static` blank `final` variable must be initialized inside a **`static { }` block**.

**Q3. Can a constructor be `final`?**
> **No.** Constructors are not inherited or overridden, so `final` on a constructor has no meaning and causes a Compile-Time Error.

**Q4. Can a `final` method be inherited or overloaded?**
> **Yes, both!** A `final` method is inherited by subclasses and can be overloaded—it just **cannot be overridden**.

# 📌 Topic 45: Exception Handling — Hierarchy, Keywords & Custom Exceptions

## 1. Core Concept & `Exception` vs. `Error`
> **Exception:** An unexpected event that occurs during program execution (at runtime) and disrupts the normal flow of execution—causing abnormal termination unless handled.
> * **Exception Handling** does *not* remove the bug itself; it provides an **alternate recovery path** so the program handles the failure gracefully and continues running.

| Feature | `Exception` (`java.lang.Exception`) | `Error` (`java.lang.Error`) |
| :--- | :--- | :--- |
| **Root Cause** | Application code / input mistakes (e.g., `/ by zero`, `null` access) | Severe JVM / system resource failure (e.g., RAM full, infinite recursion) |
| **Recoverable?** | **Yes** — handled with `try-catch` | **No (Irrecoverable)** — cannot be reliably recovered by code |
| **Classification** | **Checked** and **Unchecked** | Always **Unchecked** |
| **Examples** | `ArithmeticException`, `NullPointerException`, `IOException`, `SQLException` | `StackOverflowError`, `OutOfMemoryError` |

---

## 2. Exception Hierarchy & Checked vs. Unchecked

* `java.lang.Object` $\rightarrow$ `java.lang.Throwable` $\rightarrow$ **`Exception`** & **`Error`**.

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
```

### Checked vs. Unchecked Exceptions

| Feature | 1. Checked Exceptions | 2. Unchecked Exceptions |
| :--- | :--- | :--- |
| **Hierarchy Rule** | Direct subclasses of `Exception` **(excluding `RuntimeException` & its children)** | `RuntimeException` and **all its subclasses** |
| **Compiler Check** | **Checked by `javac` at compile time** — code won't compile unless handled (`try-catch`) or declared (`throws`) | **Not checked at compile time** — compiles cleanly; occurs at runtime |
| **Examples** | `IOException`, `SQLException`, `ClassNotFoundException`, `FileNotFoundException` | `ArithmeticException`, `NullPointerException`, `ArrayIndexOutOfBoundsException`, `ClassCastException`, `NumberFormatException` |

*(Note: Every exception actually occurs only at **runtime**—"Checked/Compile-Time" means the compiler forces you to prepare a handler in advance.)*

---

## 3. How JVM Handles an Exception Internally
When `int c = 10 / 0;` runs inside a method:
1. The method creates an **Exception Object** holding 3 pieces of info: **Name** (`ArithmeticException`), **Description** (`/ by zero`), and **Location / Stack Trace** (line number).
2. The JVM searches for a matching `try-catch` block inside that method.
3. If none exists, the method terminates abnormally and the JVM **propagates** the exception up the call stack to the caller (`main()`).
4. If even `main()` has no handler, the **Default Exception Handler** calls `printStackTrace()` and crashes the thread.

---

## 4. The 5 Keywords (`try`, `catch`, `finally`, `throw`, `throws`)

### A. `try`, `catch` & `finally`
* **`try { ... }`:** Wraps risky code. The moment an exception occurs at one line, **all remaining lines inside `try` are skipped** immediately.
* **`catch (ExceptionType e) { ... }`:** Catches the exception and executes recovery logic.
  * **Multi-Catch Order Rule:** Order multiple `catch` blocks from **Child (Most Specific) $\rightarrow$ Parent (Most General)** (e.g., `ArithmeticException` before `Exception`), otherwise compilation fails!
  * **Java 7 Pipe Syntax:** Catch unrelated exceptions together using `|`: `catch (ArithmeticException | ArrayIndexOutOfBoundsException e)` (see `exception/Example.java` in your Eclipse project).
* **`finally { ... }`:** Cleanup block (closing `Scanner`, files, DB connections) that **always runs**—whether an exception occurs or not, and whether it is caught or not *(only skipped if `System.exit(0)` runs or JVM crashes)*.
* **Modern Java 7+ Tip (`try-with-resources`):** Writing `try (Scanner sc = new Scanner(System.in)) { ... }` automatically closes `sc` without needing a manual `finally` block!

```java
package exception;

public class TryCatchFinallyDemo {
	public static void main(String[] args) {
		int a = 10, b = 0;
		int[] arr = new int[3];

		try {
			System.out.println("Try starts");
			arr[3] = 55;   // Throws ArrayIndexOutOfBoundsException
			int c = a / b; // Skipped!
		} catch (ArrayIndexOutOfBoundsException e) {
			System.out.println("Caught Array Index Error: " + e.getMessage());
		} catch (ArithmeticException e) {
			System.out.println("Caught Math Error: " + e.getMessage());
		} catch (Exception e) { // General parent fallback MUST come last
			System.out.println("Caught General Exception: " + e);
		} finally {
			System.out.println("Finally block: Cleanup always executes!");
		}
		System.out.println("Main ends normally");
	}
}
```

#### Valid vs. Invalid Block Combinations

| Valid | Invalid (Compile-Time Error) |
| :--- | :--- |
| ✅ `try { } catch { }` | ❌ `try { }` alone *(must have `catch` or `finally`)* |
| ✅ `try { } catch { } finally { }` | ❌ `catch { }` or `finally { }` without `try` |
| ✅ `try { } finally { }` | ❌ Any statement placed between `try` and `catch`, or `catch` and `finally` |

---

### B. `throw` vs. `throws` Comparison

| Feature | `throw` Keyword | `throws` Keyword |
| :--- | :--- | :--- |
| **Purpose** | **Explicitly creates and throws** an exception object manually | **Declares / propagates** potential exceptions to the caller method |
| **Where Used** | Inside a **method or block body** | In the **method header (signature)** |
| **Syntax** | `throw new InvalidAgeException("Too young");` | `public static void load(String s) throws ClassNotFoundException` |
| **Count Limit** | Throws **only ONE** exception object at a time | Can declare **multiple** exception classes separated by commas |
| **Primary Use** | Custom business validations | Propagating **Checked Exceptions** (`exception/Div.java` in Eclipse) |

---

## 5. Custom (User-Defined) Exceptions (`exception/InvalidAgeException.java` & `Voting.java`)

To build a custom exception:
1. Extend **`Exception`** *(Checked custom exception — caller must handle/declare)* **OR** **`RuntimeException`** *(Unchecked custom exception — cleaner for business rules)*.
2. Add a constructor taking `String s` and pass it to `super(s)` so `getMessage()` works.
3. Throw it with `throw new CustomException("message");`.

* **Package:** `exception` *(From your Eclipse project)*
* **Files:** `InvalidAgeException.java`, `Voting.java`

```java
package exception;

public class InvalidAgeException extends Exception {
	public InvalidAgeException() {
	}

	public InvalidAgeException(String s) {
		super(s); // Stores message in Throwable
	}
}
```

```java
package exception;

public class Voting {
	public static void main(String[] args) throws InvalidAgeException {
		int age = 17;
		if (age < 18) { // Note: voting requires 18+
			throw new InvalidAgeException("you can not give the vote");
		}

		System.out.println("welcome to voting booth");
		System.out.println("Thanks for votting");
	}
}
```

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between `final`, `finally`, and `finalize()`?**
> * **`final`:** Non-access modifier for constants (`final int x = 10`), preventing method overriding (`final void m1()`), and preventing class inheritance (`final class A`).
> * **`finally`:** Block used with `try-catch` to execute mandatory cleanup code whether an exception happens or not.
> * **`finalize()`:** A `protected` method in `Object` called by the Garbage Collector before destroying an unreachable object *(deprecated in Java 9+)*.

**Q2. If `try` contains `return 10;` and `finally` contains `return 20;`, what does the method return?**
> It returns **`20`**! Because `finally` always runs before the method exits, a `return` inside `finally` overrides any pending `return` from `try` or `catch` *(avoid returning inside `finally` in real code because it swallows exceptions)*.

**Q3. Why is `Throwable` the superclass of both `Exception` and `Error` instead of `Exception` extending `Error`?**
> Both `Exception` and `Error` share the ability to be thrown and caught (`getMessage()`, `printStackTrace()`), so `Throwable` defines that common behavior while separating recoverable program issues (`Exception`) from irrecoverable JVM crashes (`Error`).

**Q4. Can we write a `try` block without a `catch` block?**
> **Yes**, as long as it is followed by a **`finally` block** (`try { ... } finally { ... }`), or if it is a **try-with-resources** block (`try (Scanner sc = ...) { ... }`).

# 📌 Topic 45.1: File Handling, I/O Streams & Serialization

## 1. File Handling (`java.io`)
Java performs file operations using classes in the **`java.io`** package (many throw checked `IOException` / `FileNotFoundException`, so handle them with `try-catch` or `try-with-resources`).

### A. `File` Class (Metadata & Directory Operations)
* `File f = new File("notes.txt");` represents a file or folder path (it does **not** automatically create the physical file on disk until `f.createNewFile()` or a stream writes to it).
* Common methods: `exists()`, `createNewFile()`, `mkdir()`, `delete()`, `length()`, `getName()`.

### B. Byte Streams vs. Character Streams

| Stream Category | Base Classes | Reads / Writes | Best Used For |
| :--- | :--- | :--- | :--- |
| **Byte Streams** | `InputStream` / `OutputStream`<br/>(`FileInputStream`, `FileOutputStream`) | **8-bit raw bytes** | Images, audio, video, PDFs, serialized objects |
| **Character Streams** | `Reader` / `Writer`<br/>(`FileReader`, `FileWriter`, `BufferedReader`, `BufferedWriter`) | **16-bit Unicode characters** | Plain text files (`.txt`, `.csv`, `.java`) |

### Clean File Write & Read Example (Using `try-with-resources`)
```java
package fileio;

import java.io.*;

public class FileReadWriteDemo {
	public static void main(String[] args) {
		String path = "sample.txt";

		// 1. Write text to file (try-with-resources closes writer automatically!)
		try (BufferedWriter bw = new BufferedWriter(new FileWriter(path))) {
			bw.write("Hello Core Java!");
			bw.newLine();
			bw.write("File I/O with BufferedWriter.");
		} catch (IOException e) {
			System.out.println("Write error: " + e.getMessage());
		}

		// 2. Read text line by line
		try (BufferedReader br = new BufferedReader(new FileReader(path))) {
			String line;
			while ((line = br.readLine()) != null) {
				System.out.println(line);
			}
		} catch (IOException e) {
			System.out.println("Read error: " + e.getMessage());
		}
	}
}
```

---

## 2. Serialization & Deserialization
* **Serialization:** Converting a Java **Object** from RAM into a **byte stream** so it can be saved to a file, stored in a database, or sent across a network (`ObjectOutputStream.writeObject(obj)`).
* **Deserialization:** Reconstructing the exact Java **Object** back from that byte stream (`ObjectInputStream.readObject()`).

```mermaid
flowchart LR
    OBJ["Java Object in Heap"] -- "Serialization<br/>(ObjectOutputStream)" --> BYTES["Byte Stream<br/>(File / Network)"]
    BYTES -- "Deserialization<br/>(ObjectInputStream)" --> OBJ2["Restored Java Object in Heap"]
```

### Mandatory Requirements & Keywords
1. **`java.io.Serializable` (Marker Interface):** The class **must** implement `Serializable` (empty marker interface). Otherwise, `writeObject()` throws **`NotSerializableException`** at runtime!
2. **`transient` Keyword:** Used on sensitive or temporary fields (like `password` or `otp`) to **skip them during serialization**. Upon deserialization, `transient` fields receive their **default values** (`null`, `0`, `false`).
3. **`static` Fields:** Are **NOT serialized** either, because `static` belongs to the class, not an individual object!
4. **`serialVersionUID`:** A version ID (`private static final long serialVersionUID = 1L;`) used to verify that the serialized object and loaded class match—preventing **`InvalidClassException`** if the class changes later.

### Serialization Example
```java
package fileio;

import java.io.*;

class User implements Serializable {
	private static final long serialVersionUID = 1L;

	String username;
	transient String password; // Excluded from serialization!

	public User(String username, String password) {
		this.username = username;
		this.password = password;
	}
}

public class SerializationDemo {
	public static void main(String[] args) throws Exception {
		User u1 = new User("sahil_dev", "Secret@123");

		// Serialize object to file
		try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("user.ser"))) {
			oos.writeObject(u1);
		}

		// Deserialize object back from file
		try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream("user.ser"))) {
			User restored = (User) ois.readObject();
			System.out.println("Username: " + restored.username); // sahil_dev
			System.out.println("Password: " + restored.password); // null (transient!)
		}
	}
}
```

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between Byte Streams and Character Streams?**
> Byte streams (`FileInputStream`/`FileOutputStream`) read and write **8-bit bytes** and are used for binary data (images, PDFs, objects). Character streams (`FileReader`/`FileWriter`) read and write **16-bit Unicode characters** and are meant for text files.

**Q2. What happens if you try to serialize an object whose class does NOT implement `Serializable`?**
> `ObjectOutputStream.writeObject()` throws **`java.io.NotSerializableException`** at runtime.

**Q3. What is the difference between `transient` and `static` during Serialization?**
> Neither `transient` nor `static` fields are serialized into the object's byte stream. However, **`transient`** skips the field specifically for security/non-serializability (restoring as `null`/`0`), whereas **`static`** isn't serialized simply because it belongs to the class, not the object—so after deserialization it holds whatever current value the class has in memory.

**Q4. Why should you declare `serialVersionUID` in a `Serializable` class?**
> During deserialization, the JVM compares the saved `serialVersionUID` in the file with the class's `serialVersionUID`. Explicitly declaring `serialVersionUID` prevents **`InvalidClassException`** if minor non-breaking edits are made to the class later.

# 📌 Topic 46: Wrapper Classes, Autoboxing & Unboxing

## 1. Core Concept & Need for Wrapper Classes
> **Wrapper Class:** A predefined `final` class in the **`java.lang`** package that wraps a **primitive data type** inside an **Object** so primitives can work where objects are required.

### Why Java Needs Wrapper Classes
1. **Collections & Generics:** Collections store **only objects**—`ArrayList<int>` causes a Compile-Time Error, whereas `ArrayList<Integer>` works.
2. **`null` Values:** Primitives cannot hold `null`, while wrapper references can (`Integer score = null;` for "not attempted").
3. **Parsing & Utility Methods:** Helpers like `Integer.parseInt("123")` or `Character.isDigit('5')`.
4. **Synchronization & Serialization:** Multithreading locks and object streams require objects.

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
| `char` | `Character` | `Object` | `'\u0000'` | `null` |
| `boolean` | `Boolean` | `Object` | `false` | `null` |

*(All 8 wrapper classes are **`final`**, **immutable**, and override **`toString()`**, **`equals()`**, and **`hashCode()`** to represent actual values instead of memory addresses.)*

---

## 3. Boxing, Unboxing, Autoboxing & Auto-Unboxing (Java 5+)

```mermaid
flowchart LR
    PRIM["Primitive Value (Stack)<br/>int num = 42"] -- "Boxing: Integer.valueOf(num)<br/>Autoboxing: Integer obj = num;" --> WRAP["Wrapper Object (Heap)<br/>Integer obj = 42"]
    WRAP -- "Unboxing: obj.intValue()<br/>Auto-Unboxing: int x = obj;" --> PRIM
```

### Practical Implementation in Eclipse (`wrapper/Wrapper.java`)
* **Package:** `wrapper`
* **File:** `Wrapper.java`

```java
package wrapper;

public class Wrapper {

	public static void main(String[] args) {
		int a = 10;

		// Pre-Java 5 explicit boxing: Integer.valueOf(a) (Note: new Integer(a) is deprecated!)
		// Java 5+ Autoboxing: compiler automatically converts int -> Integer
		Integer i = a;
		System.out.println(i);

		Character ch = 'a'; // Autoboxing
		Boolean b = true;   // Autoboxing

		// Parsing String -> primitive using parseXxx()
		int a1 = Integer.parseInt("5000");
		// Integer.parseInt("5000a"); // Throws NumberFormatException at runtime!
		System.out.println(a1);

		boolean b1 = Boolean.parseBoolean("True");
		// Boolean.parseBoolean("True1") returns false (never throws exception)
		System.out.println(b1);

		// Unboxing & Auto-unboxing (Integer -> int)
		Integer s = 10;
		int b2 = s.intValue(); // Explicit unboxing
		int b3 = s;            // Auto-unboxing
		System.out.println(b2 + " | " + b3);
	}
}
```
* **Output:**
```text
10
5000
true
10 | 10
```

---

## 4. Crucial Wrapper Class Interview Traps

### Trap 1: `NullPointerException` During Auto-Unboxing
```java
Integer count = null;
int value = count; // ❌ Compiler inserts count.intValue() on null -> NullPointerException!
```

### Trap 2: Integer Cache Pool (`-128` to `127`) with `==` vs. `.equals()`
Java caches wrapper objects for values **`-128` to `127`** (`Byte`, `Short`, `Integer`, `Long`, and `Character` `0`–`127`) to save memory:
* Within `-128` to `127`, `==` returns `true` (same cached object).
* Outside `-128` to `127`, `==` returns `false` (two separate Heap objects)!
```java
Integer a = 100, b = 100;
System.out.println(a == b);      // true  (Both point to cached 100)

Integer x = 200, y = 200;
System.out.println(x == y);      // false (Outside -128..127 -> two distinct objects!)
System.out.println(x.equals(y)); // ✅ true (Always use .equals() for wrapper comparison!)
```

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between `Integer.parseInt(String s)` and `Integer.valueOf(String s)`?**
> * `Integer.parseInt("123")` returns a **primitive `int`**.
> * `Integer.valueOf("123")` returns a **Wrapper `Integer` object** (and reuses the `-128` to `127` cache pool if the value is in range).

**Q2. Why are all Wrapper classes declared `final` in Java?**
> To enforce **immutability** and prevent subclasses from altering how primitive values are wrapped, compared (`equals()`/`hashCode()`), or cached.

**Q3. What happens if you call `Boolean.parseBoolean("true")` vs. `Boolean.parseBoolean("yes")`?**
> Unlike `Integer.parseInt()`, which throws `NumberFormatException` on invalid text, `Boolean.parseBoolean()` **never throws an exception**—it returns `true` only for `"true"` (case-insensitive, e.g., `"TRUE"`) and **`false`** for everything else (`"yes"`, `"1"`, `null`).

**Q4. Why does `Integer a = 100, b = 100; a == b` print `true`, while `Integer x = 200, y = 200; x == y` prints `false`?**
> Because Java caches `Integer` instances in the range **`-128` to `127`**. `100` reuses the same cached object, whereas `200` creates two separate Heap objects—so always use `.equals()` for wrapper values.

# 📌 Topic 47: Generics in Java (`<T>`)

## 1. Why Do We Need Generics? (The Type-Safety Problem)
Before **Java 5**, Collections stored everything as `java.lang.Object`, causing two major issues:
1. **No Compile-Time Type Safety:** Nothing stopped you from adding a `String` into a list meant only for `Integer`s—the bug only surfaced later at runtime.
2. **Manual Downcasting Everywhere:** Every retrieval required explicit casting like `(Student) list.get(0)`, risking **`ClassCastException`** at runtime.

> **Generics (`<T>`):** Introduced in **Java 5**, Generics allow classes, interfaces, and methods to work with **parameterized types**, giving **Compile-Time Type Safety** and **eliminating manual downcasting**.

| Aspect | Without Generics (Raw Type) | With Generics (`<T>`) |
| :--- | :--- | :--- |
| **Syntax** | `ArrayList list = new ArrayList();` | `ArrayList<String> list = new ArrayList<>();` |
| **Type Safety** | **Not type-safe** (accepts mixed objects) | **100% Compile-Time Type-Safe** |
| **Error Detection** | Crashes at **Runtime** (`ClassCastException`) | Caught immediately at **Compile Time** (CTE) |
| **Type Casting** | **Manual downcasting required** on get | **No manual downcasting needed** |
| **Supported Types** | `Object` references | **Reference / Wrapper types ONLY** (`int` $\rightarrow$ ❌ CTE) |

---

## 2. Standard Type Parameter Naming Conventions
* **`<T>`** — Type *(e.g., `Box<T>`)*
* **`<E>`** — Element *(used in Collections, e.g., `List<E>`)*
* **`<K>`** — Key *(used in Maps, e.g., `Map<K, V>`)*
* **`<V>`** — Value *(used in Maps)*
* **`<N>`** — Number

---

## 3. Practical Implementation in Eclipse (`wrapper/Box.java`, `Pair.java`, `Driver.java`)

### Example 1: Single-Type Generic Class (`wrapper/Box.java`)
* **Package:** `wrapper`
* **File:** `Box.java`

```java
package wrapper;

public class Box<T> {
	T data;

	public Box(T data) {
		super();
		this.data = data;
	}

	public T getData() {
		return data;
	}

	public void setData(T data) {
		this.data = data;
	}
}
```

### Example 2: Multi-Type Generic Class (`wrapper/Pair.java`)
* **Package:** `wrapper`
* **File:** `Pair.java`

```java
package wrapper;

public class Pair<K, V> {
	private K key;
	private V value;

	public Pair(K key, V value) {
		super();
		this.key = key;
		this.value = value;
	}

	public K getKey() { return key; }
	public void setKey(K key) { this.key = key; }

	public V getValue() { return value; }
	public void setValue(V value) { this.value = value; }

	@Override
	public String toString() {
		return "Pair [key=" + key + ", value=" + value + "]";
	}
}
```

### Example 3: Type Safety & Eliminating Downcasting (`wrapper/Driver.java`)
```java
package wrapper;

import objects.Student;

public class Driver {
	public static void main(String[] args) {
		// Type-safe Integer Box
		Box<Integer> b1 = new Box<>(10);
		Integer num = b1.getData(); // No downcasting needed!
		System.out.println(num);

		// Type-safe Student Box
		Box<Student> b3 = new Box<>(new Student(1, "Sheela", 10));
		Student s = b3.getData();   // Directly returns Student (compile-time safe!)
		System.out.println(s);

		// b1.setData("Hello");     // ❌ Compile-Time Error! Type-safe!

		// Multi-type Pair
		Pair<String, Integer> p1 = new Pair<>("Age", 23);
		System.out.println(p1);
	}
}
```

---

## 4. Generic Methods, Bounded Types & Wildcards (`?`)

1. **Generic Method:** Declares `<E>` before its return type:
   ```java
   public static <E> void printArray(E[] elements) {
       for (E element : elements) {
           System.out.print(element + " ");
       }
   }
   ```
2. **Bounded Type (`<T extends Number>`):** Restricts `T` to `Number` or its subclasses (`Integer`, `Double`, etc.). `Box<String>` will fail to compile.
3. **Wildcards (`?`):**
   * **Unbounded (`List<?>`):** Accepts a `List` of any unknown type (read as `Object`).
   * **Upper-Bounded (`List<? extends Number>`):** Accepts `List<Integer>`, `List<Double>`, etc. *(best for **reading** `Number`s)*.
   * **Lower-Bounded (`List<? super Integer>`):** Accepts `List<Integer>`, `List<Number>`, `List<Object>` *(best for **adding** `Integer`s)*.

---

## 🎯 Interview Questions & Answers

**Q1. Why don't Generics support primitive types like `Box<int>` or `ArrayList<int>`?**
> Because Java Generics work through **Type Erasure**—at compile time, the compiler strips away `<T>` and replaces it with **`java.lang.Object`** (or the upper bound) in bytecode for backward compatibility. Since primitives like `int` do not extend `Object`, you must use Wrapper classes (`Integer`, `Double`).

**Q2. Even though `String` is a subclass of `Object`, is `ArrayList<String>` a subtype of `ArrayList<Object>`?**
> **No!** Generics are **invariant**. If `ArrayList<Object> list = new ArrayList<String>();` were allowed, you could call `list.add(100);` and corrupt a `String` list with an `Integer`! Use `ArrayList<?>` or `ArrayList<? extends Object>` instead.

**Q3. What is the difference between `List<? extends Number>` and `List<? super Integer>`?**
> * `<? extends Number>` (Upper-Bounded) lets you safely **read** elements as `Number`, but you cannot add items (except `null`) because the exact subtype is unknown.
> * `<? super Integer>` (Lower-Bounded) lets you safely **add** `Integer` elements, while reading returns `Object`. *(PECS rule: **P**roducer `extends`, **C**onsumer `super`.)*

# 📌 Topic 47.1: Complete Java Collections Framework (`List`, `Set`, `Queue`, `Map`)

## 1. Arrays vs. Collections

| Feature | Arrays (`int[]`, `Object[]`) | Collections (`ArrayList`, `HashSet`, etc.) |
| :--- | :--- | :--- |
| **Size** | **Fixed size** once created | **Dynamic / Growable** automatically at runtime |
| **Data Type** | Homogeneous only (unless `Object[]`) | Homogeneous via Generics `<T>` or heterogeneous |
| **Primitives vs. Objects** | Supports **both** primitives and objects | **Objects ONLY** (requires Wrapper classes) |
| **Built-in Utilities** | Minimal (length only) | Rich API (`add`, `remove`, `contains`, `size`, `sort`) |

---

## 2. Complete Collections & Map Hierarchy (`java.util`)

*(Note: `Map` is part of the Collections Framework conceptually, but does **NOT** extend `Collection` because it stores **Key–Value pairs** rather than single elements.)*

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

## 3. `List` (`ArrayList`, `LinkedList`, `Vector`, `Stack`)
* **Core Traits:** Index-based (`0` to `size() - 1`), **preserves insertion order**, allows **duplicates** and **multiple `null`s**.

| Feature | `ArrayList` | `LinkedList` | `Vector` (Legacy 1.0) |
| :--- | :--- | :--- | :--- |
| **Underlying Structure** | **Dynamic Array** | **Doubly Linked List** | **Dynamic Array** |
| **Default Capacity** | **10** | Node-based (no initial capacity) | **10** |
| **Growth Formula** | **1.5x** (`old + (old >> 1)`) | 1 node per add | **2x** (`old * 2`) |
| **Thread Safety** | Not synchronized (Fast) | Not synchronized (Fast) | **Synchronized** (Slower) |
| **Fastest At** | **Random read `get(i)`** $\rightarrow O(1)$ | **Insert/delete in middle** $\rightarrow O(1)$ once node found | Legacy thread-safe code |
| **Slowest At** | Insert/delete in middle $\rightarrow O(n)$ | Random read `get(i)` $\rightarrow O(n)$ | Single-threaded apps |

* **`Stack` (extends `Vector`):** **LIFO (Last-In, First-Out)** via `push()`, `pop()`, `peek()`, `empty()`, `search()`. *(In modern Java, `ArrayDeque` is faster and preferred over `Stack`.)*

---

## 4. `Set` (`HashSet`, `LinkedHashSet`, `TreeSet`)
* **Core Traits:** **No indexing**, **no duplicates allowed** (`add()` returns `false` on duplicate), unidirectional `Iterator` only.

| Feature | `HashSet` | `LinkedHashSet` | `TreeSet` |
| :--- | :--- | :--- | :--- |
| **Data Structure** | **Hash Table** *(backed by `HashMap`)* | **Hash Table + Doubly Linked List** | **Red-Black Tree** (Self-balancing BST) |
| **Ordering** | **Unordered** (hash-based) | **Insertion Order** | **Sorted Order** (`Comparable` / `Comparator`) |
| **`null` Allowed?** | ✅ Max **1 `null`** | ✅ Max **1 `null`** | ❌ **No `null`** (`NullPointerException`) |
| **Heterogeneous?** | ✅ Yes | ✅ Yes | ❌ No (`ClassCastException`) |
| **Time Complexity** | **$O(1)$** average | **$O(1)$** average | **$O(\log n)$** |

---

## 5. `Queue` (`PriorityQueue`, `ArrayDeque`)
* **Core Traits:** Processes elements in **FIFO** or **Priority** order.
* **Safe vs. Throwing Methods:**
  * Insert: `offer(e)` *(returns false if full)* vs. `add(e)` *(throws exception)*
  * Remove head: `poll()` *(returns `null` if empty)* vs. `remove()` *(throws exception)*
  * Inspect head: `peek()` *(returns `null` if empty)* vs. `element()` *(throws exception)*
* **`PriorityQueue`:** Backed by a **Min-Heap** (smallest element at head by default; pass `Collections.reverseOrder()` for Max-Heap—see `queue11/Heap.java` in Eclipse); **no `null` allowed**.
* **`ArrayDeque`:** Fast double-ended queue (`offerFirst`, `offerLast`); **no `null` allowed**.

---

## 6. `Map` (`HashMap`, `LinkedHashMap`, `TreeMap`, `Hashtable`)
* **Core Traits:** Stores `Entry<K, V>` (**Key–Value pairs**). **Keys are unique** (putting an existing key overwrites and returns the old value); **values can duplicate**. Traverse via `keySet()`, `values()`, or **`entrySet()`**.

| Feature | `HashMap` | `LinkedHashMap` | `TreeMap` | `Hashtable` (Legacy) |
| :--- | :--- | :--- | :--- | :--- |
| **Data Structure** | **Buckets + LinkedList / Red-Black Tree** | **Hash Table + Doubly Linked List** | **Red-Black Tree** (sorted by Keys) | **Hash Table** |
| **Ordering** | **Unordered** | **Insertion Order** *(or Access Order)* | **Sorted by Keys** | **Unordered** |
| **`null` Keys** | ✅ **1 `null` key** | ✅ **1 `null` key** | ❌ **No `null` key** (`NPE`) | ❌ **No `null` key** (`NPE`) |
| **`null` Values** | ✅ Multiple allowed | ✅ Multiple allowed | ✅ Multiple allowed | ❌ **No `null` values** (`NPE`) |
| **Thread Safety** | Not synchronized (Fast) | Not synchronized (Fast) | Not synchronized | **Synchronized** (Slow) |

### How `HashMap` Works Internally (Interview Favorite!)
1. **Default Capacity & Load Factor:** Starts with **16 buckets** (`0`–`15`) and a **0.75 Load Factor** (resizes to 32 buckets when $16 \times 0.75 = 12$ entries are inserted).
2. **`put(K, V)` Flow:**
   * Computes `key.hashCode()` and hashes it to a bucket index (`0`–`15`).
   * If bucket is empty, stores the `Node<K, V>`.
   * **Collision Handling:** If the bucket already has nodes, `HashMap` checks `existingKey.equals(newKey)`: if `true`, **overwrites** the value; if `false`, appends to the bucket's **LinkedList**.
   * **Java 8+ Treeification:** When a single bucket reaches **8 nodes** (and capacity $\ge 64$), `HashMap` converts that bucket's LinkedList into a **Red-Black Tree**, improving worst-case lookup from **$O(n)$ to $O(\log n)$**!

### Practical Examples (`collection/SetExample.java` & `map/MapExample.java`)
```java
package map;

import java.util.*;

public class CollectionsQuickDemo {
	public static void main(String[] args) {
		// 1. HashSet rejects duplicates automatically
		Set<Integer> set = new HashSet<>(Arrays.asList(8, 23, 87, 87, 7));
		System.out.println("HashSet (unique): " + set);

		// 2. HashMap traversal using entrySet()
		Map<Integer, String> students = new HashMap<>();
		students.put(101, "Sahil");
		students.put(102, "Swasti");
		students.put(102, "Atharva"); // Overwrites "Swasti"

		for (Map.Entry<Integer, String> entry : students.entrySet()) {
			System.out.println(entry.getKey() + " -> " + entry.getValue());
		}
	}
}
```

---

## 🎯 Interview Questions & Answers

**Q1. Why does `Map` NOT extend the `Collection` interface?**
> Because `Collection` holds **single elements** (`add(E e)`), whereas `Map` holds **Key–Value pairs** (`put(K k, V v)`). They have fundamentally different data contracts, so `Map` has its own hierarchy.

**Q2. How does `HashSet` prevent duplicate elements internally?**
> Internally, `HashSet` is backed by a **`HashMap`**! Calling `set.add("Java")` executes `map.put("Java", PRESENT)` (a dummy constant object). Because `HashMap` enforces unique keys using `hashCode()` and `equals()`, duplicates are rejected automatically.

**Q3. What happens if you use a custom `Student` object as a `HashMap` key without overriding `hashCode()` and `equals()`?**
> `HashMap` uses `Object`'s default `hashCode()` and `equals()` (memory addresses). Looking up `map.get(new Student(101, "Sahil"))` will hash to a different bucket and return **`null`**, even if the fields match!

**Q4. When should you pick `ArrayList`, `LinkedList`, `HashSet`, `TreeSet`, or `HashMap`?**
> * **`ArrayList`:** Default list for ordered data and fast index lookups (`get(i)`).
> * **`LinkedList`:** Frequent insertions/deletions at the start or middle.
> * **`HashSet`:** Fast $O(1)$ uniqueness checks (no order needed).
> * **`TreeSet`:** Unique elements kept automatically **sorted**.
> * **`HashMap`:** Fast $O(1)$ **Key $\rightarrow$ Value** lookups.
# 📌 Topic 48: `Iterable`, `Iterator` & `ListIterator` (Cursors)

## 1. How `Iterable` & `Iterator` Work Together
* **`java.lang.Iterable<T>`:** The root super-interface of `Collection`. Any class implementing `Iterable` can be looped over using the **Enhanced `for-each` loop** (`for (T item : collection)`).
* **`java.util.Iterator<E>`:** A **universal unidirectional cursor** used to traverse any `Collection` (`List`, `Set`, `Queue`) one element at a time in the **forward direction** without needing index numbers.

```mermaid
flowchart LR
    ITB["Iterable&lt;T&gt; (java.lang)<br/>• Iterator&lt;T&gt; iterator()"] -- "Extended By" --> COL["Collection&lt;E&gt; (java.util)"]
    COL -- "Implemented By" --> LIST["List / Set / Queue"]
    LIST -- "Returns Cursor" --> ITR["Iterator&lt;E&gt; (java.util)<br/>• boolean hasNext()<br/>• E next()<br/>• void remove()"]
```

### How Enhanced `for-each` Works Behind the Scenes
When you write:
```java
for (String s : list) {
	System.out.println(s);
}
```
The Java compiler automatically translates it into an **`Iterator` while-loop**:
```java
Iterator<String> itr = list.iterator();
while (itr.hasNext()) {
	String s = itr.next();
	System.out.println(s);
}
```

---

## 2. `Iterator` vs. `ListIterator` Comparison

| Feature | `Iterator` | `ListIterator` |
| :--- | :--- | :--- |
| **Package** | `java.util` | `java.util` (Sub-interface of `Iterator`) |
| **Applicable To** | **All `Collection` types** (`List`, `Set`, `Queue`) | **`List` implementations ONLY** (`ArrayList`, `LinkedList`, `Vector`, `Stack`) |
| **Traversal Direction** | **Unidirectional** (Forward only) | **Bidirectional** (Forward AND Backward) |
| **Key Methods** | `hasNext()`, `next()`, `remove()` | `hasNext()`, `next()`, `remove()`, **`hasPrevious()`, `previous()`, `set(E)`, `add(E)`**, `nextIndex()`, `previousIndex()` |
| **Allowed Operations** | **Read + Remove** only | **Read + Remove + Replace (`set`) + Insert (`add`)** |

---

## 3. Practical Implementation (`Iterator` Safe Removal & `ListIterator`)

*(Matches cursor traversal patterns in `list11/ListEx.java` in your Eclipse project, including starting `listIterator(index)` from a specific position.)*

```java
package list11;

import java.util.*;

public class CursorDemo {
	public static void main(String[] args) {
		List<String> subjects = new ArrayList<>(Arrays.asList("Java", "SQL", "Spring", "React"));

		// 1. Iterator: Forward traversal + SAFE removal during iteration
		Iterator<String> itr = subjects.iterator();
		while (itr.hasNext()) {
			String sub = itr.next();
			if (sub.equals("SQL")) {
				itr.remove(); // ✅ Safe removal! (subjects.remove("SQL") here would crash!)
			}
		}

		// 2. ListIterator: Forward & Backward traversal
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
* **Output:**
```text
Forward:
Java
Spring
React
Backward:
React
Spring
Java
```

---

## 4. Common Mistakes & Interview Traps

1. **Modifying a collection directly while looping with `for-each` or `Iterator`:**
   * Calling `subjects.remove("SQL")` inside a `for-each` loop immediately throws **`ConcurrentModificationException`**. Always use `itr.remove()`.
2. **Calling `itr.next()` without checking `itr.hasNext()`:**
   * Calling `next()` when no elements remain throws **`NoSuchElementException`**.
3. **Trying to call `listIterator()` on a `HashSet` or `PriorityQueue`:**
   * `listIterator()` belongs strictly to **`List`**, not `Set` or `Queue`.

---

## 🎯 Interview Questions & Answers

**Q1. What is `ConcurrentModificationException` (Fail-Fast Iterator), and how do you avoid it?**
> Standard collection iterators (`ArrayList`, `HashSet`, `HashMap`) are **Fail-Fast**: they track an internal modification count (`modCount`). If the collection is structurally modified directly (`list.add()` or `list.remove()`) during iteration instead of using the iterator's own `itr.remove()`, the iterator detects the mismatch and immediately throws **`ConcurrentModificationException`**.

**Q2. What is the difference between Fail-Fast and Fail-Safe Iterators?**
> * **Fail-Fast (`ArrayList`, `HashMap`, `HashSet`):** Iterates directly over the live collection and throws `ConcurrentModificationException` if modified structurally mid-loop.
> * **Fail-Safe (`CopyOnWriteArrayList`, `ConcurrentHashMap`):** Iterates over a **clone/snapshot** (or weakly consistent view), so it never throws `ConcurrentModificationException`.

**Q3. What happens if you call `itr.next()` when `itr.hasNext()` is `false`?**
> It throws **`java.util.NoSuchElementException`** at runtime.

**Q4. Can we traverse a `List` backward starting from the end using `list.listIterator(list.size())`?**
> **Yes!** Passing `list.size()` to `listIterator(int index)` positions the cursor right at the end of the list so `while (listItr.hasPrevious())` traverses from the last element to the first.
# 📌 Topic 49: `Comparable` vs. `Comparator` (Sorting Custom Objects)

## 1. Why Do We Need `Comparable` and `Comparator`?
Java knows how to sort `Integer` or `String` automatically with `Collections.sort(list)` or `Arrays.sort(arr)` because they already have a natural order.
However, for a custom object like `Student` or `Product` (which has `id`, `name`, `price`, `rating`), Java doesn't know *which field* to sort by—so it throws a **`ClassCastException`** (at runtime) unless you implement **`Comparable`** or provide a **`Comparator`**.

---

## 2. Master Comparison Table: `Comparable` vs. `Comparator`

| Feature | `Comparable<T>` | `Comparator<T>` |
| :--- | :--- | :--- |
| **Package** | `java.lang` *(no import needed)* | `java.util` *(import required)* |
| **Purpose** | Defines **Default / Natural Sorting Order** | Defines **Custom / Multiple Sorting Orders** |
| **Modifies Entity Class?** | **Yes** (`class Student implements Comparable<Student>`) | **No** (written in separate classes or Lambdas) |
| **Abstract Method** | `public int compareTo(T o)` *(compares `this` vs `o`)* | `public int compare(T o1, T o2)` *(compares `o1` vs `o2`)* |
| **Sorting Sequences** | **Single** default sequence only (e.g., by `rollNo`) | **Multiple** sequences (`price`, `rating`, `name`, etc.) |
| **How Invoked** | `Collections.sort(list)` / `Arrays.sort(arr)` | `Collections.sort(list, comp)` / `Arrays.sort(arr, comp)` |

### How Return Values (`-ve`, `0`, `+ve`) Control Sorting
* **Positive (`> 0`):** First object comes **AFTER** second object (swaps in ascending sort).
* **Negative (`< 0`):** First object comes **BEFORE** second object (keeps order).
* **Zero (`0`):** Objects are considered **equal** *(Important: `TreeSet` treats `0` as a duplicate and rejects the second object!)*.

---

## 3. Practical Implementation in Eclipse

### Example 1: Natural Sorting with `Comparable` (`comparable/Student.java`)
```java
package comparable;

public class Student implements Comparable<Student> {
	int rollNo;
	String name;
	int age;

	public Student(int rollNo, String name, int age) {
		this.rollNo = rollNo;
		this.name = name;
		this.age = age;
	}

	// Default / Natural Order: Sort by age ascending
	@Override
	public int compareTo(Student s) {
		return Integer.compare(this.age, s.age); // Safer than (this.age - s.age)
	}

	@Override
	public String toString() {
		return "Student [rollNo=" + rollNo + ", name=" + name + ", age=" + age + "]";
	}
}
```

### Example 2: Multiple Custom Sort Orders with `Comparator` (`products/` Package)
Your Eclipse `products` package models an e-commerce product list sorted dynamically by **Price**, **Rating**, or **Name**:

* **Package:** `products`
* **Files:** `Product.java`, `PriceLowToHigh.java`, `NameAscending.java`, `Driver.java`

```java
package products;

public class Product {
	private int productId;
	private String productName;
	private double price;
	private double rating;

	public Product(int productId, String productName, double price, double rating) {
		this.productId = productId;
		this.productName = productName;
		this.price = price;
		this.rating = rating;
	}

	public String getProductName() { return productName; }
	public double getPrice() { return price; }
	public double getRating() { return rating; }

	@Override
	public String toString() {
		return "Product [id=" + productId + ", name=" + productName + ", price=" + price + ", rating=" + rating + "]";
	}
}
```

```java
package products;

import java.util.Comparator;

public class PriceLowToHigh implements Comparator<Product> {
	@Override
	public int compare(Product p1, Product p2) {
		return Double.compare(p1.getPrice(), p2.getPrice());
	}
}
```

```java
package products;

import java.util.Comparator;

public class NameAscending implements Comparator<Product> {
	@Override
	public int compare(Product p1, Product p2) {
		return p1.getProductName().compareTo(p2.getProductName());
	}
}
```

```java
package products;

import java.util.Arrays;

public class Driver {
	public static void main(String[] args) {
		Product[] products = {
			new Product(101, "Laptop", 55000, 4.5),
			new Product(102, "Mobile", 25000, 4.2),
			new Product(105, "Mouse", 800, 4.7)
		};

		// Sort by Price Low-to-High
		Arrays.sort(products, new PriceLowToHigh());
		System.out.println("--- By Price Low to High ---");
		for (Product p : products) System.out.println(p);

		// Sort by Rating High-to-Low (Java 8 Lambda Comparator)
		Arrays.sort(products, (p1, p2) -> Double.compare(p2.getRating(), p1.getRating()));
		System.out.println("--- By Rating High to Low ---");
		for (Product p : products) System.out.println(p);
	}
}
```

---

## 🎯 Interview Questions & Answers

**Q1. Why is `Integer.compare(this.age, s.age)` safer than `return this.age - s.age;` inside `compareTo()`?**
> Subtracting two large integers with opposite signs (e.g., `Integer.MAX_VALUE - (-10)`) causes **integer overflow**, wrapping around to a negative value and reversing the sort order! `Integer.compare(a, b)` prevents overflow completely.

**Q2. If a class implements `Comparable` (sorting by `id`), and you pass a `Comparator` (sorting by `name`) to `Collections.sort(list, nameComp)`, which one wins?**
> The **`Comparator` always overrides `Comparable`**, so the list is sorted by `name`.

**Q3. When should you choose `Comparable` vs. `Comparator`?**
> Use **`Comparable`** when an entity has one obvious natural order (e.g., `Student` by `rollNo`) and you control its source code. Use **`Comparator`** when you need **multiple sorting choices** (e.g., Amazon sorting products by price, rating, or name) or when you cannot modify the original class.

# 📌 Topic 50: Multithreading & Synchronization

## 1. Core Concept: Multitasking vs. Multithreading
* **Process-Based Multitasking:** Running multiple independent programs simultaneously at the OS level (Chrome + Eclipse + Spotify), each with its own separate memory.
* **Thread-Based Multitasking (Multithreading):** Running **multiple independent sub-tasks (Threads)** concurrently inside a **single program**. Threads share the **same Heap memory**, while each thread gets its own private **Call Stack**.
* **Thread:** The smallest lightweight unit of execution inside a program. Every Java program begins with at least one thread: the **`main` thread**.

---

## 2. Two Ways to Create a Thread in Java

### Way 1: Extending `java.lang.Thread`
```java
class MyThread extends Thread {
	@Override
	public void run() { // Defines the thread's job
		for (int i = 1; i <= 3; i++) {
			System.out.println("Child Thread: " + i);
		}
	}
}

public class ThreadClassDemo {
	public static void main(String[] args) {
		MyThread t1 = new MyThread();
		t1.start(); // Creates new call stack & schedules run() concurrently!

		for (int i = 1; i <= 3; i++) {
			System.out.println("Main Thread: " + i);
		}
	}
}
```

### Way 2: Implementing `java.lang.Runnable` *(Preferred!)*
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
> Because Java supports only **single class inheritance**! If your class `extends Thread`, it cannot `extend` any other domain class (like `Person` or `BankAccount`). Implementing `Runnable` leaves your class free to extend another class and cleanly separates the **task** from the **worker thread**.

---

## 3. Thread Life Cycle (5 States)

```mermaid
flowchart LR
    NEW["1. NEW (Born)<br/>Thread t = new Thread()"] -- "t.start()" --> RUNNABLE["2. RUNNABLE (Ready)<br/>Waiting in Thread Scheduler queue"]
    RUNNABLE -- "Thread Scheduler<br/>allocates CPU" --> RUNNING["3. RUNNING<br/>Executing run() method"]
    RUNNING -- "Thread.yield() /<br/>Time-slice expires" --> RUNNABLE
    RUNNING -- "sleep(), wait(),<br/>join(), I/O lock" --> BLOCKED["4. BLOCKED / WAITING /<br/>TIMED_WAITING"]
    BLOCKED -- "Sleep ends / notify() /<br/>Lock acquired" --> RUNNABLE
    RUNNING -- "run() completes or<br/>uncaught exception" --> TERM["5. TERMINATED (Dead)<br/>Execution finished"]
```

### Useful Thread Control Methods
* `Thread.sleep(ms)` $\rightarrow$ Pauses current thread for `ms` milliseconds (throws checked `InterruptedException`).
* `t.join()` $\rightarrow$ Makes the calling thread wait until thread `t` finishes execution.
* `t.setDaemon(true)` $\rightarrow$ Marks thread as a background helper (JVM exits once all non-daemon user threads finish—e.g., Garbage Collector is a daemon thread).

---

## 4. Synchronization (`synchronized` Keyword)
* **Race Condition Problem:** When two threads access and modify the **same shared object** (e.g., withdrawing from the same `BankAccount`) simultaneously, instructions overlap and corrupt the final balance.
* **`synchronized` Solution:** Uses the object's **intrinsic monitor lock** so **only ONE thread at a time** can enter the `synchronized` method or block on that object—other threads wait until the lock is released.

```java
class BankAccount {
	private int balance = 1000;

	// Only one thread can execute withdraw() on this account object at a time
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

## 🎯 Interview Questions & Answers

**Q1. What is the difference between calling `t.start()` vs. `t.run()` directly?**
> * **`t.start()`** allocates a **new Call Stack**, registers the thread with the **Thread Scheduler**, and runs `run()` **concurrently** as a separate thread.
> * **`t.run()`** does **NOT** start a new thread—it executes `run()` synchronously on the existing **`main` thread stack** like a normal method call!

**Q2. What happens if you call `t.start()` twice on the same `Thread` object?**
> It throws **`java.lang.IllegalThreadStateException`** at runtime—a started or finished thread cannot be restarted.

**Q3. What is the difference between `Thread.sleep(long ms)` and `Object.wait()`?**
> * **`Thread.sleep(ms)`** is a `static` method on `Thread` that pauses execution for a fixed duration **WITHOUT releasing any `synchronized` lock** held by the thread.
> * **`wait()`** is a `final` method on `Object` (must be called inside a `synchronized` block) that pauses the thread **AND immediately releases the lock** so another thread can enter and call `notify()`.

**Q4. What is a Deadlock in multithreading?**
> A situation where **Thread 1** holds Lock A and waits forever for Lock B, while **Thread 2** holds Lock B and waits forever for Lock A—causing both threads to freeze permanently.
# 📌 Topic 51: Java 8 Essentials (Lambdas, Functional Interfaces & Streams)

## 1. Functional Interfaces & Lambda Expressions (`->`)
* **Functional Interface:** An interface with **strictly ONE abstract method** (marked with `@FunctionalInterface`), though it may also have `default` or `static` methods.
* **Lambda Expression (`->`):** A concise anonymous function (no method name, no return type, no access modifier) used to implement a Functional Interface in one line instead of writing bulky classes.

```java
@FunctionalInterface
interface MathOperation {
	int operate(int a, int b);
}

public class LambdaDemo {
	public static void main(String[] args) {
		MathOperation add = (a, b) -> a + b;
		MathOperation multiply = (a, b) -> a * b;

		System.out.println("Sum: " + add.operate(10, 20));        // 30
		System.out.println("Product: " + multiply.operate(10, 20)); // 200
	}
}
```

### The 4 Core Built-in Functional Interfaces (`java.util.function`)

| Interface | Abstract Method | Purpose | Used In Stream Method |
| :--- | :--- | :--- | :--- |
| **`Predicate<T>`** | `boolean test(T t)` | Tests a condition, returns `boolean` | `filter(...)` |
| **`Function<T, R>`** | `R apply(T t)` | Transforms `T` into `R` | `map(...)` |
| **`Consumer<T>`** | `void accept(T t)` | Takes input, performs action, returns nothing | `forEach(...)` |
| **`Supplier<T>`** | `T get()` | Takes no input, supplies/produces a value `T` | `Optional.orElseGet(...)` |

---

## 2. Method References (`::`) & `Optional<T>`
* **Method Reference (`::`):** Shorthand syntax when a Lambda simply calls an existing method directly (`System.out::println` instead of `x -> System.out.println(x)`).
* **`Optional<T>` (`java.util.Optional`):** A wrapper container introduced in Java 8 to represent a possibly-missing value cleanly and **avoid `NullPointerException`**:
  ```java
  Optional<String> name = Optional.ofNullable(null);
  System.out.println(name.orElse("Guest")); // Output: Guest (No NPE!)
  ```

---

## 3. Java 8 Stream API Pipeline (`filter`, `map`, `collect`)
> **Stream (`java.util.stream.Stream`):** A functional processing pipeline for transforming, filtering, and aggregating data from a Collection **declaratively** without modifying the original Collection.

```mermaid
flowchart LR
    SRC["Source Collection<br/>List&lt;Integer&gt; nums"] --> INT["Intermediate Operations (Lazy)<br/>• filter(Predicate)<br/>• map(Function)<br/>• sorted() / distinct()"]
    INT --> TERM["Terminal Operation (Triggers Execution)<br/>• collect(Collectors.toList())<br/>• forEach(Consumer)<br/>• count() / reduce()"]
```

### Complete Stream API Example
```java
package java8;

import java.util.*;
import java.util.stream.Collectors;

public class StreamApiDemo {
	public static void main(String[] args) {
		List<Integer> numbers = Arrays.asList(10, 15, 20, 25, 30, 15, 20);

		// Pipeline: remove duplicates -> keep evens -> double each -> collect into new List
		List<Integer> result = numbers.stream()
				.distinct()                    // [10, 15, 20, 25, 30]
				.filter(n -> n % 2 == 0)       // [10, 20, 30]
				.map(n -> n * 2)               // [20, 40, 60]
				.collect(Collectors.toList()); // Terminal operation triggers execution

		result.forEach(System.out::println);   // Method reference prints: 20, 40, 60
	}
}
```
* **Output:**
```text
20
40
60
```

---

## 🎯 Interview Questions & Answers

**Q1. What is the difference between a `Collection` and a `Stream`?**
> * A **`Collection`** is an in-memory **data structure** (`ArrayList`, `HashSet`) that stores data and can be traversed multiple times.
> * A **`Stream`** does **not store data**—it is a functional **pipeline** that computes elements lazily on demand, leaves the original collection unchanged, and **can be consumed only ONCE** (reusing a closed stream throws `IllegalStateException`).

**Q2. What is the difference between Intermediate and Terminal operations in Streams?**
> * **Intermediate Operations (`filter`, `map`, `sorted`, `distinct`):** Return a new `Stream` and are **lazy** (nothing runs until a terminal operation is called).
> * **Terminal Operations (`collect`, `forEach`, `count`, `reduce`, `findFirst`):** Trigger the pipeline and produce a final non-stream result or side effect.

**Q3. Can a Functional Interface have `default` or `static` methods?**
> **Yes!** A Functional Interface can have any number of `default` and `static` methods (plus `Object` class methods like `toString()`), as long as it has **only ONE abstract method**.


# 📌 Topic 52: `enum`, Inner Classes & Garbage Collection Essentials

## 1. Enumerations (`enum`)
> **`enum`:** A special data type (introduced in Java 5) representing a **fixed set of named constants** (such as days of the week, order statuses, or directions), giving type safety over raw integer or string constants.

### Key Rules of `enum`
1. Every `enum` implicitly extends **`java.lang.Enum`**, so an `enum` **cannot extend any other class**—but it **CAN implement interfaces**.
2. `enum` constants are implicitly **`public static final`**.
3. An `enum` can have fields, methods, and constructors—and **`enum` constructors are ALWAYS `private`** (cannot be `public` or `protected`, so nobody can instantiate new enum values with `new`).
4. Built-in methods: `values()` (returns array of all constants), `valueOf("NAME")`, and `ordinal()` (returns zero-based position index).

```java
package extras;

enum OrderStatus {
	PLACED(1), SHIPPED(2), DELIVERED(3);

	private final int step;

	// Implicitly private constructor
	OrderStatus(int step) {
		this.step = step;
	}

	public int getStep() {
		return step;
	}
}

public class EnumDemo {
	public static void main(String[] args) {
		OrderStatus status = OrderStatus.SHIPPED;
		System.out.println(status + " | Step: " + status.getStep() + " | Ordinal: " + status.ordinal());
	}
}
```
* **Output:**
```text
SHIPPED | Step: 2 | Ordinal: 1
```

---

## 2. Nested & Inner Classes (4 Types)
A class declared inside another class helps logically group helper classes and improve encapsulation.

| Type | Where Declared | Key Characteristics |
| :--- | :--- | :--- |
| **1. Static Nested Class** | Inside class body **with `static`** | Does not need an outer object (`new Outer.Nested()`); can only access `static` members of outer class directly |
| **2. Member Inner Class** | Inside class body **without `static`** | Needs an outer object (`outerObj.new Inner()`); can access **all** outer members (even `private`!) |
| **3. Local Inner Class** | Inside a method body | Scoped strictly to that method |
| **4. Anonymous Inner Class** | Inline during `new Interface() { ... }` | Nameless one-time subclass/implementation (largely replaced by **Lambdas** for Functional Interfaces in Java 8+) |

```java
package extras;

interface Greeting {
	void sayHello();
}

public class InnerClassDemo {
	public static void main(String[] args) {
		// Anonymous Inner Class: quick one-time implementation of an interface
		Greeting g = new Greeting() {
			@Override
			public void sayHello() {
				System.out.println("Hello from Anonymous Inner Class!");
			}
		};
		g.sayHello();
	}
}
```

---

## 3. Memory Management & Garbage Collection (GC) Essentials
Java manages Heap memory automatically using the **Garbage Collector (GC)**—a background daemon thread that identifies and deletes **unreachable objects** to free RAM.

### Conceptual Heap Regions
* **Young Generation (Eden + Survivor spaces `S0`, `S1`):** Newly created objects start here. Short-lived objects are cleaned up fast via **Minor GC**.
* **Old (Tenured) Generation:** Long-lived objects that survive multiple Minor GCs move here, cleaned via **Major / Full GC**.
* **Metaspace (Java 8+):** Native memory outside Heap holding class bytecode metadata (replaced PermGen).

### 4 Ways an Object Becomes Eligible for Garbage Collection
1. **Nullifying the reference:** `Book b = new Book(); b = null;`
2. **Reassigning the reference:** `Book b1 = new Book(); b1 = new Book();` *(first object is unreachable)*
3. **Local object going out of scope:** Method finishes executing and its Stack Frame pops.
4. **Island of Isolation:** Two objects point to each other (`a.ref = b; b.ref = a;`), but no external active variable points to either of them (`a = null; b = null;`).

```java
public class GCDemo {
	public static void main(String[] args) {
		String s1 = new String("Temp");
		s1 = null;    // Object is now eligible for Garbage Collection

		System.gc();  // Requests JVM to run GC (NOT guaranteed to run immediately!)
	}
}
```

---

## 🎯 Interview Questions & Answers

**Q1. Can an `enum` extend a class or implement an interface?**
> An `enum` **cannot extend any class** because it already implicitly extends `java.lang.Enum` (and Java has single class inheritance). However, an `enum` **can implement one or more interfaces**.

**Q2. Why are `enum` constructors always `private`?**
> Because an `enum` represents a fixed, closed set of constants created once when the enum loads. Allowing a `public` constructor would let code create new arbitrary instances via `new`, breaking enum type safety.

**Q3. What is an Anonymous Inner Class, and how is it related to Java 8 Lambdas?**
> An **Anonymous Inner Class** is a nameless one-time class declared and instantiated inline (`new Runnable() { ... }`). For Functional Interfaces (1 abstract method), Java 8 Lambda Expressions (`() -> ...`) provide a cleaner, lighter alternative without generating extra `.class` files.

**Q4. Can Java still suffer from Memory Leaks even with automatic Garbage Collection?**
> **Yes!** A memory leak in Java happens when objects are **no longer needed logically**, yet still stay **referenced** (for example, adding objects forever into a `static` `ArrayList` or `HashMap` without removing them, or forgetting to close streams/connections). Since the reference stays alive, GC cannot free them, eventually causing **`OutOfMemoryError`**.


# 🎯 Core Java Exam Prep — Master MCQ Bank (60-MCQ Ready)

> **How to Use This Note in Obsidian:**
> * Divided into **7 Exam Modules** covering all **52 topics** in your notes.
> * Every module is split into **3 difficulty tiers**:
>   1. 🟢 **Normal / Foundational** *(Direct concept checks — never lose easy marks here)*
>   2. 🟡 **Important & Most-Asked** *(High-probability exam & interviewer favorites)*
>   3. 🔴 **Tricky & Trap Questions** *(AI & placement exam favorites designed to catch careless mistakes)*

---

## ⚡ 5-Minute Pre-Exam Quick-Hit Cheat Sheet

* **Primitive sizes (Architecture Neutral):** `byte(1)`, `short(2)`, `int(4)`, `long(8)`, `float(4)`, `double(8)`, `char(2)`, `boolean(1 bit)`.
* **`javac` vs `java`:** Compile with `javac Demo.java`; run with `java Demo` (never `java Demo.class`).
* **`switch` disallowed types:** `long`, `float`, `double`, `boolean`.
* **Arrays vs `String` length:** `arr.length` (variable) vs `str.length()` (method).
* **`static` trap:** `Demo d = null; d.staticMethod();` $\rightarrow$ **Works!** (No `NullPointerException`).
* **Overloading vs Overriding:** Overloading = same name, **different params** (compile-time). Overriding = same signature, **IS-A** required (runtime). `static`/`private`/`final` cannot be overridden.
* **Integer Cache:** `Integer` caches **`-128` to `127`** (`100 == 100` is `true`, `200 == 200` is `false`).
* **Null in Collections:** `HashSet`/`LinkedHashSet` allow 1 `null`; `HashMap`/`LinkedHashMap` allow 1 `null` key; **`TreeSet`/`TreeMap` (`null` key)/`Hashtable`/`PriorityQueue`/`ArrayDeque` throw `NullPointerException`**.

---

## 📚 Module 1: Java Basics, JVM Architecture, Tokens & Data Types

### 🟢 Normal / Foundational MCQs

**Q1. Which component converts Java source code (`.java`) into platform-independent Bytecode (`.class`)?**
A) JVM
B) JRE
C) `javac` (Java Compiler)
D) JIT Compiler
> **Answer:** **C**
> **Explanation:** `javac` compiles `.java` source code into `.class` bytecode. The JVM (along with its Interpreter and JIT) executes that bytecode at runtime.

**Q2. Which of the following is the correct formula for the JDK?**
A) `JDK = JVM + Libraries`
B) `JDK = JRE + Development Tools (javac, java, jar)`
C) `JDK = JVM + ClassLoader`
D) `JDK = JIT + Garbage Collector`
> **Answer:** **B**
> **Explanation:** `JRE = JVM + Libraries` (for running apps), while `JDK = JRE + Development Tools` (for developing and compiling apps).

**Q3. Which of the following is NOT a Java primitive data type?**
A) `byte`
B) `char`
C) `String`
D) `boolean`
> **Answer:** **C**
> **Explanation:** Java has strictly 8 primitives (`byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`). `String` starts with a capital `S` and is a **non-primitive class** in `java.lang`.

**Q4. Which comment type is used by the `javadoc` tool to generate HTML API documentation?**
A) `// ...`
B) `/* ... */`
C) `/** ... */`
D) `# ...`
> **Answer:** **C**
> **Explanation:** `/** ... */` is a documentation comment. Single-line (`//`) and multi-line (`/* ... */`) comments are ignored by `javadoc`.

---

### 🟡 Important & Most-Asked MCQs

**Q5. Which statement about Java's platform independence is TRUE?**
A) Both Bytecode and the JVM are platform-independent.
B) Bytecode is platform-dependent, while the JVM is platform-independent.
C) Bytecode is platform-independent, while the JVM is platform-dependent.
D) `.java` files run directly on the CPU without translation.
> **Answer:** **C**
> **Explanation:** The same `.class` bytecode runs on any OS, but each OS (Windows, Linux, macOS) requires its own platform-specific JVM to translate that bytecode for local hardware.

**Q6. Why is `char` 2 bytes in Java instead of 1 byte like in C/C++?**
A) To store negative character values
B) Because Java uses Unicode to support international characters
C) To store strings inside `char`
D) Because `char` is a non-primitive type
> **Answer:** **B**
> **Explanation:** C/C++ used 1-byte ASCII (`0–255`), whereas Java uses 2-byte **Unicode** (`0–65,535`) to represent global language characters.

**Q7. Which of the following identifiers is INVALID in Java?**
A) `$amount`
B) `_salary`
C) `student_2`
D) `2ndStudent`
> **Answer:** **D**
> **Explanation:** Identifiers can contain `A-Z`, `a-z`, `0-9`, `$`, and `_`, but **cannot start with a digit** (`0-9`).

**Q8. What is the role of the Class Loader inside the JVM?**
A) Converts `.java` into `.class`
B) Deletes unused objects from RAM
C) Loads `.class` files from secondary storage (Hard Disk/ROM) into primary memory (RAM)
D) Allocates CPU time to threads
> **Answer:** **C**
> **Explanation:**
> ```text
> Hard Disk / ROM (.class) ──[Class Loader]──▶ RAM (Execution Memory)
> ```

---

### 🔴 Tricky & Trap MCQs

**Q9. What happens if you execute `java Demo.class` in the terminal for a valid `Demo.java`?**
A) Runs `Demo` normally
B) Recompiles `Demo.java`
C) Throws `ClassNotFoundException` / `NoClassDefFoundError`
D) Prints the bytecode
> **Answer:** **C**
> **Explanation:** The `java` launcher expects a **class name** (`java Demo`), not a filename. Writing `Demo.class` makes the JVM look for a class named `class` inside a package named `Demo`.

**Q10. What is the result of compiling the following code?**
```java
public class Test {
    public static void main(String[] args) {
        int x;
        System.out.println(x);
    }
}
```
A) Prints `0`
B) Prints `null`
C) Compile-Time Error
D) Runtime Error
> **Answer:** **C**
> **Explanation:** `x` is a **local variable**. Unlike global class variables, local variables do **not** get default values and must be explicitly initialized before use (`variable x might not have been initialized`).

**Q11. Which of the following lines will cause a Compile-Time Error?**
A) `float f = 10.5f;`
B) `float f = (float) 10.5;`
C) `long l = (long) 9876543210;`
D) `long l = 9876543210L;`
> **Answer:** **C**
> **Explanation:** Whole-number literals default to `int` **before** casting runs. `9876543210` exceeds `Integer.MAX_VALUE` (`2,147,483,647`), so `javac` fails immediately unless you add `L` (`9876543210L`).

**Q12. What happens when you write a nested multi-line comment like `/* outer /* inner */ outer */`?**
A) Compiles cleanly
B) Ignored by JVM at runtime
C) Compile-Time Error
D) Treated as documentation comment
> **Answer:** **C**
> **Explanation:** Multi-line comments cannot be nested. The compiler closes the comment at the **first** `*/` (after `inner`), leaving `outer */` as illegal Java syntax.

---

## 📚 Module 2: Operators, Type Casting, Control Flow & Arrays

### 🟢 Normal / Foundational MCQs

**Q13. Which operator is used to find the remainder of a division in Java?**
A) `/`
B) `%`
C) `//`
D) `rem`
> **Answer:** **B**
> **Explanation:** `/` returns the quotient (`17 / 5 = 3`), whereas `%` (modulo) returns the remainder (`17 % 5 = 2`).

**Q14. Which loop guarantees at least ONE execution of its body even if the condition is initially `false`?**
A) `for`
B) `while`
C) `do-while`
D) Enhanced `for-each`
> **Answer:** **C**
> **Explanation:** `do-while` is **exit-controlled**: it executes the body first and evaluates the `while (condition);` check afterward.

**Q15. What is the valid index range of an array declared as `int[] arr = new int[5];`?**
A) `1` to `5`
B) `0` to `5`
C) `0` to `4`
D) `-1` to `4`
> **Answer:** **C**
> **Explanation:** Arrays are zero-indexed from `0` to `arr.length - 1`. Accessing `arr[5]` throws `ArrayIndexOutOfBoundsException`.

**Q16. Which operator is the ONLY ternary operator in Java?**
A) `&&`
B) `? :`
C) `instanceof`
D) `++`
> **Answer:** **B**
> **Explanation:** `? :` takes 3 operands: `(condition) ? exprIfTrue : exprIfFalse`.

---

### 🟡 Important & Most-Asked MCQs

**Q17. Which data types are NOT allowed inside a Java `switch(...)` expression?**
A) `int`, `char`, `String`
B) `byte`, `short`, `enum`
C) `long`, `float`, `double`, `boolean`
D) `Integer`, `Character`
> **Answer:** **C**
> **Explanation:** `switch` supports `byte`, `short`, `char`, `int` (and their wrappers), `String`, and `enum`—never `long`, `float`, `double`, or `boolean`.

**Q18. What is the output of `(celsius * 9 / 5) + 32` when `double celsius = 37.0;` vs. `int celsius = 37;`?**
A) Both give `98.6`
B) First gives `98.6`, second gives `98`
C) First gives `98.6`, second gives `98.0`
D) Both give `69.0`
> **Answer:** **C**
> **Explanation:** Because `*` and `/` share precedence and run Left-to-Right: `37.0 * 9 = 333.0`, `333.0 / 5 = 66.6`, `+ 32 = 98.6`. For `int celsius = 37`: `37 * 9 = 333`, `333 / 5 = 66` (decimal `.6` lost!), `+ 32 = 98`. *(Watch out for `celsius * (9 / 5)` where `9 / 5` becomes `1`, giving `69.0`!)*

**Q19. What is the output of `System.out.println('A' + 'B');`?**
A) `AB`
B) `131`
C) `A B`
D) Compile-Time Error
> **Answer:** **B**
> **Explanation:** Single quotes denote `char` literals. Java promotes `'A'` (`65`) and `'B'` (`66`) to `int` and adds them (`65 + 66 = 131`).

**Q20. What does `System.out.println(new int[3][2].length);` print?**
A) `6`
B) `2`
C) `3`
D) `5`
> **Answer:** **C**
> **Explanation:** A 2D array in Java is an array of 1D arrays. `arr.length` gives the number of rows (`3`).

**Q21. What happens when `int[] arr = new int[-4];` is compiled and executed?**
A) Compile-Time Error
B) Creates an empty array of size 0
C) Compiles, then throws `NegativeArraySizeException` at runtime
D) Throws `ArrayIndexOutOfBoundsException`
> **Answer:** **C**
> **Explanation:** `-4` is a valid `int` at compile time, so `javac` accepts it, but the JVM throws `NegativeArraySizeException` at runtime.

---

### 🔴 Tricky & Trap MCQs

**Q22. What is the output of the following code?**
```java
System.out.println(10 + 20 + "Java" + 10 + 20);
```
A) `30Java30`
B) `1020Java1020`
C) `30Java1020`
D) Compile-Time Error
> **Answer:** **C**
> **Explanation:** `+` evaluates **Left-to-Right**:
> 1. `10 + 20` $\rightarrow$ `30` (numeric addition)
> 2. `30 + "Java"` $\rightarrow$ `"30Java"` (becomes a `String`!)
> 3. `"30Java" + 10` $\rightarrow$ `"30Java10"`
> 4. `"30Java10" + 20` $\rightarrow$ **`"30Java1020"`**

**Q23. What is the output of:**
```java
int x = 10;
boolean b = (x > 20) && (++x > 5);
System.out.println(x + " " + b);
```
A) `11 false`
B) `10 false`
C) `11 true`
D) `10 true`
> **Answer:** **B**
> **Explanation:** **Short-Circuit AND (`&&`):** Since `x > 20` (`10 > 20`) is `false`, Java skips `(++x > 5)` completely! `x` remains `10`.

**Q24. What does `byte b = (byte) 130; System.out.println(b);` print?**
A) `130`
B) `-128`
C) `-126`
D) Compile-Time Error
> **Answer:** **C**
> **Explanation:** `byte` ranges from `-128` to `127`. `130` overflows `127` by 3 steps and wraps around: `128 -> -128`, `129 -> -127`, `130 -> -126`.

**Q25. Which of these lines will fail to compile?**
A) `byte b = 10; b += 5;`
B) `byte b = 10; b++;`
C) `byte b = 10; b = b + 5;`
D) `byte b = 10; b = (byte) (b + 5);`
> **Answer:** **C**
> **Explanation:** Arithmetic on `byte` promotes the result to `int`, so `b + 5` is `int` and cannot fit in `byte` without casting. Both `b += 5` and `b++` perform an automatic implicit cast!

**Q26. What happens when you run:**
```java
System.out.println(10.0 / 0);
System.out.println(10 / 0);
```
A) Both throw `ArithmeticException`
B) First prints `Infinity`, second throws `ArithmeticException`
C) First prints `0.0`, second prints `0`
D) Compile-Time Error
> **Answer:** **B**
> **Explanation:** Floating-point division by zero (`10.0 / 0`) evaluates to IEEE-754 **`Infinity`** without crashing, while integer division by zero (`10 / 0`) throws `ArithmeticException: / by zero`.

**Q27. What is the output of:**
```java
int x = 5;
if (x = 10) {
    System.out.println("Yes");
}
```
A) `Yes`
B) Nothing prints
C) Compile-Time Error
D) Runtime Error
> **Answer:** **C**
> **Explanation:** `x = 10` is an **assignment** returning `int` (`10`), not a `boolean` (`x == 10`). Java `if` conditions strictly require `boolean`.

---

## 📚 Module 3: Methods, `Scanner`, `static` vs. `non-static` & JVM Memory

### 🟢 Normal / Foundational MCQs

**Q28. What are the two parts of a Method Signature in Java?**
A) Access modifier + Return type
B) Method name + Formal parameter list (types)
C) Return type + Method name
D) Modifiers + Return type + Body
> **Answer:** **B**
> **Explanation:** **Method Signature** = `methodName(paramTypes)` (e.g., `add(int, int)`). The compiler ignores return type and modifiers when checking signatures for overloading.

**Q29. Which package must be imported to use the `Scanner` class?**
A) `java.lang`
B) `java.io`
C) `java.util`
D) `java.net`
> **Answer:** **C**
> **Explanation:** `java.util.Scanner` must be imported explicitly (only `java.lang` is imported automatically).

**Q30. How should you read a single `char` using `Scanner sc`?**
A) `sc.nextChar()`
B) `sc.next().charAt(0)`
C) `sc.readChar()`
D) `sc.nextLine(0)`
> **Answer:** **B**
> **Explanation:** `Scanner` has no `nextChar()` method; read a token via `sc.next()` and extract index `0` with `.charAt(0)`.

**Q31. Where are static variables stored in JVM memory?**
A) Inside each Heap object
B) Stack Frame of `main()`
C) Static Pool Area (Class/Method Area)
D) CPU Registers
> **Answer:** **C**
> **Explanation:** Static variables have **one shared copy** stored in the Static Pool Area, never duplicated inside individual Heap objects.

---

### 🟡 Important & Most-Asked MCQs

**Q32. Why must the `main` method be `static`?**
A) So it runs faster
B) So it can be overloaded
C) So the JVM can invoke it via `ClassName.main()` without creating an object first
D) So it cannot be accessed from other classes
> **Answer:** **C**
> **Explanation:** At program startup, no objects exist in Heap memory. Making `main` `static` lets the JVM call it directly on the class.

**Q33. Which of the following `main` method signatures is INVALID as a program entry point?**
A) `static public void main(String[] args)`
B) `public static void main(String... args)`
C) `public static final void main(String args[])`
D) `public static int main(String[] args)`
> **Answer:** **D**
> **Explanation:** The entry-point `main` method must strictly return **`void`**. Swapping `public`/`static`, adding `final`, or using varargs (`String...`) are all valid.

**Q34. What is the difference between `sc.next()` and `sc.nextLine()`?**
A) `next()` reads integers, `nextLine()` reads strings
B) `next()` stops at the first whitespace/space; `nextLine()` reads the entire line including spaces until Enter
C) `nextLine()` stops at spaces; `next()` reads the full line
D) There is no difference
> **Answer:** **B**
> **Explanation:** If the user types `"Rahul Sharma"`, `sc.next()` captures `"Rahul"`, whereas `sc.nextLine()` captures `"Rahul Sharma"`.

**Q35. When a class has a `static { ... }` block, a non-static `{ ... }` block, a constructor, and `main()`, which executes FIRST?**
A) `main()`
B) Constructor
C) Non-static block
D) `static { ... }` block
> **Answer:** **D**
> **Explanation:** Exact order: **`static` block** (at class loading, once) $\rightarrow$ **`main()`** $\rightarrow$ **non-static `{ }` block** (on `new`) $\rightarrow$ **Constructor body**.

**Q36. Which statement about Pass-by-Value in Java is TRUE?**
A) Java passes primitives by value and objects by reference.
B) Java is strictly Pass-by-Value for both primitives and object references.
C) Java is strictly Pass-by-Reference.
D) Modifying a formal primitive parameter updates the caller's variable.
> **Answer:** **B**
> **Explanation:** Java always passes a **copy** of whatever is inside the variable (a copy of the primitive value, or a copy of the object's reference address).

---

### 🔴 Tricky & Trap MCQs

**Q37. What is the output of:**
```java
class Demo {
    static int x = 50;
    static void show() { System.out.println("Hi"); }
}
public class Test {
    public static void main(String[] args) {
        Demo d = null;
        System.out.println(d.x);
        d.show();
    }
}
```
A) Throws `NullPointerException` on `d.x`
B) Throws `NullPointerException` on `d.show()`
C) Prints `50` and `Hi`
D) Compile-Time Error
> **Answer:** **C**
> **Explanation:** Because `x` and `show()` are **`static`**, the compiler resolves `d.x` $\rightarrow$ `Demo.x` and `d.show()` $\rightarrow$ `Demo.show()` at compile time based on the reference type (`Demo`), ignoring that `d` is `null` at runtime!

**Q38. What happens if two methods in the same class are declared as:**
```java
public static int add(int a, int b) { return a + b; }
public static double add(int a, int b) { return a + b; }
```
A) Valid Method Overloading
B) Compile-Time Error (`method add(int, int) is already defined`)
C) Runtime Error
D) Calls whichever matches the assignment type
> **Answer:** **B**
> **Explanation:** Changing **only the return type** does NOT overload a method because both share the identical signature `add(int, int)`.

**Q39. Given two overloaded methods `void test(int a, double b)` and `void test(double a, int b)`, what happens when you call `test(10, 20);`?**
A) Calls `test(int, double)`
B) Calls `test(double, int)`
C) Compile-Time Error (`reference to test is ambiguous`)
D) Runtime Error
> **Answer:** **C**
> **Explanation:** Neither overload is a better match (`10` could widen in the 2nd, or `20` could widen in the 1st), causing an **Ambiguous Method Call** Compile-Time Error.

**Q40. What happens if you call `sc.nextLine()` immediately after `sc.nextInt()` when the user enters `25` and presses Enter?**
A) Waits normally for the next string input
B) Returns `""` (empty string) without waiting for input
C) Throws `InputMismatchException`
D) Throws `NullPointerException`
> **Answer:** **B**
> **Explanation:** `nextInt()` reads `25` and leaves the `\n` (Enter) in the buffer. `nextLine()` consumes that leftover `\n` immediately. Fix it by adding an extra `sc.nextLine();` right after `nextInt()`.

**Q41. What is the output of:**
```java
public class Test {
    static int a = 10;
    public static void main(String[] args) {
        int a = 20;
        System.out.print(a + " " + Test.a);
    }
}
```
A) `10 10`
B) `20 20`
C) `20 10`
D) Compile-Time Error
> **Answer:** **C**
> **Explanation:** **Variable Shadowing:** Local variable `a` (`20`) takes priority when printing `a`, while `Test.a` explicitly accesses the global static variable (`10`).

---

## 📚 Module 4: OOP Core — Objects, Constructors, `this`, `super`, Inheritance & Encapsulation

### 🟢 Normal / Foundational MCQs

**Q42. When does the Java compiler (`javac`) automatically insert a Default Constructor into a class?**
A) Always, even if you write constructors
B) Only when the class has **zero** programmer-defined constructors
C) Only when fields are `private`
D) Only when the class has a `main()` method
> **Answer:** **B**
> **Explanation:** The moment you write *any* constructor (even a parameterized one), the compiler stops generating the default no-arg constructor.

**Q43. Which keyword is used to establish an `IS-A` relationship between two classes?**
A) `implements`
B) `inherits`
C) `extends`
D) `super`
> **Answer:** **C**
> **Explanation:** `class Child extends Parent` establishes class-to-class inheritance (`implements` is for class-to-interface).

**Q44. Which members of a superclass are NOT inherited by its subclass?**
A) `public` methods and variables
B) `protected` methods and variables
C) `private` members and Constructors
D) `static` methods
> **Answer:** **C**
> **Explanation:** `private` members are hidden from subclasses, and Constructors are special initializers (not inherited—called via `super()`).

**Q45. Which relationship describes a `Car` containing an `Engine` (`private Engine e = new Engine();`)?**
A) `IS-A` (Inheritance)
B) `HAS-A` (Composition / Early Instantiation)
C) Polymorphism
D) Method Overriding
> **Answer:** **B**
> **Explanation:** A Car **HAS-A** Engine. Creating `new Engine()` directly inside `Car`'s field initializer is **Early Instantiation** (and Composition, since Engine depends on Car).

---

### 🟡 Important & Most-Asked MCQs

**Q46. Why does Java forbid Multiple Inheritance using classes (`class C extends A, B`)?**
A) To reduce `.class` file size
B) To prevent the **Diamond Problem** (method & constructor ambiguity)
C) Because classes cannot have constructors
D) Because Java does not support `super()`
> **Answer:** **B**
> **Explanation:** If both `A` and `B` define `m1()` and constructors, `C` would face ambiguity over which `m1()` and which `super()` to execute. Java achieves multiple inheritance cleanly via **Interfaces**.

**Q47. Which modifiers are ILLEGAL on a Java constructor?**
A) `public` and `private`
B) `protected` and `default`
C) `static`, `final`, and `abstract`
D) None—all modifiers work on constructors
> **Answer:** **C**
> **Explanation:** Constructors initialize object instances (so `static` is invalid), aren't inherited/overridden (`final` is meaningless), and must execute upon `new` (`abstract` is illegal).

**Q48. Which statement about `this()` and `super()` inside a constructor is TRUE?**
A) Both `this()` and `super()` can be used in the same constructor.
B) Both must be the **first statement** in a constructor, so they can never appear together.
C) `this()` can be called inside a `static` method.
D) `super()` calls a method of the same class.
> **Answer:** **B**
> **Explanation:** Both `this()` (same-class constructor chaining) and `super()` (parent constructor chaining) must occupy line 1 of a constructor, making them mutually exclusive.

**Q49. How do you make a class **Read-Only** using Encapsulation?**
A) Make fields `public`
B) Make fields `private` and provide **only setters**
C) Make fields `private` and provide **only getters**
D) Make the class `abstract`
> **Answer:** **C**
> **Explanation:** Providing only `public` getters (and no setters) lets external code read values without modifying them.

**Q50. What is the difference between Composition and Aggregation?**
A) Composition is `IS-A`; Aggregation is `HAS-A`
B) In Composition, the dependent object cannot exist without the owner (strong lifecycle); in Aggregation, both can exist independently (weak)
C) Aggregation uses `extends`; Composition uses `implements`
D) There is no difference
> **Answer:** **B**
> **Explanation:** House–Room is **Composition** (destroying the house destroys the room); Department–Teacher is **Aggregation** (teachers still exist if a department closes).

---

### 🔴 Tricky & Trap MCQs

**Q51. What happens when you compile and run this code?**
```java
class Book {
    String title;
    Book(String title) {
        title = title;
    }
}
public class Test {
    public static void main(String[] args) {
        Book b = new Book("Java");
        System.out.println(b.title);
    }
}
```
A) Prints `Java`
B) Prints `null`
C) Compile-Time Error
D) Throws `NullPointerException`
> **Answer:** **B**
> **Explanation:** Missing `this.`! `title = title;` assigns the parameter back to itself, leaving the Heap object's `this.title` untouched at its default **`null`**.

**Q52. What happens if `class A` defines `public A(int x) { }` (no zero-arg constructor) and `class B extends A { }` defines NO constructors?**
A) Compiles cleanly
B) Prints `0`
C) Compile-Time Error
D) Runtime Error
> **Answer:** **C**
> **Explanation:** Since `B` has no constructor, `javac` inserts `B() { super(); }`, which tries to call `A()`—which does not exist in `A`! Fix: explicitly write `B() { super(10); }`.

**Q53. What is `public void Pen() { System.out.println("Pen"); }` inside `class Pen`?**
A) Default constructor
B) Parameterized constructor
C) A regular non-static method (NOT a constructor)
D) Compile-Time Error
> **Answer:** **C**
> **Explanation:** Constructors **never** have a return type (not even `void`). Adding `void` turns `Pen()` into a normal method.

**Q54. If a class has 5 constructors, what is the MAXIMUM number of constructors that can contain a `this(...)` call?**
A) `5`
B) `4`
C) `1`
D) `0`
> **Answer:** **B**
> **Explanation:** By the **$n - 1$ rule**, at most $5 - 1 = 4$ constructors can use `this()`. If all 5 called `this()`, it would form a cycle and throw a `recursive constructor invocation` Compile-Time Error.

**Q55. Given `C extends B` and `B extends A`, how can `C` access a shadowed variable `age` in grandparent `A`?**
A) `super.super.age`
B) `A.age`
C) Only via a getter/method in `B` or casting `((A) this).age` — `super.super.age` is ILLEGAL
D) `this.super.age`
> **Answer:** **C**
> **Explanation:** `super.super` is strictly illegal in Java and causes a Compile-Time Error.

---

## 📚 Module 5: Polymorphism, Upcasting/Downcasting, Abstraction, Interfaces & `final`

### 🟢 Normal / Foundational MCQs

**Q56. Which 3 ingredients together achieve Run-Time Polymorphism in Java?**
A) Method Overloading + `static` + `final`
B) Inheritance (`IS-A`) + Upcasting + Method Overriding
C) Encapsulation + Constructors + `this()`
D) Packages + Imports + `Scanner`
> **Answer:** **B**
> **Explanation:** Upcasting a child object to a parent reference (`Animal a = new Dog();`) and calling an overridden method (`a.sound();`) triggers JVM dynamic dispatch at runtime.

**Q57. Every variable declared inside a Java `interface` is implicitly:**
A) `private static`
B) `public static final`
C) `protected final`
D) `default`
> **Answer:** **B**
> **Explanation:** Interface variables are implicitly `public static final` constants and must be initialized at declaration.

**Q58. Which statement about an `abstract` class is FALSE?**
A) It can contain both abstract and concrete methods.
B) It can contain constructors.
C) We can create an object of it directly using `new AbstractClass()`.
D) A subclass must override all abstract methods or be declared `abstract` itself.
> **Answer:** **C**
> **Explanation:** You **cannot** instantiate an `abstract` class directly with `new`, though it can have constructors (invoked via `super()` from child objects).

**Q59. What is a Marker Interface?**
A) An interface with exactly 1 abstract method
B) An empty interface with zero methods and zero constants (e.g., `Serializable`, `Cloneable`)
C) An interface with only `static` methods
D) An interface marked `final`
> **Answer:** **B**
> **Explanation:** Marker interfaces tag a class with metadata/capabilities for the JVM at runtime (1 abstract method = *Functional Interface*).

---

### 🟡 Important & Most-Asked MCQs

**Q60. What happens if a class implements an `interface Payment { void pay(); }` and writes `void pay() { ... }` (without `public`)?**
A) Compiles and runs fine
B) Compile-Time Error (attempting to assign weaker access privileges)
C) Throws `ClassCastException`
D) Treated as `private`
> **Answer:** **B**
> **Explanation:** Interface methods are implicitly **`public abstract`**. Omitting `public` in the implementing class gives it weaker `default` visibility, which violates overriding rules.

**Q61. When does `ClassCastException` occur?**
A) During primitive narrowing `(int) 10.5`
B) During implicit upcasting `Animal a = new Dog();`
C) At runtime when downcasting a parent reference to a child type that the actual Heap object is NOT an instance of
D) At compile time when classes are unrelated
> **Answer:** **C**
> **Explanation:** If `Animal a = new Animal();`, writing `Dog d = (Dog) a;` compiles, then throws `ClassCastException` at runtime. Always guard with `instanceof`.

**Q62. In a different package (`pkg2`), `class Child extends pkg1.Parent`. Which access modifier in `Parent` allows `Child` to inherit the member while blocking non-subclasses in `pkg2`?**
A) `private`
B) `default`
C) `protected`
D) `public`
> **Answer:** **C**
> **Explanation:** `protected` grants visibility inside the same package **plus** to subclasses in other packages, while blocking non-subclasses in other packages.

**Q63. Which combination of modifiers is ILLEGAL on a method or class?**
A) `public abstract`
B) `public static final`
C) `abstract final`
D) `protected final`
> **Answer:** **C**
> **Explanation:** `abstract` demands inheritance/overriding, whereas `final` forbids inheritance/overriding—they are direct opposites.

**Q64. Can an `abstract` class have zero `abstract` methods?**
A) No, at least 1 abstract method is mandatory
B) Yes, it is valid (e.g., to prevent direct instantiation)
C) Only if it has no constructors
D) Only if it is `final`
> **Answer:** **B**
> **Explanation:** Marking a concrete-only class as `abstract` is completely legal and prevents `new ClassName()`.

---

### 🔴 Tricky & Trap MCQs

**Q65. What is the output of:**
```java
class Parent {
    static void show() { System.out.print("Parent "); }
    void display() { System.out.print("ParentDisp"); }
}
class Child extends Parent {
    static void show() { System.out.print("Child "); }
    void display() { System.out.print("ChildDisp"); }
}
public class Test {
    public static void main(String[] args) {
        Parent p = new Child();
        p.show();
        p.display();
    }
}
```
A) `Child ChildDisp`
B) `Parent ParentDisp`
C) `Parent ChildDisp`
D) Compile-Time Error
> **Answer:** **C**
> **Explanation:** `static` methods undergo **Method Hiding** (Compile-Time Binding based on reference `Parent` $\rightarrow$ **`Parent`**). Non-static `display()` undergoes **Method Overriding** (Run-Time Binding based on Heap object `Child` $\rightarrow$ **`ChildDisp`**).

**Q66. What is the output of:**
```java
class A { int x = 10; }
class B extends A { int x = 20; }
public class Test {
    public static void main(String[] args) {
        A obj = new B();
        System.out.println(obj.x);
    }
}
```
A) `20`
B) `10`
C) `0`
D) Compile-Time Error
> **Answer:** **B**
> **Explanation:** **Variables are NOT polymorphic!** Only non-static methods are overridden at runtime; variables are bound at compile time based on the reference type (`A` $\rightarrow$ **`10`**).

**Q67. What does `String s = null; System.out.println(s instanceof String);` print?**
A) `true`
B) `false`
C) Throws `NullPointerException`
D) Compile-Time Error
> **Answer:** **B**
> **Explanation:** `null instanceof AnyType` **always returns `false`** (never throws `NullPointerException`).

**Q68. What happens when you run:**
```java
final StringBuilder sb = new StringBuilder("Core");
sb.append(" Java");
System.out.println(sb);
```
A) Compile-Time Error (`cannot modify final object`)
B) Prints `Core`
C) Prints `Core Java`
D) Runtime Error
> **Answer:** **C**
> **Explanation:** `final` locks the **reference variable `sb`** (so `sb = new StringBuilder(...)` fails), **NOT** the internal contents of a mutable `StringBuilder` object!

**Q69. Which statement about Java 8/9 interface methods is TRUE?**
A) Interfaces can have `default` and `static` methods with bodies, and Java 9 added `private` helper methods.
B) Interface `static` methods are inherited by implementing classes and called via object reference.
C) A class implementing two interfaces with the exact same `default` method compiles automatically without overriding.
D) Interfaces can have constructors in Java 8+.
> **Answer:** **A**
> **Explanation:** Interface `static` methods are called strictly via `InterfaceName.method()`, and conflicting `default` methods require explicit override resolution (`InterfaceA.super.m()`).

---

## 📚 Module 6: `Object` Class, `String`, Exceptions, File I/O & Serialization

### 🟢 Normal / Foundational MCQs

**Q70. How many methods are defined in `java.lang.Object`?**
A) `5`
B) `8`
C) `11`
D) `15`
> **Answer:** **C**
> **Explanation:** `Object` has 11 non-static methods (`toString`, `equals`, `hashCode`, `getClass`, `clone`, `finalize`, `wait` [3 overloads], `notify`, `notifyAll`).

**Q71. Which class is the parent of BOTH `Exception` and `Error`?**
A) `RuntimeException`
B) `Throwable`
C) `System`
D) `Serializable`
> **Answer:** **B**
> **Explanation:** `Object` $\rightarrow$ `Throwable` $\rightarrow$ `Exception` & `Error`.

**Q72. Which String class is mutable AND thread-safe (synchronized)?**
A) `String`
B) `StringBuilder`
C) `StringBuffer`
D) `StringTokenizer`
> **Answer:** **C**
> **Explanation:** `String` = Immutable; `StringBuffer` = Mutable + Synchronized (thread-safe); `StringBuilder` = Mutable + Not Synchronized (fastest).

**Q73. Which keyword prevents a sensitive field (like `password`) from being saved during Serialization?**
A) `volatile`
B) `transient`
C) `final`
D) `protected`
> **Answer:** **B**
> **Explanation:** `transient` excludes a field from serialization; on deserialization it restores to its default value (`null` / `0`).

---

### 🟡 Important & Most-Asked MCQs

**Q74. Which of these is a Checked (Compile-Time) Exception?**
A) `NullPointerException`
B) `ArithmeticException`
C) `ArrayIndexOutOfBoundsException`
D) `IOException`
> **Answer:** **D**
> **Explanation:** `RuntimeException` and its children (`NPE`, `ArithmeticException`, `IndexOutOfBoundsException`, `ClassCastException`) are **Unchecked**. Direct subclasses of `Exception` like `IOException`, `SQLException`, and `ClassNotFoundException` are **Checked**.

**Q75. What does the default `equals(Object obj)` method in `java.lang.Object` compare?**
A) Object field values
B) Object memory references (same as `==`)
C) `toString()` outputs
D) Class names
> **Answer:** **B**
> **Explanation:** Unless overridden (as in `String`, `Integer`, or your custom class), `Object.equals()` runs `return (this == obj);`.

**Q76. What is the `equals()` and `hashCode()` contract in Java?**
A) If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` MUST be `true`.
B) If `a.hashCode() == b.hashCode()` is `true`, then `a.equals(b)` MUST be `true`.
C) `hashCode()` must return a unique number for equal objects.
D) They are completely unrelated.
> **Answer:** **A**
> **Explanation:** Equal objects must produce identical hash codes; however, two unequal objects may occasionally share a hash code (collision).

**Q77. What happens if you try to serialize an object whose class does NOT implement `java.io.Serializable`?**
A) Saves only `public` fields
B) Compile-Time Error
C) Throws `NotSerializableException` at runtime
D) Saves as an empty file
> **Answer:** **C**
> **Explanation:** `ObjectOutputStream.writeObject()` checks `instanceof Serializable` at runtime and throws `NotSerializableException` if missing.

**Q78. Which `try-catch-finally` combination is INVALID in Java?**
A) `try { } catch (Exception e) { }`
B) `try { } finally { }`
C) `try { }` *(alone)*
D) `try { } catch (ArithmeticException e) { } catch (Exception e) { } finally { }`
> **Answer:** **C**
> **Explanation:** A `try` block must be followed by at least one `catch` or `finally` block (unless it is a Java 7+ try-with-resources statement).

---

### 🔴 Tricky & Trap MCQs

**Q79. Assuming `"Hello"` is NOT yet in the String Constant Pool, how many objects are created by `String s = new String("Hello");`?**
A) `1`
B) `2`
C) `3`
D) `0`
> **Answer:** **B**
> **Explanation:** **2 objects**: (1) `"Hello"` literal inside the **String Constant Pool (SCP)**, and (2) a new `String` object in **regular Heap memory** referenced by `s`.

**Q80. What is the output of:**
```java
String s = "Java";
s.concat(" Rules");
System.out.println(s);
```
A) `Java Rules`
B) `Java`
C) `Rules`
D) Compile-Time Error
> **Answer:** **B**
> **Explanation:** `String` is **immutable**. `s.concat(" Rules")` creates a new `"Java Rules"` object, but since it isn't assigned back to `s`, `s` still points to `"Java"`.

**Q81. What does this method return?**
```java
public static int test() {
    try {
        return 10;
    } finally {
        return 20;
    }
}
```
A) `10`
B) `20`
C) `30`
D) Compile-Time Error
> **Answer:** **B**
> **Explanation:** `finally` **always executes** before the method exits, so `return 20;` overrides the pending `return 10;` from `try`! *(Only `System.exit(0)` or a fatal JVM crash skips `finally`.)*

**Q82. What happens when compiling:**
```java
try {
    int x = 10 / 0;
} catch (Exception e) {
    System.out.println("General");
} catch (ArithmeticException e) {
    System.out.println("Math");
}
```
A) Prints `General`
B) Prints `Math`
C) Compile-Time Error (`exception ArithmeticException has already been caught`)
D) Prints both
> **Answer:** **C**
> **Explanation:** `catch` blocks must be ordered from **Child (Specific) $\rightarrow$ Parent (General)**. Placing `Exception` before `ArithmeticException` makes the second catch unreachable!

**Q83. Which `final`, `finally`, `finalize()` statement is TRUE?**
A) `finalize()` is guaranteed to run immediately when `obj = null`.
B) `finally` is a method of `Object`.
C) `final` is a modifier; `finally` is an exception cleanup block; `finalize()` was a deprecated `Object` method called by GC before collecting an object.
D) `final` variables can be reassigned inside `finally`.
> **Answer:** **C**
> **Explanation:** `final` = modifier; `finally` = `try-catch` cleanup block; `finalize()` = `protected` GC hook in `Object` (deprecated in Java 9+).

**Q84. In Java serialization, if a class has `static int count = 5;` and `transient String pass = "abc";`, what are their values immediately after deserialization in the same running JVM?**
A) `count = 0, pass = null`
B) `count = 5, pass = "abc"`
C) `count = 5, pass = null`
D) `count = 0, pass = "abc"`
> **Answer:** **C**
> **Explanation:** `transient` resets to default (`null`). `static` is not serialized with the object, so it reflects the class's current value in memory (`5`).

---

## 📚 Module 7: Wrapper Classes, Generics, Collections, Multithreading, Java 8 & Enums/GC

### 🟢 Normal / Foundational MCQs

**Q85. What is the default initial capacity and growth factor of `ArrayList`?**
A) Capacity `16`, grows by `2x`
B) Capacity `10`, grows by `1.5x` (`50%`)
C) Capacity `10`, grows by `2x` (`100%`)
D) Capacity `8`, grows by `1.5x`
> **Answer:** **B**
> **Explanation:** `ArrayList` starts with default capacity **10** and grows by **1.5x** (`old + (old >> 1)`). `Vector` starts at 10 and grows by **2x**.

**Q86. Which `Set` implementation keeps elements in sorted ascending order?**
A) `HashSet`
B) `LinkedHashSet`
C) `TreeSet`
D) `CopyOnWriteArraySet`
> **Answer:** **C**
> **Explanation:** `HashSet` = unordered; `LinkedHashSet` = insertion order; `TreeSet` = sorted order (Red-Black Tree).

**Q87. Why does `Map` NOT extend the `Collection` interface?**
A) Because `Map` is deprecated
B) Because `Collection` holds single elements (`add(E)`), while `Map` stores Key–Value pairs (`put(K, V)`)
C) Because `Map` only stores primitives
D) Because `Map` cannot be iterated
> **Answer:** **B**
> **Explanation:** Single-element methods like `add(E)` don't fit Key–Value pairs, so `Map` has its own hierarchy in `java.util`.

**Q88. Which Functional Interface has the abstract method `boolean test(T t)` and is used in `Stream.filter()`?**
A) `Function<T, R>`
B) `Consumer<T>`
C) `Supplier<T>`
D) `Predicate<T>`
> **Answer:** **D**
> **Explanation:** `Predicate` (`test` $\rightarrow$ `filter`), `Function` (`apply` $\rightarrow$ `map`), `Consumer` (`accept` $\rightarrow$ `forEach`), `Supplier` (`get`).

---

### 🟡 Important & Most-Asked MCQs

**Q89. Which implementation throws `NullPointerException` if you try to insert a `null` element (or `null` key)?**
A) `ArrayList`
B) `HashSet`
C) `HashMap`
D) `TreeSet` and `TreeMap`
> **Answer:** **D**
> **Explanation:** `TreeSet` and `TreeMap` compare keys/elements via `compareTo()` / `compare()`, throwing `NullPointerException` on `null`. (`Hashtable`, `PriorityQueue`, and `ArrayDeque` also forbid `null`.)

**Q90. How does `HashSet` prevent duplicate elements internally?**
A) By sorting all elements
B) By backing itself with an internal `HashMap` (`map.put(elem, PRESENT)`)
C) By using an `ArrayList` loop
D) By throwing `DuplicateException`
> **Answer:** **B**
> **Explanation:** `HashSet` stores every element as a **key** in an internal `HashMap`, relying on `hashCode()` and `equals()` to reject duplicates (returning `false`).

**Q91. What happens in `HashMap` (Java 8+) when too many keys collide into the same bucket (treeify threshold = 8)?**
A) `HashMap` throws `HashCollisionException`
B) It converts that bucket's LinkedList into a balanced **Red-Black Tree** (when capacity $\ge 64$)
C) It deletes the older keys
D) It switches to `TreeMap`
> **Answer:** **B**
> **Explanation:** Converting long bucket LinkedLists (8+ nodes) into Red-Black Trees improves worst-case lookup from $O(n)$ to $O(\log n)$.

**Q92. Why is implementing `Runnable` preferred over extending `Thread`?**
A) `Runnable` runs 10x faster
B) Because Java supports only single class inheritance—`implements Runnable` lets your class still `extend` another domain class
C) `Thread` has no `run()` method
D) `Runnable` doesn't need `start()`
> **Answer:** **B**
> **Explanation:** Extending `Thread` uses up your single `extends` slot; implementing `Runnable` keeps inheritance open and cleanly separates task from thread.

**Q93. What is the difference between `Comparable` and `Comparator`?**
A) `Comparable` (`java.lang`) defines natural sorting via `compareTo(T o)`; `Comparator` (`java.util`) defines custom/multiple sort orders via `compare(T o1, T o2)`.
B) `Comparator` modifies the entity class; `Comparable` does not.
C) `Comparable` has `compare(o1, o2)`.
D) Both are identical.
> **Answer:** **A**
> **Explanation:** `Comparable` = inside entity class (`compareTo`, 1 arg); `Comparator` = separate class or Lambda (`compare`, 2 args).

**Q94. Which Stream operation is a Terminal Operation (triggers execution)?**
A) `filter()`
B) `map()`
C) `distinct()`
D) `collect()` / `forEach()`
> **Answer:** **D**
> **Explanation:** `filter()`, `map()`, `sorted()`, and `distinct()` are **lazy intermediate** operations; `collect()`, `forEach()`, `count()`, and `reduce()` are **terminal** operations.

---

### 🔴 Tricky & Trap MCQs

**Q95. What is the output of:**
```java
Integer a = 100, b = 100;
Integer x = 200, y = 200;
System.out.println((a == b) + " " + (x == y));
```
A) `true true`
B) `false false`
C) `true false`
D) `false true`
> **Answer:** **C**
> **Explanation:** Java caches `Integer` objects in **`-128` to `127`**. `100` points to the same cached object (`true`), while `200` creates two distinct Heap objects (`false`).

**Q96. What is the output of:**
```java
System.out.println(Boolean.parseBoolean("YES") + " " + Boolean.parseBoolean("TrUe"));
```
A) `true true`
B) `false true`
C) Throws `NumberFormatException`
D) `false false`
> **Answer:** **B**
> **Explanation:** `Boolean.parseBoolean(s)` returns `true` **only** if `s` equals `"true"` ignoring case (`"TrUe"` $\rightarrow$ `true`); everything else returns `false` without throwing an exception.

**Q97. Which of the following lines causes a Compile-Time Error?**
A) `List<Integer> l1 = new ArrayList<>();`
B) `List<?> l2 = new ArrayList<String>();`
C) `List<Object> l3 = new ArrayList<String>();`
D) `List<? extends Number> l4 = new ArrayList<Integer>();`
> **Answer:** **C**
> **Explanation:** Generics are **invariant**! Even though `String` is a subclass of `Object`, `ArrayList<String>` is **NOT** a subtype of `ArrayList<Object>`.

**Q98. What happens if you modify an `ArrayList` using `list.remove(0)` while looping over it with a `for-each` loop?**
A) Skips one element silently
B) Works normally
C) Throws `ConcurrentModificationException` (Fail-Fast)
D) Throws `NoSuchElementException`
> **Answer:** **C**
> **Explanation:** Standard collections use **Fail-Fast** iterators (`modCount` mismatch). Always use **`itr.remove()`** on an explicit `Iterator` to remove safely during iteration.

**Q99. What happens if you call `t.start();` TWICE on the same `Thread` object (`t.start(); t.start();`)?**
A) Runs the thread twice
B) Ignores the second call
C) Throws `IllegalThreadStateException` at runtime
D) Compile-Time Error
> **Answer:** **C**
> **Explanation:** A thread that has already started or terminated can never be started again (`IllegalThreadStateException`).

**Q100. What is the key difference between `Thread.sleep(1000)` and `obj.wait()`?**
A) `sleep()` releases the `synchronized` lock; `wait()` keeps it.
B) `sleep()` keeps the `synchronized` lock; `wait()` releases the lock so other threads can enter.
C) Both release all locks.
D) `wait()` is a `static` method of `Thread`.
> **Answer:** **B**
> **Explanation:** `Thread.sleep()` pauses without dropping any monitor lock; `Object.wait()` (inside `synchronized`) pauses AND immediately releases the lock until `notify()`/`notifyAll()` wakes it.

**Q101. What happens when you call `t.run()` directly instead of `t.start()`?**
A) Starts a new concurrent thread normally
B) Executes `run()` synchronously on the current `main` thread without creating a new thread
C) Throws `IllegalThreadStateException`
D) Compile-Time Error
> **Answer:** **B**
> **Explanation:** Only `t.start()` asks the JVM to allocate a new Call Stack and schedule a concurrent thread; `t.run()` is just a plain method call!

**Q102. What happens if you try to reuse the same Java 8 `Stream` reference for two terminal operations (`stream.count(); stream.forEach(...);`)?**
A) Prints all elements after counting
B) Throws `IllegalStateException` (`stream has already been operated upon or closed`)
C) Returns `0`
D) Compile-Time Error
> **Answer:** **B**
> **Explanation:** A `Stream` can be consumed **only ONCE**; reuse throws `IllegalStateException`.

**Q103. Which statement about `enum` constructors is TRUE?**
A) Must be `public` so callers can create constants
B) Are implicitly `private` (cannot be `public` or `protected`)
C) Can extend another `class`
D) Cannot have fields or methods
> **Answer:** **B**
> **Explanation:** `enum` implicitly extends `java.lang.Enum` (so it can implement interfaces, not extend classes), and its constructors are strictly `private`.

---

## 📚 Module 8 (Bonus): Full-Marks Edge-Case MCQs (AI & Interview Traps)

> **Why Module 8 Matters:** These **30 bonus MCQs** target the exact subtle rules (Bitwise, Octal/Hex literals, Parent–Child execution order, Overloading priority, `StringBuilder` capacity, `Arrays.asList`, `Optional`, `AutoCloseable`, and Thread locks) that separate an **85% score** from **60/60 full marks**.

### 🟢 Normal / Quick Core Gaps

**Q104. When you run a Java program with NO command-line arguments (`java Demo`), what is `args` inside `public static void main(String[] args)`?**
A) `null`
B) An empty array with `args.length == 0`
C) An array of size `1` containing `""`
D) Causes `NullPointerException`
> **Answer:** **B**
> **Explanation:** The JVM always creates a non-null `String[]` array. When zero arguments are passed, `args.length` is `0` (accessing `args[0]` throws `ArrayIndexOutOfBoundsException`, not `NullPointerException`).

**Q105. What is the default initial capacity of `new StringBuilder()` and `new HashMap<>()` respectively?**
A) `10` and `16`
B) `16` and `16`
C) `16` and `10`
D) `32` and `16`
> **Answer:** **B**
> **Explanation:** Both `StringBuilder` (and `StringBuffer`) and `HashMap` default to **`16`** (`ArrayList` and `Vector` default to **`10`**).

**Q106. What is the valid priority range and default priority of a Java `Thread`?**
A) Range `0–10`, default `5`
B) Range `1–10`, default `5` (`NORM_PRIORITY`)
C) Range `1–5`, default `3`
D) Range `0–100`, default `50`
> **Answer:** **B**
> **Explanation:** `Thread.MIN_PRIORITY = 1`, `Thread.NORM_PRIORITY = 5` (default), `Thread.MAX_PRIORITY = 10`. Passing `0` or `11` to `setPriority()` throws `IllegalArgumentException`.

**Q107. What interface must a class implement to be used inside Java 7's `try-with-resources` statement (`try (MyResource r = new MyResource())`)?**
A) `Serializable`
B) `Cloneable`
C) `AutoCloseable` (or `Closeable`)
D) `Runnable`
> **Answer:** **C**
> **Explanation:** Any resource opened inside `try (...)` must implement **`java.lang.AutoCloseable`** (which defines `close()`), so the JVM closes it automatically when exiting `try`.

**Q108. What is the output of `"programming".substring(3, 7)`?**
A) `"gramm"`
B) `"gram"`
C) `"ogra"`
D) `"grammi"`
> **Answer:** **B**
> **Explanation:** `substring(beginIndex, endIndex)` includes `beginIndex` (`3` = `'g'`) and **excludes** `endIndex` (`7` = `'m'`), taking indices `3, 4, 5, 6` $\rightarrow$ **`"gram"`**.

---

### 🟡 Important & Most-Asked Edge Cases

**Q109. What is the output of the following Bitwise & Shift operations?**
```java
System.out.println((5 & 3) + " " + (5 ^ 3) + " " + (8 << 2));
```
A) `1 6 32`
B) `7 6 2`
C) `1 2 32`
D) `0 6 16`
> **Answer:** **A**
> **Explanation:** In 4-bit binary: `5 = 0101`, `3 = 0011`:
> * `5 & 3` (AND) = `0001` = **`1`**
> * `5 ^ 3` (XOR: 1 if bits differ) = `0110` = **`6`**
> * `8 << 2` (Left shift by 2 = $8 \times 2^2$) = **`32`**

**Q110. Which method executes FIRST, and in what exact order, when `new Child()` runs in `class Child extends Parent`?**
```java
class Parent {
    static { System.out.print("1 "); }
    { System.out.print("2 "); }
    Parent() { System.out.print("3 "); }
}
class Child extends Parent {
    static { System.out.print("4 "); }
    { System.out.print("5 "); }
    Child() { System.out.print("6 "); }
    public static void main(String[] args) {
        new Child();
    }
}
```
A) `1 2 3 4 5 6`
B) `4 1 2 3 5 6`
C) `1 4 2 3 5 6`
D) `1 4 5 6 2 3`
> **Answer:** **C**
> **Explanation:** Golden Inheritance Initialization Order:
> 1. All `static` blocks load top-down: **Parent `static` (`1`) $\rightarrow$ Child `static` (`4`)**
> 2. On `new Child()`, `super()` runs Parent first: **Parent instance (`2`) $\rightarrow$ Parent constructor (`3`)**
> 3. Control returns to Child: **Child instance (`5`) $\rightarrow$ Child constructor (`6`)**
> Output: **`1 4 2 3 5 6`**.

**Q111. Which overloaded method is called by `test(10);`?**
```java
static void test(long a)    { System.out.println("long"); }
static void test(Integer a) { System.out.println("Integer"); }
static void test(int... a)  { System.out.println("varargs"); }
```
A) `Integer`
B) `long`
C) `varargs`
D) Compile-Time Error (ambiguous)
> **Answer:** **B**
> **Explanation:** Overloading resolution priority in Java is strictly:
> **Exact Match $>$ Widening (`int` $\rightarrow$ `long`) $>$ Autoboxing (`int` $\rightarrow$ `Integer`) $>$ Varargs (`int...`)**.
> Widening always beats Autoboxing and Varargs!

**Q112. What is the output of:**
```java
class Student {
    String name;
    Student(String name) { this.name = name; }
}
public class Test {
    static void change(Student s) {
        s.name = "Riya";
        s = new Student("Amit");
    }
    public static void main(String[] args) {
        Student st = new Student("Sahil");
        change(st);
        System.out.println(st.name);
    }
}
```
A) `Sahil`
B) `Riya`
C) `Amit`
D) `null`
> **Answer:** **B**
> **Explanation:** Java passes a **copy of the object's reference**. `s.name = "Riya"` modifies the actual Heap object that `st` points to! Then `s = new Student("Amit")` only points the local copy `s` to a new object—`st` still points to `"Riya"`.

**Q113. Which of the following is a valid Covariant Return Type in Method Overriding?**
A) Parent returns `int`; Child overriding method returns `long`
B) Parent returns `double`; Child overriding method returns `int`
C) Parent returns `Object` (or `Animal`); Child overriding method returns `String` (or `Dog`)
D) Parent returns `void`; Child overriding method returns `int`
> **Answer:** **C**
> **Explanation:** Covariant return types apply **only to non-primitive (reference) types** where the child's return type is a subclass of the parent's return type. Primitives must match identically.

**Q114. What is the capacity of `StringBuilder sb = new StringBuilder();` after appending 17 characters (`sb.append("12345678901234567")`)?**
A) `17`
B) `32`
C) `34`
D) `24`
> **Answer:** **C**
> **Explanation:** Initial capacity is `16`. Once exceeded, `StringBuilder` / `StringBuffer` grows using **`(oldCapacity * 2) + 2`** = `(16 * 2) + 2 =` **`34`**.

**Q115. What happens when `List<Integer> list = Arrays.asList(10, 20, 30);` is modified?**
A) Both `list.set(0, 99)` and `list.add(40)` work normally
B) `list.set(0, 99)` works, but `list.add(40)` throws `UnsupportedOperationException`
C) Both throw `UnsupportedOperationException`
D) Compile-Time Error
> **Answer:** **B**
> **Explanation:** `Arrays.asList(...)` returns a **fixed-size** list backed by the array—you can replace elements with `set()`, but you cannot change its size (`add()`/`remove()` throw `UnsupportedOperationException`). *(By contrast, `List.of(...)` is completely immutable—even `set()` fails!)*

**Q116. What is the default Load Factor of `HashMap`, and when does a default 16-bucket `HashMap` resize to 32 buckets?**
A) `0.50` — resizes after `8` entries
B) `0.75` — resizes after `12` entries ($16 \times 0.75$)
C) `1.00` — resizes after `16` entries
D) `0.75` — resizes after `16` entries
> **Answer:** **B**
> **Explanation:** Default capacity = `16`, default load factor = `0.75`, threshold = $16 \times 0.75 = 12$. Adding the 13th entry triggers rehashing to `32` buckets.

**Q117. Which Varargs method declaration will cause a Compile-Time Error?**
A) `void print(int... nums)`
B) `void print(String label, int... nums)`
C) `void print(int... nums, String label)`
D) `void print(int[]... arrays)`
> **Answer:** **C**
> **Explanation:** A method can have at most **one** varargs parameter, and it **must be the last parameter** in the parameter list.

**Q118. What is the difference between `>>` and `>>>` in Java?**
A) `>>` shifts left; `>>>` shifts right
B) `>>` is signed right shift (preserves sign bit); `>>>` is unsigned right shift (fills leftmost bits with `0`)
C) `>>>` works only on `double`
D) Both are identical for negative numbers
> **Answer:** **B**
> **Explanation:** For negative numbers, `>>` keeps the leading `1` sign bit (preserving negativity), whereas `>>>` fills left bits with `0` (turning negative numbers into large positive values).

---

### 🔴 Tricky & AI-Exam Trap MCQs

**Q119. What is the output of:**
```java
int x = 010;
System.out.println(x);
```
A) `10`
B) `8`
C) `2`
D) Compile-Time Error
> **Answer:** **B**
> **Explanation:** **Octal Literal Trap!** Any integer literal starting with a leading **`0`** (`010`) is treated as **Octal (base 8)**: $(1 \times 8^1) + (0 \times 8^0) = \mathbf{8}$! *(Similarly, `0x10` is Hex = `16`, and `0b10` is Binary = `2`.)*

**Q120. What is the output of `System.out.println(~5);`?**
A) `-5`
B) `-6`
C) `4`
D) `6`
> **Answer:** **B**
> **Explanation:** Bitwise NOT (`~`) inverts all bits in two's complement, which always equals **`-(n + 1)`**. So `~5` = `-(5 + 1)` = **`-6`** (and `~(-5)` = `4`).

**Q121. What is the output of:**
```java
String s1 = new String("Java");
String s2 = s1.intern();
String s3 = "Java";
System.out.println((s1 == s3) + " " + (s2 == s3));
```
A) `true true`
B) `false true`
C) `false false`
D) `true false`
> **Answer:** **B**
> **Explanation:** `s1` points to a regular Heap object, while `s3` points to the `"Java"` literal in the **String Constant Pool (SCP)** (`s1 == s3` is `false`). Calling `s1.intern()` returns the **SCP reference**, so `s2 == s3` is **`true`**!

**Q122. What happens when you run:**
```java
String s = null;
switch (s) {
    case "A": System.out.println("A"); break;
    default: System.out.println("Default");
}
```
A) Prints `Default`
B) Prints `null`
C) Throws `NullPointerException`
D) Compile-Time Error
> **Answer:** **C**
> **Explanation:** Passing `null` into `switch (s)` throws **`NullPointerException`** immediately because Java calls `s.hashCode()`/`s.equals()` internally before checking `case` or `default`!

**Q123. What happens when you execute:**
```java
Optional<String> opt = Optional.of(null);
System.out.println(opt.orElse("Default"));
```
A) Prints `Default`
B) Prints `null`
C) Throws `NullPointerException` on `Optional.of(null)`
D) Compile-Time Error
> **Answer:** **C**
> **Explanation:** **`Optional.of(value)`** strictly forbids `null` and throws `NullPointerException` immediately! Use **`Optional.ofNullable(null)`** when the value might be `null`.

**Q124. What is the `size()` of `TreeSet` after running:**
```java
TreeSet<String> ts = new TreeSet<>((a, b) -> 0);
ts.add("Java");
ts.add("Python");
ts.add("C++");
System.out.println(ts.size());
```
A) `3`
B) `1`
C) `0`
D) Throws `ClassCastException`
> **Answer:** **B**
> **Explanation:** Because the Comparator always returns **`0`**, `TreeSet` considers `"Python"` and `"C++"` to be **equal (duplicates)** of `"Java"` and refuses to add them—so `size()` is **`1`** (`["Java"]`)!

**Q125. Which of the following numeric literals with underscores is INVALID (Compile-Time Error)?**
A) `int a = 1_00_000;`
B) `double d = 1_2.3_4;`
C) `int b = 100_;`
D) `long l = 99_99L;`
> **Answer:** **C**
> **Explanation:** Underscores can only sit **between digits**—never at the start (`_100` is an identifier), at the end (`100_`), right next to a decimal point (`10_.5`), or right before `L`/`f` (`100_L`).

**Q126. What is the output of:**
```java
outer:
for (int i = 1; i <= 3; i++) {
    for (int j = 1; j <= 3; j++) {
        if (i == 2 && j == 2) break outer;
        System.out.print(i + "" + j + " ");
    }
}
```
A) `11 12 13 21`
B) `11 12 13 21 31 32 33`
C) `11 12 13`
D) Compile-Time Error
> **Answer:** **A**
> **Explanation:** A **labeled `break outer;`** exits the entire `outer` loop—not just the inner `j` loop! So after `21`, when `i == 2 && j == 2`, both loops stop completely.

**Q127. If a `synchronized static` method and a `synchronized` non-static method are in the same class `Demo`, can two threads execute them AT THE SAME TIME on `Demo d = new Demo();`?**
A) No, both share the same lock
B) Yes! Because the `static` method locks on `Demo.class` (Class lock), while the non-static method locks on `d` (Object lock)
C) Compile-Time Error
D) Throws `IllegalMonitorStateException`
> **Answer:** **B**
> **Explanation:** **Class-level lock (`Demo.class`)** and **Object-level lock (`this`)** are two completely independent locks, so they do not block each other.

**Q128. What is the output of:**
```java
public class Test {
    public static void main(String[] args) {
        int i = 1;
        do {
            i++;
        } while (i < 1);
        System.out.println(i);
    }
}
```
A) `1`
B) `2`
C) `0`
D) Infinite loop
> **Answer:** **B**
> **Explanation:** `do-while` runs the body **once** before checking the condition: `i` becomes `2`, then `2 < 1` is `false`, so the loop exits and prints **`2`**.

**Q129. What happens when `List<Integer> list = List.of(10, 20, null);` executes?**
A) Creates a list of size `3` with `null` at index `2`
B) Throws `NullPointerException`
C) Compile-Time Error
D) Ignores `null` and creates size `2`
> **Answer:** **B**
> **Explanation:** Java 9+ unmodifiable factory methods **`List.of()`**, **`Set.of()`**, and **`Map.of()`** strictly reject `null` elements/keys/values and throw `NullPointerException` immediately!

**Q130. What is the output of:**
```java
Integer a = 128;
Integer b = 128;
System.out.println((a == b) + " " + (a.intValue() == b.intValue()));
```
A) `true true`
B) `false true`
C) `false false`
D) `true false`
> **Answer:** **B**
> **Explanation:** `128` is outside the `-128..127` Integer cache pool, so `a == b` compares two distinct Heap object references (`false`). `a.intValue() == b.intValue()` compares primitive `int` values (`128 == 128` $\rightarrow$ **`true`**).

**Q131. Which of the following statements about `Overloading` vs. `Overriding` with Exceptions is TRUE?**
A) An overriding method in a child class CANNOT throw a broader (parent) Checked Exception than the overridden parent method.
B) An overriding method CANNOT throw new Unchecked (`RuntimeException`) exceptions.
C) Overloading methods must throw the exact same exceptions.
D) Constructors cannot throw exceptions.
> **Answer:** **A**
> **Explanation:** If a parent method throws `FileNotFoundException`, the overriding child method can throw `FileNotFoundException` or **no** checked exception, **NOT** broader `IOException` or `Exception` (though it *can* throw any Unchecked `RuntimeException`).

**Q132. What happens when you execute:**
```java
class Test {
    public static void main(String[] args) {
        System.out.println(args == null);
    }
}
```
A) `true`
B) `false`
C) Compile-Time Error
D) Throws `NullPointerException`
> **Answer:** **B**
> **Explanation:** The JVM passes a zero-length array `new String[0]` when no arguments are given—never `null`—so `args == null` is **`false`**.

**Q133. What is the output of:**
```java
byte b = 10;
b = (byte) (b + 120);
System.out.println(b);
```
A) `130`
B) `-126`
C) `127`
D) Compile-Time Error
> **Answer:** **B**
> **Explanation:** `10 + 120 = 130`. Casting `130` to `byte` wraps past `127`: `128 -> -128`, `129 -> -127`, `130 ->` **`-126`**.

# 🧠 Core Java Exam Prep — Master Pseudo-Code & Output Tracing Bank (36 Traces)

> **How This Note Solves Code-Tracing Confusion:**
> Stop trying to hold changing variables in your head. Use the **4-Step Dry-Run Box Method** below, try picking an option (`A/B/C/D`) for each question, and check the **Visual Trace Tables & Memory Diagrams** right underneath.

---

## 🛠️ The 4-Step Method to Trace ANY Java Pseudo-Code Without Confusion

1. **Draw a Dry-Run Table on Rough Paper:** Make columns for every variable + Condition + Output.
   ```text
   Step / Line |  a  |  b  | Condition | Output
   ```
2. **Track Memory (Stack vs. Heap) for Objects & Arrays:**
   * **Primitives (`int`, `boolean`)** $\rightarrow$ store values directly; methods receive a **copy** (original stays untouched).
   * **Objects & Arrays** $\rightarrow$ variables hold **addresses (`0x1`)**; changing `obj.field` or `arr[0]` changes the shared Heap object, whereas `obj = new ...` only moves the local pointer.
3. **Evaluate Expressions Strictly Using Precedence + Left-to-Right:**
   * `++a` (change **first**, then use value) vs. `a++` (use **old** value, then change `a`).
   * `10 + 20 + "Hi"` = `"30Hi"` (adds first), whereas `"Hi" + 10 + 20` = `"Hi1020"` (concatenates left-to-right).
4. **Watch the Execution Flow Order:**
   * **Static blocks** run once at class load $\rightarrow$ **`main()`** $\rightarrow$ **Instance blocks `{ }`** $\rightarrow$ **Constructor**.
   * **`finally`** runs even when `try`/`catch` hits `return`.

---

## 📚 Section 1: Operators, `++`/`--`, Short-Circuiting & Bitwise

### 🟢 Normal

**P1. What will be the output of the following Java code?**
```java
public class Trace1 {
    public static void main(String[] args) {
        int a = 5;
        int b = a++ + ++a;
        System.out.println(a + " " + b);
    }
}
```
A) `6 11`
B) `7 11`
C) `7 12`
D) `6 12`
> **Answer:** **C**
> **Step-by-Step Dry Run:**
> | Term Evaluated | Action on `a` | Value Returned to `+` | `a` After Step |
> | :--- | :--- | :---: | :---: |
> | `a++` (Post) | Use `5`, then increment `a` | `5` | `6` |
> | `++a` (Pre) | Increment `a` to `7`, then use `7` | `7` | `7` |
> * `b = 5 + 7 = 12`, final `a = 7`.
> * **Output:** `7 12`

---

**P2. What will be printed by the following two `println` statements?**
```java
public class Trace2 {
    public static void main(String[] args) {
        System.out.println(1 + 2 + "3" + 4 + 5);
        System.out.println('a' + 1 + "b");
    }
}
```
A) `339` and `a1b`
B) `3345` and `98b`
C) `12345` and `ab`
D) `3345` and `a1b`
> **Answer:** **B**
> **Step-by-Step Dry Run (Left-to-Right):**
> * **Line 1:** `1 + 2` (`3`) $\rightarrow$ `3 + "3"` (`"33"`, now a `String`!) $\rightarrow$ `"33" + 4` (`"334"`) $\rightarrow$ `"334" + 5` = **`"3345"`**.
> * **Line 2:** `'a'` ASCII is `97`. `97 + 1` = `98` $\rightarrow$ `98 + "b"` = **`"98b"`**.
> * **Output:**
> ```text
> 3345
> 98b
> ```

---

### 🟡 Important & Most-Asked

**P3. Predict the output of the following increment/decrement expression:** *(From Eclipse `Operator/IncrementDecrement.java`)*
```java
public class Trace3 {
    public static void main(String[] args) {
        int p = 7;
        int q = p-- - --p + p++;
        System.out.println(p + " " + q);
    }
}
```
A) `6 7`
B) `5 7`
C) `6 8`
D) `7 6`
> **Answer:** **A**
> **Step-by-Step Dry Run:**
> | Step | Expression Part | Returned Value | `p` After Step |
> | :---: | :--- | :---: | :---: |
> | 1 | `p--` (use old `7`, then `-1`) | `7` | `6` |
> | 2 | `--p` (`-1` to `5`, then use `5`) | `5` | `5` |
> | 3 | `p++` (use old `5`, then `+1`) | `5` | `6` |
> * `q = 7 - 5 + 5 = 7`, final `p = 6`.
> * **Output:** `6 7`

---

**P4. What will be the output of the following code using short-circuit operators?**
```java
public class Trace4 {
    public static void main(String[] args) {
        int x = 5, y = 10;
        boolean b1 = (x > 10) && (++y > 5);
        boolean b2 = (x < 10) || (++x > 10);
        System.out.println(x + " " + y + " " + b1 + " " + b2);
    }
}
```
A) `6 11 false true`
B) `5 11 false true`
C) `5 10 false true`
D) `6 10 false true`
> **Answer:** **C**
> **Flow Breakdown:**
> ```text
> b1: (5 > 10) is FALSE ──▶ && short-circuits! (++y > 5) is SKIPPED -> y stays 10, b1 = false
> b2: (5 < 10) is TRUE  ──▶ || short-circuits! (++x > 10) is SKIPPED -> x stays 5, b2 = true
> ```
> * **Output:** `5 10 false true`

---

### 🔴 Tricky & AI-Exam Traps

**P5. What is the result of compiling and running this expression?** *(From Eclipse `Operator/IncrementDecrement.java`)*
```java
public class Trace5 {
    public static void main(String[] args) {
        int m = 4, n = 2;
        int res = m++ * --n + ++m / n--;
        System.out.println(m + " " + n + " " + res);
    }
}
```
A) Throws `ArithmeticException: / by zero`
B) `6 0 10`
C) `6 1 10`
D) `5 0 8`
> **Answer:** **B**
> **Step-by-Step Dry Run (`*` and `/` execute before `+`):**
> | Step | Sub-expression | Returned Value | `m` | `n` |
> | :---: | :--- | :---: | :---: | :---: |
> | 1 | `m++` (use `4`, then `m=5`) | `4` | `5` | `2` |
> | 2 | `--n` (`n=1`, use `1`) | `1` | `5` | `1` |
> | 3 | `++m` (`m=6`, use `6`) | `6` | `6` | `1` |
> | 4 | `n--` (use `1`, then `n=0`) | `1` | `6` | `0` |
> * Notice `n--` passes **`1`** to `/`, and drops `n` to `0` **afterward**—so NO divide-by-zero occurs!
> * `res = (4 * 1) + (6 / 1) = 4 + 6 = 10`.
> * **Output:** `6 0 10`

---

**P6. What will be the output of the following bitwise and shift operations?**
```java
public class Trace6 {
    public static void main(String[] args) {
        int a = 6, b = 3;
        int c = (a & b) << 1;
        int d = (a ^ b) >> 1;
        System.out.println(c + " " + d);
    }
}
```
A) `4 2`
B) `2 5`
C) `14 2`
D) `4 3`
> **Answer:** **A**
> **Binary Breakdown (`6 = 0110`, `3 = 0011`):**
> * `a & b` (1 only if both bits are 1): `0110 & 0011` = `0010` (`2`) $\rightarrow$ `2 << 1` (left shift 1 = $\times 2$) = **`4`**.
> * `a ^ b` (1 if bits differ): `0110 ^ 0011` = `0101` (`5`) $\rightarrow$ `5 >> 1` (right shift 1 = $/ 2$) = **`2`**.
> * **Output:** `4 2`

---

## 📚 Section 2: Decision-Making (`if-else`, `switch`, Ternary) & Type Casting

### 🟢 Normal

**P7. What will the following `switch` block print?**
```java
public class Trace7 {
    public static void main(String[] args) {
        int n = 2;
        switch (n) {
            case 1: System.out.print("A");
            case 2: System.out.print("B");
            case 3: System.out.print("C"); break;
            default: System.out.print("D");
        }
    }
}
```
A) `B`
B) `BC`
C) `BCD`
D) `ABC`
> **Answer:** **B**
> **Execution Flow:**
> ```text
> n = 2 ─▶ Jumps to case 2 ─▶ Prints "B" (no break!) ─▶ Falls into case 3 ─▶ Prints "C" ─▶ Hits break ─▶ Exits switch
> ```
> * **Output:** `BC`

---

### 🟡 Important & Most-Asked

**P8. Predict the output of the following nested ternary statement:**
```java
public class Trace8 {
    public static void main(String[] args) {
        int a = 5, b = 10, c = 15;
        int res = (a > b) ? (a++ + c) : (b < c ? --c : ++b);
        System.out.println(a + " " + b + " " + c + " " + res);
    }
}
```
A) `6 10 14 14`
B) `5 11 14 14`
C) `5 10 14 14`
D) `5 10 15 15`
> **Answer:** **C**
> **Flow Breakdown:**
> 1. `(a > b)` $\rightarrow$ `5 > 10` is `false` $\rightarrow$ `(a++ + c)` is **skipped**.
> 2. Enters false branch: `(b < c ? --c : ++b)` $\rightarrow$ `10 < 15` is `true` $\rightarrow$ `++b` is **skipped**!
> 3. Executes `--c`: `c` drops to `14`, returns `14` into `res`.
> * **Output:** `5 10 14 14`

---

**P9. What is the output when `default` is placed at the top of a `switch` statement?**
```java
public class Trace9 {
    public static void main(String[] args) {
        int x = 5;
        switch (x) {
            default: System.out.print("Def ");
            case 1: System.out.print("One ");
            case 2: System.out.print("Two");
        }
    }
}
```
A) `Def `
B) `Def One Two`
C) Compile-Time Error (`default must be at the end`)
D) Prints nothing
> **Answer:** **B**
> **Flow Breakdown:**
> * `default` can appear anywhere in a `switch`. Since `x = 5` matches no `case`, Java jumps to `default`, prints `"Def "`, and because there is **no `break`**, falls straight through `case 1` and `case 2`!
> * **Output:** `Def One Two`

---

### 🔴 Tricky & AI-Exam Traps

**P10. What will be printed by this nested `if-else` without curly braces?**
```java
public class Trace10 {
    public static void main(String[] args) {
        int a = 10, b = 20;
        if (a > 15)
            if (b > 15)
                System.out.println("One");
        else
            System.out.println("Two");
    }
}
```
A) `One`
B) `Two`
C) Nothing prints (empty output)
D) Compile-Time Error
> **Answer:** **C**
> **Visual Indentation Trap vs. Real Java Grouping:**
> In Java, an `else` **ALWAYS** belongs to the **nearest unmatched `if`**, regardless of how it is indented!
> ```java
> if (a > 15) {           // 10 > 15 is FALSE -> entire block skipped!
>     if (b > 15)
>         System.out.println("One");
>     else                // This else belongs to (b > 15), NOT (a > 15)!
>         System.out.println("Two");
> }
> ```
> * **Output:** *(Nothing prints)*

---

**P11. What is the output of the following octal literal and narrowing cast code?**
```java
public class Trace11 {
    public static void main(String[] args) {
        byte b = 50;
        int x = 012;
        b = (byte) (b + x * 8);
        System.out.println(b);
    }
}
```
A) `146`
B) `130`
C) `-126`
D) `-110`
> **Answer:** **C**
> **Step-by-Step Dry Run:**
> 1. `012` starts with `0`, so it is **Octal (base 8)**: $(1 \times 8) + 2 = \mathbf{10}$.
> 2. `b + x * 8` = `50 + (10 * 8)` = `50 + 80` = `130`.
> 3. `(byte) 130` wraps past `127`: `128 -> -128`, `129 -> -127`, `130 ->` **`-126`**.
> * **Output:** `-126`

---

## 📚 Section 3: Loops (`for`, `while`, `do-while`, Nested Loops & Digit Logic)

### 🟢 Normal

**P12. What will the following `for` loop print?**
```java
public class Trace12 {
    public static void main(String[] args) {
        for (int i = 1; i <= 6; i++) {
            if (i % 2 == 0) continue;
            if (i == 5) break;
            System.out.print(i + " ");
        }
    }
}
```
A) `1 3 5`
B) `1 3`
C) `1 2 3 4`
D) `2 4`
> **Answer:** **B**
> **Dry-Run Table:**
> | `i` | `i % 2 == 0` | `i == 5` | Action | Output |
> | :---: | :---: | :---: | :--- | :--- |
> | `1` | `false` | `false` | Print `1 ` | `1 ` |
> | `2` | `true` | — | `continue` (skip print, go to `i++`) | `1 ` |
> | `3` | `false` | `false` | Print `3 ` | `1 3 ` |
> | `4` | `true` | — | `continue` (skip print, go to `i++`) | `1 3 ` |
> | `5` | `false` | `true` | `break` (exit loop immediately!) | `1 3 ` |
> * **Output:** `1 3`

---

**P13. Predict the output of this `do-while` loop:**
```java
public class Trace13 {
    public static void main(String[] args) {
        int count = 3;
        do {
            System.out.print(count + " ");
            count -= 2;
        } while (count > 0);
        System.out.print("End:" + count);
    }
}
```
A) `3 1 End:0`
B) `3 1 End:-1`
C) `3 End:1`
D) Infinite loop
> **Answer:** **B**
> **Dry-Run Table:**
> | Pass | Print | `count` after `-= 2` | `count > 0`? |
> | :---: | :--- | :---: | :---: |
> | 1 | `3 ` | `1` | `true` (repeat) |
> | 2 | `1 ` | `-1` | `false` (exit!) |
> * **Output:** `3 1 End:-1`

---

### 🟡 Important & Most-Asked

**P14. What value is printed by this digit-extraction loop?**
```java
public class Trace14 {
    public static void main(String[] args) {
        int n = 4521, res = 0;
        while (n > 0) {
            int d = n % 10;
            if (d % 2 == 0) {
                res = res * 10 + d;
            }
            n /= 10;
        }
        System.out.println(res);
    }
}
```
A) `42`
B) `24`
C) `6`
D) `1254`
> **Answer:** **B**
> **Dry-Run Table:**
> | Iteration | `n` (start) | `d = n % 10` | `d % 2 == 0`? | `res` | `n /= 10` |
> | :---: | :---: | :---: | :---: | :---: | :---: |
> | 1 | `4521` | `1` | `false` | `0` | `452` |
> | 2 | `452` | `2` | `true` | `0 * 10 + 2 = 2` | `45` |
> | 3 | `45` | `5` | `false` | `2` | `4` |
> | 4 | `4` | `4` | `true` | `2 * 10 + 4 = 24` | `0` (stop) |
> * **Output:** `24`

---

**P15. What pattern is printed by the following nested loop?**
```java
public class Trace15 {
    public static void main(String[] args) {
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= i; j++) {
                System.out.print((i * j) + " ");
            }
            System.out.println();
        }
    }
}
```
A)
```text
1
2 2
3 3 3
```
B)
```text
1
1 2
1 2 3
```
C)
```text
1
2 4
3 6 9
```
D)
```text
1 2 3
2 4 6
3 6 9
```
> **Answer:** **C**
> **Dry-Run Table:**
> * `i = 1` $\rightarrow$ `j` runs `1..1` $\rightarrow$ prints `1 `
> * `i = 2` $\rightarrow$ `j` runs `1..2` $\rightarrow$ prints `2 4 `
> * `i = 3` $\rightarrow$ `j` runs `1..3` $\rightarrow$ prints `3 6 9 `
> * **Output:**
> ```text
> 1 
> 2 4 
> 3 6 9 
> ```

---

### 🔴 Tricky & AI-Exam Traps

**P16. What is the output of the following `for` loop with a trailing semicolon?**
```java
public class Trace16 {
    public static void main(String[] args) {
        int i;
        for (i = 0; i < 5; i++);
        {
            System.out.println(i);
        }
    }
}
```
A) `0 1 2 3 4`
B) `4`
C) `5`
D) Compile-Time Error
> **Answer:** **C**
> **Flow Breakdown:**
> * The **semicolon `;`** right after `for (i = 0; i < 5; i++);` acts as an **empty loop body**, so the loop runs `i` from `0` up to `5` (`5 < 5` is `false`) and exits with `i = 5`.
> * Afterward, the standalone `{ System.out.println(i); }` block runs **once** and prints `5`!
> * **Output:** `5`

---

**P17. What does this labeled `continue outer;` nested loop print?**
```java
public class Trace17 {
    public static void main(String[] args) {
        outer:
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= 3; j++) {
                if (j == 2) continue outer;
                System.out.print(i + "" + j + " ");
            }
        }
    }
}
```
A) `11 13 21 23 31 33`
B) `11 21 31`
C) `11`
D) `11 12 21 22 31 32`
> **Answer:** **B**
> **Dry-Run Table:**
> * `i = 1`: `j = 1` prints `11 `; `j = 2` hits `continue outer` $\rightarrow$ **aborts inner loop and jumps straight to `i++` (`i = 2`)**!
> * `i = 2`: `j = 1` prints `21 `; `j = 2` jumps to `i = 3`!
> * `i = 3`: `j = 1` prints `31 `; `j = 2` jumps to `i = 4` (outer ends)!
> * **Output:** `11 21 31`

---

## 📚 Section 4: Arrays (`1D`, `2D`, Aliasing & In-Place Tracing)

### 🟢 Normal

**P18. What will be printed after running this array accumulation loop?**
```java
public class Trace18 {
    public static void main(String[] args) {
        int[] a = {2, 4, 6, 8};
        for (int i = 1; i < a.length; i++) {
            a[i] = a[i] + a[i - 1];
        }
        for (int x : a) {
            System.out.print(x + " ");
        }
    }
}
```
A) `2 4 6 8`
B) `2 6 10 14`
C) `2 6 12 20`
D) `6 10 14 8`
> **Answer:** **C**
> **Dry-Run Table:**
> | `i` | Calculation | Array State |
> | :---: | :--- | :--- |
> | Start | — | `[2, 4, 6, 8]` |
> | `1` | `a[1] = 4 + 2 = 6` | `[2, 6, 6, 8]` |
> | `2` | `a[2] = 6 + 6 = 12` | `[2, 6, 12, 8]` |
> | `3` | `a[3] = 8 + 12 = 20` | `[2, 6, 12, 20]` |
> * **Output:** `2 6 12 20`

---

**P19. What is the output of this 2D array loop?**
```java
public class Trace19 {
    public static void main(String[] args) {
        int[][] m = { {1, 2, 3}, {4, 5, 6}, {7, 8, 9} };
        int sum = 0;
        for (int i = 0; i < m.length; i++) {
            sum += m[i][i];
        }
        System.out.println(sum);
    }
}
```
A) `45`
B) `15`
C) `12`
D) `18`
> **Answer:** **B**
> **Dry-Run:** Adds the main diagonal elements: `m[0][0] (1)` + `m[1][1] (5)` + `m[2][2] (9)` = **`15`**.
> * **Output:** `15`

---

### 🟡 Important & Most-Asked

**P20. What does the following two-pointer swap print?** *(From Eclipse `array/ReverseArray.java`)*
```java
public class Trace20 {
    public static void main(String[] args) {
        int[] arr = {1, 2, 3, 4, 5};
        int i = 0, j = arr.length - 1;
        while (i < j) {
            int t = arr[i];
            arr[i] = arr[j];
            arr[j] = t;
            i++;
            j--;
        }
        System.out.println(arr[1] + " " + arr[3]);
    }
}
```
A) `2 4`
B) `4 2`
C) `5 1`
D) `3 3`
> **Answer:** **B**
> **Dry-Run Table:**
> | Pass | `i` | `j` | Swaps | Array State |
> | :---: | :---: | :---: | :--- | :--- |
> | 1 | `0` | `4` | `arr[0] <-> arr[4]` (`1 <-> 5`) | `[5, 2, 3, 4, 1]` |
> | 2 | `1` | `3` | `arr[1] <-> arr[3]` (`2 <-> 4`) | `[5, 4, 3, 2, 1]` |
> | 3 | `2` | `2` | `2 < 2` false $\rightarrow$ stop | `[5, 4, 3, 2, 1]` |
> * `arr[1] = 4`, `arr[3] = 2`.
> * **Output:** `4 2`

---

### 🔴 Tricky & AI-Exam Traps

**P21. What will `arr[0]` and `arr[1]` print after calling `modify(arr)`?**
```java
public class Trace21 {
    static void modify(int[] a) {
        a[1] = 99;
        a = new int[] {1, 2, 3};
        a[0] = 50;
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30};
        modify(arr);
        System.out.println(arr[0] + " " + arr[1]);
    }
}
```
A) `50 2`
B) `1 2`
C) `10 20`
D) `10 99`
> **Answer:** **D**
> **Memory Visualization:**
> ```text
> Step 1: arr ──▶ [10, 20, 30] (0x1)  <── a receives copy of 0x1
> Step 2: a[1] = 99 mutates 0x1       ──▶ [10, 99, 30]
> Step 3: a = new int[]{1, 2, 3}      ──▶ ONLY local 'a' moves to 0x2! 'arr' STILL points to 0x1!
> ```
> * **Output:** `10 99`

---

## 📚 Section 5: Methods, Pass-by-Value, Overloading, `static` & Recursion

### 🟢 Normal

**P22. What is the output of this primitive Pass-by-Value code?**
```java
public class Trace22 {
    static int change(int x) {
        x = x * 2;
        return x + 5;
    }

    public static void main(String[] args) {
        int a = 10;
        int b = change(a);
        System.out.println(a + " " + b);
    }
}
```
A) `20 25`
B) `10 25`
C) `25 25`
D) `10 15`
> **Answer:** **B**
> **Dry Run:** `a` passes a copy (`10`) into `x`. Changing `x = 20` never modifies `a` (`a` stays `10`). `change(10)` returns `20 + 5 = 25` into `b`.
> * **Output:** `10 25`

---

### 🟡 Important & Most-Asked

**P23. Which overloaded methods are invoked by `show(5)` and `show(5, 6)`?**
```java
public class Trace23 {
    static void show(long x)    { System.out.print("L "); }
    static void show(Integer x) { System.out.print("I "); }
    static void show(int... x)  { System.out.print("V "); }

    public static void main(String[] args) {
        show(5);
        show(5, 6);
    }
}
```
A) `I V`
B) `V V`
C) `L V`
D) Compile-Time Error (ambiguous)
> **Answer:** **C**
> **Resolution Trace:**
> * `show(5)`: Priority is **Exact Match > Widening > Autoboxing > Varargs**. Widening (`int` $\rightarrow$ `long`) beats `Integer` and `int...` $\rightarrow$ prints **`L `**.
> * `show(5, 6)`: Only `int...` accepts 2 arguments $\rightarrow$ prints **`V `**.
> * **Output:** `L V`

---

**P24. What is the output of this `static` vs. instance counter class?**
```java
class Counter {
    static int s = 1;
    int i = 1;
    static { s += 2; }
    Counter() {
        s++;
        i++;
    }
}

public class Trace24 {
    public static void main(String[] args) {
        Counter c1 = new Counter();
        Counter c2 = new Counter();
        System.out.println(Counter.s + " " + c1.i + " " + c2.i);
    }
}
```
A) `5 2 2`
B) `3 2 2`
C) `5 3 3`
D) `7 2 2`
> **Answer:** **A**
> **Dry-Run Table:**
> | Event | `Counter.s` (Shared) | `c1.i` (Own) | `c2.i` (Own) |
> | :--- | :---: | :---: | :---: |
> | Class loads (`static` + block) | `1 + 2 = 3` | — | — |
> | `c1 = new Counter()` | `4` | `2` | — |
> | `c2 = new Counter()` | `5` | `2` | `2` |
> * **Output:** `5 2 2`

---

### 🔴 Tricky & AI-Exam Traps

**P25. What will be printed by this recursive method `fun(3)`?**
```java
public class Trace25 {
    static void fun(int n) {
        if (n == 0) return;
        System.out.print(n + " ");
        fun(n - 1);
        System.out.print(n + " ");
    }

    public static void main(String[] args) {
        fun(3);
    }
}
```
A) `3 2 1`
B) `1 2 3`
C) `3 2 1 1 2 3`
D) `3 2 1 3 2 1`
> **Answer:** **C**
> **Visual Stack Frame Flow:**
> ```text
> fun(3) prints "3 " ──▶ calls fun(2)
>   fun(2) prints "2 " ──▶ calls fun(1)
>     fun(1) prints "1 " ──▶ calls fun(0) [hits return!]
>     fun(1) resumes   ──▶ prints "1 "
>   fun(2) resumes   ──▶ prints "2 "
> fun(3) resumes   ──▶ prints "3 "
> ```
> * **Output:** `3 2 1 1 2 3`

---

## 📚 Section 6: OOP Execution Order, `this()`, `super()`, Overriding & Casting

### 🟢 Normal

**P26. What is the output of this `this()` constructor chaining program?**
```java
public class Box {
    int w;
    Box() {
        this(10);
        System.out.print("A ");
    }
    Box(int w) {
        this.w = w;
        System.out.print("B ");
    }
    public static void main(String[] args) {
        Box b = new Box();
        System.out.print(b.w);
    }
}
```
A) `A B 10`
B) `B A 10`
C) `B A 0`
D) Compile-Time Error
> **Answer:** **B**
> **Execution Sequence:**
> `Box()` $\xrightarrow{\text{this(10)}}$ `Box(10)` sets `w = 10` & prints **`B `** $\rightarrow$ returns to `Box()` & prints **`A `** $\rightarrow$ `main` prints **`10`**.
> * **Output:** `B A 10`

---

### 🟡 Important & Most-Asked

**P27. In what order are the static blocks, instance blocks, and constructors printed?**
```java
class P {
    static { System.out.print("P1 "); }
    { System.out.print("P2 "); }
    P() { System.out.print("P3 "); }
}

public class C extends P {
    static { System.out.print("C1 "); }
    { System.out.print("C2 "); }
    C() { System.out.print("C3 "); }

    public static void main(String[] args) {
        new C();
    }
}
```
A) `P1 P2 P3 C1 C2 C3`
B) `C1 P1 P2 P3 C2 C3`
C) `P1 C1 P2 P3 C2 C3`
D) `P1 C1 C2 C3 P2 P3`
> **Answer:** **C**
> **Execution Flow:**
> 1. Load classes top-down (`static` blocks): **`P1 `** $\rightarrow$ **`C1 `**
> 2. `new C()` runs `super()` (`P` first): Parent `{ }` **`P2 `** $\rightarrow$ Parent `P()` **`P3 `**
> 3. Control returns to `C`: Child `{ }` **`C2 `** $\rightarrow$ Child `C()` **`C3 `**
> * **Output:** `P1 C1 P2 P3 C2 C3`

---

**P28. Predict the output when calling a variable, a `static` method, and an overridden method via an upcasted reference:**
```java
class A {
    int x = 10;
    static void s() { System.out.print("As "); }
    void m() { System.out.print("Am "); }
}

class B extends A {
    int x = 20;
    static void s() { System.out.print("Bs "); }
    @Override
    void m() { System.out.print("Bm "); }
}

public class Trace28 {
    public static void main(String[] args) {
        A obj = new B();
        System.out.print(obj.x + " ");
        obj.s();
        obj.m();
    }
}
```
A) `20 Bs Bm`
B) `10 As Am`
C) `10 As Bm`
D) `20 As Bm`
> **Answer:** **C**
> **Binding Breakdown (`A obj = new B();`):**
> * `obj.x` (Variable) $\rightarrow$ Compile-time bound to reference `A` $\rightarrow$ **`10 `**
> * `obj.s()` (`static` method) $\rightarrow$ Method Hiding (reference `A`) $\rightarrow$ **`As `**
> * `obj.m()` (non-static overridden) $\rightarrow$ Runtime bound to Heap object `B` $\rightarrow$ **`Bm`**
> * **Output:** `10 As Bm`

---

**P29. What will be printed by the `instanceof` checks below?**
```java
class Animal {}
class Dog extends Animal {}
class Cat extends Animal {}

public class Trace29 {
    public static void main(String[] args) {
        Animal a = new Dog();
        if (a instanceof Cat)    System.out.print("Cat ");
        if (a instanceof Dog)    System.out.print("Dog ");
        if (a instanceof Animal) System.out.print("Animal");
    }
}
```
A) `Dog`
B) `Dog Animal`
C) `Cat Dog Animal`
D) `Animal`
> **Answer:** **B**
> **Evaluation:** Heap object is `Dog` (which `IS-A` `Dog` and `IS-A` `Animal`, NOT `Cat`).
> * **Output:** `Dog Animal`

---

### 🔴 Tricky & AI-Exam Traps

**P30. What is the output when a Parent constructor calls a method that is overridden in the Child?**
```java
class Base {
    int val = 5;
    Base() {
        show();
    }
    void show() {
        System.out.print("Base:" + val + " ");
    }
}

public class Sub extends Base {
    int val = 10;
    Sub() {
        show();
    }
    @Override
    void show() {
        System.out.print("Sub:" + val + " ");
    }
    public static void main(String[] args) {
        new Sub();
    }
}
```
A) `Base:5 Sub:10`
B) `Sub:10 Sub:10`
C) `Sub:0 Sub:10`
D) `Base:0 Sub:10`
> **Answer:** **C**
> **Step-by-Step Memory Trace:**
> 1. `new Sub()` allocates Heap memory with `Sub.val = 0`, then enters `Sub()` and calls `super()` (`Base()`).
> 2. `Base` initializes `Base.val = 5`, then calls `show()`.
> 3. Because the actual Heap object is `Sub`, Dynamic Dispatch calls **`Sub.show()`**! At this moment, **`Sub`'s `val = 10` initializer has NOT run yet**—so `Sub.val` is still **`0`**! Prints **`Sub:0 `**.
> 4. `Base()` finishes $\rightarrow$ now `Sub` initializes `Sub.val = 10`!
> 5. `Sub()` body runs `show()` $\rightarrow$ prints **`Sub:10 `**.
> * **Output:** `Sub:0 Sub:10`

---

## 📚 Section 7: `String`, `StringBuilder`, Exceptions, Wrappers, Collections & Java 8

### 🟢 Normal

**P31. What is the output of this `StringBuilder` reference sharing snippet?**
```java
public class Trace31 {
    public static void main(String[] args) {
        StringBuilder sb1 = new StringBuilder("Hi");
        StringBuilder sb2 = sb1;
        sb1.append("!");
        System.out.println(sb1 + " " + sb2 + " " + (sb1 == sb2));
    }
}
```
A) `Hi! Hi false`
B) `Hi! Hi! false`
C) `Hi! Hi! true`
D) `Hi Hi true`
> **Answer:** **C**
> **Dry Run:** `sb1` and `sb2` point to the **same** mutable `StringBuilder` object in Heap. `sb1.append("!")` modifies it in-place to `"Hi!"`.
> * **Output:** `Hi! Hi! true`

---

### 🟡 Important & Most-Asked

**P32. Predict the output of these `String` pool vs. runtime concatenation comparisons:**
```java
public class Trace32 {
    public static void main(String[] args) {
        String s1 = "Java";
        String s2 = "Ja" + "va";
        String s3 = "Ja";
        String s4 = s3 + "va";
        System.out.println((s1 == s2) + " " + (s1 == s4) + " " + s1.equals(s4));
    }
}
```
A) `true true true`
B) `true false true`
C) `false false true`
D) `true false false`
> **Answer:** **B**
> **Memory Breakdown:**
> * `s2 = "Ja" + "va"`: Both are literals, so `javac` folds them into `"Java"` at compile time $\rightarrow$ `s1 == s2` is **`true`** (same SCP object).
> * `s4 = s3 + "va"`: Uses variable `s3` at runtime, creating a **new Heap `String`** $\rightarrow$ `s1 == s4` is **`false`**, while `s1.equals(s4)` is **`true`**.
> * **Output:** `true false true`

---

**P33. What is the exact output of this `try-catch-finally` method?**
```java
public class Trace33 {
    static int calc() {
        try {
            System.out.print("1 ");
            int x = 10 / 0;
            System.out.print("2 ");
            return 100;
        } catch (ArithmeticException e) {
            System.out.print("3 ");
            return 200;
        } finally {
            System.out.print("4 ");
        }
    }

    public static void main(String[] args) {
        System.out.print(calc());
    }
}
```
A) `1 3 200`
B) `1 2 3 4 200`
C) `1 3 4 200`
D) `1 3 200 4`
> **Answer:** **C**
> **Step-by-Step Execution Flow:**
> ```text
> Prints "1 " ──▶ 10/0 throws ArithmeticException ("2 " skipped!)
> ──▶ catch prints "3 " ──▶ return 200 PAUSES so finally can run!
> ──▶ finally prints "4 " ──▶ method returns 200 to main ──▶ prints "200"
> ```
> * **Output:** `1 3 4 200`

---

**P34. What will be printed by the following Collections operations?**
```java
import java.util.*;

public class Trace34 {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("A"); list.add("B"); list.add("A");

        Set<String> set = new HashSet<>(list);

        Map<Integer, String> map = new HashMap<>();
        map.put(1, "X");

        System.out.println(list.size() + " " + set.size() + " " + map.put(1, "Y") + " " + map.get(1));
    }
}
```
A) `3 2 Y Y`
B) `3 2 X Y`
C) `2 2 X Y`
D) `3 3 true Y`
> **Answer:** **B**
> **Dry Run:**
> * `list.size()` = **`3`** (duplicates allowed).
> * `set.size()` = **`2`** (`HashSet` removes duplicate `"A"`).
> * `map.put(1, "Y")` overwrites `"X"` with `"Y"` and **returns the previous value `"X"`**!
> * `map.get(1)` = **`"Y"`**.
> * **Output:** `3 2 X Y`

---

### 🔴 Tricky & AI-Exam Traps

**P35. What is the output of these `Integer` wrapper comparisons?**
```java
public class Trace35 {
    public static void main(String[] args) {
        Integer a = 127, b = 127;
        Integer c = 128, d = 128;
        System.out.println((a == b) + " " + (c == d) + " " + (c + 1 == d + 1));
    }
}
```
A) `true false false`
B) `true false true`
C) `true true true`
D) `false false true`
> **Answer:** **B**
> **Dry Run:**
> * `a == b`: `127` is inside `-128..127` cache $\rightarrow$ **`true`**.
> * `c == d`: `128` is outside cache (two distinct Heap objects) $\rightarrow$ **`false`**.
> * `c + 1 == d + 1`: `+` triggers **auto-unboxing to primitive `int`**, so `129 == 129` compares primitives $\rightarrow$ **`true`**!
> * **Output:** `true false true`

---

**P36. What is the output of this Java 8 Stream pipeline?**
```java
import java.util.*;

public class Trace36 {
    public static void main(String[] args) {
        List<Integer> nums = Arrays.asList(1, 2, 3, 4, 5);
        int sum = nums.stream()
                      .filter(n -> n % 2 != 0)
                      .map(n -> n * 10)
                      .reduce(0, Integer::sum);
        System.out.println(sum);
    }
}
```
A) `60`
B) `90`
C) `150`
D) `9`
> **Answer:** **B**
> **Pipeline Trace:**
> ```text
> [1, 2, 3, 4, 5] ──[filter odd]──▶ [1, 3, 5] ──[map * 10]──▶ [10, 30, 50] ──[reduce sum]──▶ 90
> ```
> * **Output:** `90`

---

## 📚 Section 8 (Bonus): Full-Marks Pseudo-Code Traps (P37–P48)

> **Why Section 8 Matters:** These **12 bonus traces** cover the final subtle edge cases (`while (--i)` vs `while (i--)`, `finally` primitive modification, `List.remove(index)` vs `Object`, `HashSet` without `hashCode`/`equals`, `enum`, `Thread.run()`, interface `default` diamond, and compile-time initialization traps) so nothing can surprise you in the 30-question exam.

### 🟢 Normal & 🟡 Important Exam Traces

**P37. What will be the output of these two `while` loops?**
```java
public class Trace37 {
    public static void main(String[] args) {
        int a = 3, b = 3;
        while (--a > 0) System.out.print(a + " ");
        while (b-- > 0) System.out.print(b + " ");
    }
}
```
A) `2 1 3 2 1`
B) `2 1 2 1 0`
C) `3 2 1 2 1 0`
D) `2 1 0 2 1 0`
> **Answer:** **B**
> **Dry-Run Table:**
> * **Loop 1 (`--a > 0`):** Decrements `a` *before* checking:
>   * `a = 2` (`2 > 0` true) $\rightarrow$ prints `2 `
>   * `a = 1` (`1 > 0` true) $\rightarrow$ prints `1 `
>   * `a = 0` (`0 > 0` false) $\rightarrow$ stops!
> * **Loop 2 (`b-- > 0`):** Checks *old* `b`, then decrements *before* printing:
>   * `3 > 0` true (`b` becomes `2`) $\rightarrow$ prints `2 `
>   * `2 > 0` true (`b` becomes `1`) $\rightarrow$ prints `1 `
>   * `1 > 0` true (`b` becomes `0`) $\rightarrow$ prints `0 `
>   * `0 > 0` false (`b` becomes `-1`) $\rightarrow$ stops!
> * **Output:** `2 1 2 1 0`

---

**P38. What is the output of this `String` method-chaining snippet?**
```java
public class Trace38 {
    public static void main(String[] args) {
        String s = "  java  ";
        s.trim();
        String res = s.trim().toUpperCase().substring(1, 3);
        System.out.println(s.length() + " " + res);
    }
}
```
A) `4 AV`
B) `8 JAV`
C) `8 AV`
D) `4 JAV`
> **Answer:** **C**
> **Step-by-Step Breakdown:**
> 1. `s.trim();` is NOT reassigned, so `s` stays `"  java  "` (2 spaces + 4 letters + 2 spaces = length **`8`**).
> 2. `s.trim()` $\rightarrow$ `"java"` $\rightarrow$ `.toUpperCase()` $\rightarrow$ `"JAVA"` $\rightarrow$ `.substring(1, 3)` (indices `1` and `2`, excluding `3`) $\rightarrow$ **`"AV"`**.
> * **Output:** `8 AV`

---

**P39. Predict the output of calling `super.show()` inside an overridden method:**
```java
class P {
    int x = 10;
    void show() {
        System.out.print("P:" + x + " ");
    }
}

public class C extends P {
    int x = 20;

    @Override
    void show() {
        super.show();
        System.out.print("C:" + x + ":" + super.x);
    }

    public static void main(String[] args) {
        P obj = new C();
        obj.show();
    }
}
```
A) `P:20 C:20:10`
B) `P:10 C:20:10`
C) `P:10 C:10:10`
D) Compile-Time Error
> **Answer:** **B**
> **Execution Flow:**
> 1. `obj.show()` resolves at runtime to `C.show()`.
> 2. `super.show()` runs `P.show()` (inside `P`, `x` is `10`) $\rightarrow$ prints **`P:10 `**.
> 3. Next line prints `C`'s `x` (`20`) and `super.x` (`10`) $\rightarrow$ **`C:20:10`**.
> * **Output:** `P:10 C:20:10`

---

**P40. What does this 2D jagged array `for-each` loop print?**
```java
public class Trace40 {
    public static void main(String[] args) {
        int[][] arr = { {1, 2}, {3, 4, 5} };
        int total = 0;
        for (int[] row : arr) {
            total += row.length;
        }
        System.out.println(total + " " + arr[1][2]);
    }
}
```
A) `4 5`
B) `5 5`
C) `5 4`
D) Throws `ArrayIndexOutOfBoundsException`
> **Answer:** **B**
> **Dry Run:**
> * Row `0` (`{1, 2}`) has length `2`; Row `1` (`{3, 4, 5}`) has length `3` $\rightarrow$ `total = 2 + 3 = 5`.
> * `arr[1][2]` = Row `1`, Index `2` = **`5`**.
> * **Output:** `5 5`

---

**P41. What is the output of this `enum` constructor and `ordinal()` snippet?**
```java
enum Level {
    LOW(10), MED(20), HIGH(30);
    int val;
    Level(int val) { this.val = val; }
}

public class Trace41 {
    public static void main(String[] args) {
        Level l = Level.MED;
        System.out.println(l.val + " " + l.ordinal());
    }
}
```
A) `20 2`
B) `20 1`
C) `10 1`
D) Compile-Time Error (`enum constructor must be private`)
> **Answer:** **B**
> **Dry Run:**
> * Inside an `enum`, constructors without an access keyword are **implicitly `private`** (so it compiles cleanly!).
> * `Level.MED.val` = **`20`**, and `ordinal()` is 0-based (`LOW=0, MED=1, HIGH=2`) $\rightarrow$ **`1`**.
> * **Output:** `20 1`

---

**P42. What will this Java 8 Interface `default` method resolution print?**
```java
interface X {
    default void greet() { System.out.print("X "); }
}
interface Y {
    default void greet() { System.out.print("Y "); }
}

public class Trace42 implements X, Y {
    @Override
    public void greet() {
        X.super.greet();
        System.out.print("Z");
    }

    public static void main(String[] args) {
        new Trace42().greet();
    }
}
```
A) `X Y Z`
B) `Y Z`
C) `X Z`
D) Compile-Time Error
> **Answer:** **C**
> **Flow:** `Trace42` resolves the diamond conflict by overriding `greet()` and explicitly calling `X.super.greet()` (`"X "`), then printing `"Z"`.
> * **Output:** `X Z`

---

### 🔴 Tricky & AI-Exam Traps

**P43. What does this `try-finally` method return when `finally` modifies the primitive return variable?**
```java
public class Trace43 {
    static int getValue() {
        int x = 10;
        try {
            return x;
        } finally {
            x = 50;
        }
    }

    public static void main(String[] args) {
        System.out.println(getValue());
    }
}
```
A) `50`
B) `10`
C) `0`
D) Compile-Time Error
> **Answer:** **B**
> **Why `10` and NOT `50`?**
> 1. `return x;` inside `try` evaluates `x` (`10`) and **locks in `10`** as the pending return value.
> 2. `finally` runs `x = 50;`, which updates the local variable `x`—**NOT** the already-captured return value `10`!
> 3. Since `finally` itself has no `return` statement, the method returns **`10`**.
> * **Output:** `10`

---

**P44. What is the output of calling `list.remove(1)` on an `ArrayList<Integer>`?** *(From Eclipse `list11/ListEx.java` concept)*
```java
import java.util.*;

public class Trace44 {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>();
        list.add(20);
        list.add(10);
        list.add(1);
        list.remove(1);
        System.out.println(list);
    }
}
```
A) `[20, 10]`
B) `[20, 1]`
C) `[10, 1]`
D) Throws `IndexOutOfBoundsException`
> **Answer:** **B**
> **Why?** `List` has two overloaded `remove` methods: `remove(int index)` and `remove(Object o)`. Passing primitive `1` matches **`remove(int index)`**, removing the element at **index `1` (`10`)**—NOT the value `1`! *(To remove the number `1`, you must pass `Integer.valueOf(1)`.)*
> * **Output:** `[20, 1]`

---

**P45. What is the `size()` of a `HashSet` storing custom objects WITHOUT overridden `equals()` and `hashCode()`?**
```java
import java.util.*;

class Stu {
    int id;
    Stu(int id) { this.id = id; }
}

public class Trace45 {
    public static void main(String[] args) {
        Set<Stu> set = new HashSet<>();
        set.add(new Stu(1));
        set.add(new Stu(1));
        System.out.println(set.size());
    }
}
```
A) `1`
B) `2`
C) `0`
D) Compile-Time Error
> **Answer:** **B**
> **Memory Breakdown:** Because `Stu` does NOT override `hashCode()` and `equals()`, `HashSet` falls back to `Object`'s reference equality. Two `new Stu(1)` objects have different memory addresses, so `HashSet` treats them as distinct and adds **both**!
> * **Output:** `2`

---

**P46. What will `Thread.currentThread().getName()` print here?**
```java
class MyTask implements Runnable {
    @Override
    public void run() {
        System.out.print(Thread.currentThread().getName() + " ");
    }
}

public class Trace46 {
    public static void main(String[] args) {
        Thread t = new Thread(new MyTask(), "Worker");
        t.run();
        System.out.print("End");
    }
}
```
A) `Worker End`
B) `End Worker`
C) `main End`
D) Compile-Time Error
> **Answer:** **C**
> **Trap:** Calling **`t.run()`** instead of **`t.start()`** does **NOT** launch the `"Worker"` thread! It executes `run()` synchronously like a normal method on the **`main`** thread.
> * **Output:** `main End`

---

**P47. What is the output of this Blank `final` variable program?**
```java
public class Trace47 {
    final int x;

    Trace47() {
        x = 10;
    }

    Trace47(int val) {
        x = val;
    }

    public static void main(String[] args) {
        Trace47 t1 = new Trace47();
        Trace47 t2 = new Trace47(25);
        System.out.println(t1.x + " " + t2.x);
    }
}
```
A) Compile-Time Error (`x might already have been assigned`)
B) `10 25`
C) `0 25`
D) `10 10`
> **Answer:** **B**
> **Explanation:** A blank `final` instance variable can be initialized **once per object** inside every constructor. Since `t1` runs `Trace47()` (`10`) and `t2` runs `Trace47(25)` (`25`), each object initializes its own `x` cleanly.
> * **Output:** `10 25`

---

**P48. What happens when compiling and running this code?**
```java
public class Trace48 {
    public static void main(String[] args) {
        int x;
        if (10 > 20) {
            x = 5;
        }
        System.out.println(x);
    }
}
```
A) Prints `0`
B) Prints `5`
C) Compile-Time Error (`variable x might not have been initialized`)
D) Runtime Error
> **Answer:** **C**
> **Explanation:** The compiler does **not** evaluate runtime `if` conditions (even `10 > 20`) to verify local variable initialization. Since `x` is initialized only inside the `if` branch (with no `else`), `javac` rejects `System.out.println(x)` with a **Compile-Time Error**.

# 💻 Core Java Exam Prep — Coding Question Mastery Bank (2 Number + 3 Array Ready)

> **Exam Strategy:**
> Your coding round has **2 Number Programming** + **3 Array** questions. Almost every exam question is a direct variation of the **24 core patterns** below.
> For every question, you get: **Problem Statement**, **Core Logic**, **Visual Dry-Run Table**, **Bug-Free Java Code** (connecting & fixing your Eclipse `Programming/`, `looping/`, and `array/` files), and **Edge Cases**.

---

## ⚡ 5-Minute Coding Toolkit (Memorize These Templates!)

### 1. Number Programming Core Template
```java
int original = n; // ALWAYS save 'n' before modifying it inside a while loop!
int rev = 0, sum = 0, count = 0;

while (n > 0) {
    int digit = n % 10;       // 1. Extract last digit
    // Use 'digit' here (sum += digit, rev = rev * 10 + digit, count++, etc.)
    n /= 10;                  // 2. Remove last digit
}
```

### 2. Array Programming Core Templates
* **Two-Pointer (Reverse / Palindrome Array):** `int i = 0, j = arr.length - 1; while (i < j) { swap(arr, i, j); i++; j--; }`
* **Running Max/Min:** Start with `int max = Integer.MIN_VALUE;` (or `arr[0]`), never `0` (fails on negative arrays!).
* **3-Step Rotation by `k` (Right):** `reverse(0, n-1)` $\rightarrow$ `reverse(0, k-1)` $\rightarrow$ `reverse(k, n-1)`.

---

# 🔢 PART A: Number Programming Mastery (12 Programs)

---

### 🟢 Normal / Foundational

#### N1. Check Prime Number & Print Primes in Range *(Eclipse: `looping/Prime.java`)*
* **Problem:** Check if a given integer `n` is Prime, and print all prime numbers between `start` and `end`.
* **Sample:** `start = 1, end = 20` $\rightarrow$ `2 3 5 7 11 13 17 19`
* **Core Logic:** Numbers `< 2` (`0`, `1`, negatives) are NOT prime. Loop `i` from `2` up to `Math.sqrt(n)` (or `i * i <= n`)—if `n % i == 0`, return `false`.

```java
package looping;

public class Prime {

	public static boolean isPrime(int n) {
		if (n < 2) {
			return false; // 0, 1, and negatives are not prime
		}
		for (int i = 2; i * i <= n; i++) {
			if (n % i == 0) {
				return false;
			}
		}
		return true;
	}

	public static void printPrimesInRange(int start, int end) {
		for (int n = start; n <= end; n++) {
			if (isPrime(n)) {
				System.out.print(n + " ");
			}
		}
	}

	public static void main(String[] args) {
		printPrimesInRange(1, 20);
	}
}
```
> **Dry Run (`n = 11`):** `i` checks `2, 3` ($3^2 = 9 \le 11$; $4^2 = 16 > 11$ stops). Neither `11 % 2` nor `11 % 3` is `0` $\rightarrow$ **`true`**.
> **Edge Cases:** `n <= 1` $\rightarrow$ `false`; `n = 2` $\rightarrow$ loop `2 * 2 <= 2` doesn't run, returns `true`.

---

#### N2. Reverse a Number & Palindrome Check *(Fixes Eclipse `Programming/Palindrome.java`)*
* **Problem:** Reverse digits of `n` and check whether `n` reads the same backward and forward.
* **Sample:** `n = 121` $\rightarrow$ `Reverse = 121`, `Palindrome = true` | `n = 145` $\rightarrow$ `Reverse = 541`, `Palindrome = false`
* **Bug Fixed from Eclipse:** Your original `Palindrome.java` checked `return rev == n;` after the loop, when `n` had already become `0`! Always save `int original = n;`.

```java
package Programming;

public class Palindrome {

	public static int reverse(int n) {
		int rev = 0;
		while (n > 0) {
			int digit = n % 10;
			rev = rev * 10 + digit;
			n /= 10;
		}
		return rev;
	}

	public static boolean isPalindrome(int n) {
		if (n < 0) return false; // Negative numbers are not palindromes
		return n == reverse(n);
	}

	public static void main(String[] args) {
		System.out.println("Reverse of 145: " + reverse(145));
		System.out.println("Is 121 Palindrome? " + isPalindrome(121));
	}
}
```
> **Dry Run (`n = 121`):**
> | Pass | `n` | `digit = n % 10` | `rev = rev * 10 + digit` | `n /= 10` |
> | :---: | :---: | :---: | :---: | :---: |
> | 1 | `121` | `1` | `1` | `12` |
> | 2 | `12` | `2` | `12` | `1` |
> | 3 | `1` | `1` | `121` | `0` |
> `121 == 121` $\rightarrow$ **`true`**.

---

#### N3. Factorial & Fibonacci Series *(Eclipse: `looping/Factorial.java` & `Fibonacci.java`)*
* **Problem:** Compute `n!` and print the first `n` Fibonacci terms (`0 1 1 2 3 5 8 ...`).

```java
package looping;

public class FactorialAndFibonacci {

	public static long factorial(int n) {
		long fact = 1;
		for (int i = 2; i <= n; i++) {
			fact *= i;
		}
		return fact; // Returns 1 cleanly for n = 0 or 1
	}

	public static void printFibonacci(int terms) {
		int a = 0, b = 1;
		for (int i = 1; i <= terms; i++) {
			System.out.print(a + " ");
			int next = a + b;
			a = b;
			b = next;
		}
	}

	public static void main(String[] args) {
		System.out.println("5! = " + factorial(5)); // 120
		System.out.print("Fibonacci(7): ");
		printFibonacci(7);                          // 0 1 1 2 3 5 8
	}
}
```
> **Edge Case:** Use `long` for factorial because `13!` (`6,227,020,800`) already overflows `int`!

---

#### N4. Neon Number *(Fixes Eclipse `Programming/NeonNumber.java`)*
* **Problem:** A number `n` is a **Neon Number** if the **sum of digits of its square ($n^2$)** equals `n`.
* **Sample:** `n = 9` $\rightarrow$ $9^2 = 81$ $\rightarrow$ $8 + 1 = 9$ $\rightarrow$ **Neon Number!**
* **Bug Fixed from Eclipse:** Your original `NeonNumber.java` wrote `num /= 10;` instead of `sqr /= 10;` inside `while (sqr > 0)`, causing an infinite loop!

```java
package Programming;

public class NeonNumber {

	public static boolean isNeon(int num) {
		int sqr = num * num;
		int sum = 0;
		while (sqr > 0) {
			sum += sqr % 10;
			sqr /= 10; // Must divide 'sqr', NOT 'num'!
		}
		return sum == num;
	}

	public static void main(String[] args) {
		System.out.println("Is 9 Neon? " + isNeon(9));   // true
		System.out.println("Is 12 Neon? " + isNeon(12)); // false (144 -> 1+4+4 = 9 != 12)
	}
}
```

---

### 🟡 Important & Most-Asked

#### N5. Armstrong Number *(Eclipse: `Programming/ArmstrongNumber.java`)*
* **Problem:** A number is an **Armstrong Number** if the sum of each digit raised to the **total number of digits** equals the original number.
* **Sample:** `153` ($1^3 + 5^3 + 3^3 = 1 + 125 + 27 = 153$) | `9474` ($9^4 + 4^4 + 7^4 + 4^4 = 9474$)

```java
package Programming;

public class ArmstrongNumber {

	public static int countDigits(int num) {
		if (num == 0) return 1;
		int count = 0;
		while (num > 0) {
			count++;
			num /= 10;
		}
		return count;
	}

	public static int power(int base, int exp) {
		int res = 1;
		for (int i = 1; i <= exp; i++) {
			res *= base;
		}
		return res;
	}

	public static boolean isArmstrong(int n) {
		if (n < 0) return false;
		int original = n;
		int digits = countDigits(n);
		int sum = 0;

		while (n > 0) {
			int digit = n % 10;
			sum += power(digit, digits);
			n /= 10;
		}
		return sum == original;
	}

	public static void main(String[] args) {
		System.out.println("153  : " + isArmstrong(153));  // true
		System.out.println("9474 : " + isArmstrong(9474)); // true
		System.out.println("123  : " + isArmstrong(123));  // false
	}
}
```
> **Dry Run (`n = 153`, `digits = 3`):**
> `3^3 (27)` + `5^3 (125)` + `1^3 (1)` = `153 == 153` $\rightarrow$ **`true`**.

---

#### N6. Strong Number (Krishnamurthy Number) *(Eclipse: `Programming/StrongNumber.java`)*
* **Problem:** A number where the **sum of factorials of its digits** equals the original number.
* **Sample:** `145` $\rightarrow$ $1! + 4! + 5! = 1 + 24 + 120 = 145$ $\rightarrow$ **Strong Number!**

```java
package Programming;

public class StrongNumber {

	public static int fact(int n) {
		int f = 1;
		for (int i = 2; i <= n; i++) {
			f *= i;
		}
		return f;
	}

	public static boolean isStrong(int n) {
		if (n <= 0) return false;
		int original = n, sum = 0;
		while (n > 0) {
			int digit = n % 10;
			sum += fact(digit);
			n /= 10;
		}
		return sum == original;
	}

	public static void main(String[] args) {
		System.out.println("Is 145 Strong? " + isStrong(145)); // true
		System.out.println("Is 123 Strong? " + isStrong(123)); // false
	}
}
```

---

#### N7. Perfect Number & GCD / LCM (Euclidean Algorithm) *(Top Exam Classics)*
* **Problem 1 (Perfect):** Sum of proper divisors (excluding `n` itself) equals `n` (e.g., `6` = `1 + 2 + 3`, `28` = `1 + 2 + 4 + 7 + 14`).
* **Problem 2 (GCD & LCM):** Find HCF/GCD and LCM of two numbers `a` and `b`.
  * **Formula:** $\text{LCM}(a, b) = \frac{a \times b}{\text{GCD}(a, b)}$

```java
package Programming;

public class PerfectAndGcd {

	public static boolean isPerfect(int n) {
		if (n <= 1) return false;
		int sum = 1; // 1 is always a proper divisor for n > 1
		for (int i = 2; i * i <= n; i++) {
			if (n % i == 0) {
				sum += i;
				if (i != n / i) { // Add pair divisor (avoid double-counting square root)
					sum += n / i;
				}
			}
		}
		return sum == n;
	}

	public static int gcd(int a, int b) {
		while (b != 0) {
			int temp = b;
			b = a % b;
			a = temp;
		}
		return a;
	}

	public static int lcm(int a, int b) {
		return (a / gcd(a, b)) * b; // Divide first to avoid overflow
	}

	public static void main(String[] args) {
		System.out.println("Is 28 Perfect? " + isPerfect(28)); // true
		System.out.println("GCD(12, 18) = " + gcd(12, 18));    // 6
		System.out.println("LCM(12, 18) = " + lcm(12, 18));    // 36
	}
}
```
> **Dry Run `gcd(12, 18)`:** `(12, 18)` $\rightarrow$ `(18, 12)` $\rightarrow$ `(12, 6)` $\rightarrow$ `(6, 0)` $\rightarrow$ returns **`6`**.

---

#### N8. Xylem vs. Phloem Number *(Eclipse: `Programming/Xylem.java`)*
* **Problem:** A number is **Xylem** if **(Sum of First & Last digits) == (Sum of all Middle digits)**; otherwise it is **Phloem**.
* **Sample:** `21021` $\rightarrow$ Extreme: $2 + 1 = 3$; Middle: $1 + 0 + 2 = 3$ $\rightarrow$ **Xylem!**

```java
package Programming;

public class Xylem {

	public static boolean isXylem(int n) {
		int lastDigit = n % 10;
		n /= 10;

		int middleSum = 0;
		while (n >= 10) { // Stops when only the FIRST digit remains!
			middleSum += n % 10;
			n /= 10;
		}
		int firstDigit = n;
		int extremeSum = firstDigit + lastDigit;

		return extremeSum == middleSum;
	}

	public static void main(String[] args) {
		System.out.println("21021 is Xylem? " + isXylem(21021)); // true
		System.out.println("1234  is Xylem? " + isXylem(1234));  // false (1+4=5 != 2+3=5 -> wait: 5==5 is true! 1235 -> 6!=5 false)
	}
}
```
> **Why `while (n >= 10)` is so clean:** You don't even need a separate digit-counting loop! Taking `n % 10` first strips the last digit, `while (n >= 10)` sums every middle digit, and whatever single digit remains in `n` is automatically `firstDigit`!

---

### 🔴 Tricky & Class/AI Favorites

#### N9. Disarium Number *(Eclipse: `Programming/disarium.java`)*
* **Problem:** Sum of its digits powered with their respective **1-based position from left** equals the number itself.
* **Sample:** `175` $\rightarrow$ $1^1 + 7^2 + 5^3 = 1 + 49 + 125 = 175$ $\rightarrow$ **Disarium!**

```java
package Programming;

public class DisariumNumber {

	public static boolean isDisarium(int num) {
		int temp = num, pos = 0;
		while (temp > 0) {
			pos++;
			temp /= 10;
		}

		int sum = 0;
		temp = num;
		while (temp > 0) {
			int digit = temp % 10;
			sum += (int) Math.pow(digit, pos); // Rightmost digit has highest position!
			pos--;
			temp /= 10;
		}
		return sum == num;
	}

	public static void main(String[] args) {
		System.out.println("175 Disarium? " + isDisarium(175)); // true
		System.out.println("135 Disarium? " + isDisarium(135)); // true (1^1 + 3^2 + 5^3 = 1+9+125)
	}
}
```

---

#### N10. Automorphic Number *(Eclipse: `Programming/automrophic_sqaure_number.java`)*
* **Problem:** A number whose **square ends with the number itself**.
* **Sample:** `25` ($25^2 = 6\mathbf{25}$) | `76` ($76^2 = 57\mathbf{76}$) | `90625` ($90625^2 = 82128\mathbf{90625}$)

```java
package Programming;

public class AutomorphicNumber {

	public static boolean isAutomorphic(int num) {
		if (num < 0) return false;
		long sqr = (long) num * num; // 'long' prevents int overflow for large inputs like 90625!
		int temp = num;

		// Compare digit by digit from the right! (Simpler & overflow-safe than Math.pow)
		while (temp > 0) {
			if (temp % 10 != sqr % 10) {
				return false;
			}
			temp /= 10;
			sqr /= 10;
		}
		return true;
	}

	public static void main(String[] args) {
		System.out.println("25    : " + isAutomorphic(25));    // true
		System.out.println("90625 : " + isAutomorphic(90625)); // true
		System.out.println("7     : " + isAutomorphic(7));     // false (49 ends in 9)
	}
}
```

---

#### N11. Happy Number *(Eclipse: `Programming/HappyNumber.java`)*
* **Problem:** Replace a number by the sum of the squares of its digits repeatedly. If it reaches **`1`**, it is a **Happy Number**; if it loops endlessly (hits **`4`**), it is a **Sad Number**.
* **Sample:** `19` $\rightarrow$ $1^2 + 9^2 = 82$ $\rightarrow$ $8^2 + 2^2 = 68$ $\rightarrow$ $6^2 + 8^2 = 100$ $\rightarrow$ $1^2 + 0 + 0 = \mathbf{1}$ $\rightarrow$ **Happy!**

```java
package Programming;

public class HappyNumber {

	public static boolean isHappy(int num) {
		if (num <= 0) return false;
		while (num != 1 && num != 4) { // Every non-happy positive integer enters the cycle containing 4!
			int sum = 0;
			while (num > 0) {
				int digit = num % 10;
				sum += digit * digit;
				num /= 10;
			}
			num = sum;
		}
		return num == 1;
	}

	public static void main(String[] args) {
		System.out.println("19 Happy? " + isHappy(19)); // true
		System.out.println("20 Happy? " + isHappy(20)); // false
	}
}
```

---

#### N12. Spy Number *(Bonus Exam Classic)*
* **Problem:** Sum of digits equals Product of digits (e.g., `1124`: $1+1+2+4 = 8$ and $1 \times 1 \times 2 \times 4 = 8$).

```java
package Programming;

public class SpyNumber {
	public static boolean isSpy(int n) {
		int sum = 0, prod = 1;
		while (n > 0) {
			int d = n % 10;
			sum += d;
			prod *= d;
			n /= 10;
		}
		return sum == prod;
	}

	public static void main(String[] args) {
		System.out.println("1124 Spy? " + isSpy(1124)); // true
	}
}
```

---
---

# 📊 PART B: Array Programming Mastery (12 Programs)

---

### 🟢 Normal / Foundational

#### A1. Min, Max & Even/Odd Indexed Sums *(Eclipse: `array/sum.java` & `AllInOne.java`)*
* **Problem:** Find the minimum, maximum, sum of even-indexed elements, and sum of odd-indexed elements in an array.

```java
package array;

public class ArrayBasics {

	public static void analyze(int[] arr) {
		if (arr.length == 0) return;
		int min = arr[0], max = arr[0];
		int evenIdxSum = 0, oddIdxSum = 0;

		for (int i = 0; i < arr.length; i++) {
			if (arr[i] < min) min = arr[i];
			if (arr[i] > max) max = arr[i];
			if (i % 2 == 0) evenIdxSum += arr[i];
			else oddIdxSum += arr[i];
		}

		System.out.println("Min: " + min + " | Max: " + max);
		System.out.println("Even-Index Sum: " + evenIdxSum + " | Odd-Index Sum: " + oddIdxSum);
	}

	public static void main(String[] args) {
		int[] arr = { 5, 3, 10, 12, 1, 5 };
		analyze(arr);
	}
}
```
* **Output:**
```text
Min: 1 | Max: 12
Even-Index Sum: 16 | Odd-Index Sum: 20
```

---

#### A2. Linear Search (Find Index of Target Element) *(Eclipse: `array/AllInOne.java`)*
* **Problem:** Return the first index where `target` appears in `arr`, or `-1` if not found.

```java
package array;

public class LinearSearch {

	public static int findIndex(int[] arr, int target) {
		for (int i = 0; i < arr.length; i++) {
			if (arr[i] == target) {
				return i;
			}
		}
		return -1;
	}

	public static void main(String[] args) {
		int[] arr = { 10, 25, 30, 45, 50 };
		System.out.println("Index of 30: " + findIndex(arr, 30)); // 2
		System.out.println("Index of 99: " + findIndex(arr, 99)); // -1
	}
}
```

---

#### A3. Reverse Array In-Place & Half-Reverse *(Eclipse: `array/ReverseArray.java` & `AllInOne.java`)*
* **Problem:** Reverse an entire array in-place ($O(1)$ extra space), and also reverse only the first half of an array.

```java
package array;

import java.util.Arrays;

public class ReverseVariations {

	public static void reverseRange(int[] arr, int start, int end) {
		while (start < end) {
			int temp = arr[start];
			arr[start] = arr[end];
			arr[end] = temp;
			start++;
			end--;
		}
	}

	public static void main(String[] args) {
		int[] a1 = { 1, 2, 3, 4, 5, 6 };
		reverseRange(a1, 0, a1.length - 1);
		System.out.println("Full Reverse      : " + Arrays.toString(a1)); // [6, 5, 4, 3, 2, 1]

		int[] a2 = { 1, 2, 3, 4, 5, 6 };
		reverseRange(a2, 0, (a2.length / 2) - 1);
		System.out.println("First-Half Reverse: " + Arrays.toString(a2)); // [3, 2, 1, 4, 5, 6]
	}
}
```

---

#### A4. Replace Every Element with Sum of Its Digits *(Eclipse: `array/AllInOne.java`)*
* **Problem:** Replace each number in the array with the sum of its digits.
* **Sample:** `{ 12, 45, 9, 108 }` $\rightarrow$ `{ 3, 9, 9, 9 }`

```java
package array;

import java.util.Arrays;

public class ReplaceSumOfDigits {

	public static void replaceWithDigitSum(int[] arr) {
		for (int i = 0; i < arr.length; i++) {
			int n = Math.abs(arr[i]);
			int sum = 0;
			while (n > 0) {
				sum += n % 10;
				n /= 10;
			}
			arr[i] = sum;
		}
	}

	public static void main(String[] args) {
		int[] arr = { 12, 45, 9, 108 };
		replaceWithDigitSum(arr);
		System.out.println(Arrays.toString(arr)); // [3, 9, 9, 9]
	}
}
```

---

### 🟡 Important & Most-Asked

#### A5. Second Largest Element in Array (Single Pass, Handles Duplicates!) *(Top Exam Question)*
* **Problem:** Find the **second largest distinct** element in an array **without sorting**.
* **Sample:** `{ 10, 20, 20, 5, 15 }` $\rightarrow$ Largest = `20`, Second Largest = `15`!
* **Core Logic:** Keep `max` and `secondMax` at `Integer.MIN_VALUE`. When `num > max`, demote `max` to `secondMax` and update `max = num`. When `num > secondMax && num != max`, update `secondMax = num`.

```java
package array;

public class SecondLargest {

	public static int findSecondLargest(int[] arr) {
		if (arr.length < 2) return -1;

		int max = Integer.MIN_VALUE;
		int secondMax = Integer.MIN_VALUE;

		for (int num : arr) {
			if (num > max) {
				secondMax = max;
				max = num;
			} else if (num > secondMax && num != max) { // 'num != max' handles duplicate max values!
				secondMax = num;
			}
		}
		return (secondMax == Integer.MIN_VALUE) ? -1 : secondMax;
	}

	public static void main(String[] args) {
		int[] arr = { 10, 20, 20, 5, 15 };
		System.out.println("Second Largest: " + findSecondLargest(arr)); // 15
	}
}
```
> **Dry Run (`{10, 20, 20, 5, 15}`):**
> | `num` | Condition | `max` | `secondMax` |
> | :---: | :--- | :---: | :---: |
> | `10` | `10 > MIN` | `10` | `MIN` |
> | `20` | `20 > 10` | `20` | `10` |
> | `20` | `20 != 20` false (skipped!) | `20` | `10` |
> | `5` | `5 > 10` false | `20` | `10` |
> | `15` | `15 > 10 && 15 != 20` | `20` | **`15`** |

---

#### A6. Move All Zeros to End (Preserving Order) *(Top Exam Question)*
* **Problem:** Move all `0`s in an array to the right end while keeping the relative order of non-zero elements unchanged.
* **Sample:** `{ 0, 1, 0, 3, 12 }` $\rightarrow$ `{ 1, 3, 12, 0, 0 }`

```java
package array;

import java.util.Arrays;

public class MoveZeros {

	public static void moveZerosToEnd(int[] arr) {
		int pos = 0; // Next index to place a non-zero element

		for (int i = 0; i < arr.length; i++) {
			if (arr[i] != 0) {
				int temp = arr[pos];
				arr[pos] = arr[i];
				arr[i] = temp;
				pos++;
			}
		}
	}

	public static void main(String[] args) {
		int[] arr = { 0, 1, 0, 3, 12 };
		moveZerosToEnd(arr);
		System.out.println(Arrays.toString(arr)); // [1, 3, 12, 0, 0]
	}
}
```
> **Dry Run:** `pos` tracks the left boundary:
> `i=0` (`0`) skip | `i=1` (`1`) swap `0<->1` (`pos=1`) | `i=2` (`0`) skip | `i=3` (`3`) swap `1<->3` (`pos=2`) | `i=4` (`12`) swap `2<->4` (`pos=3`) $\rightarrow$ `[1, 3, 12, 0, 0]`.

---

#### A7. Rotate Array Right by `k` Positions *(Eclipse: `array/AllInOne.java`)*
* **Problem:** Rotate elements to the right by `k` steps in-place ($O(1)$ space).
* **Sample:** `{ 1, 2, 3, 4, 5 }`, `k = 2` $\rightarrow$ `{ 4, 5, 1, 2, 3 }`
* **3-Step Reversal Visual:**
  ```text
  Original      : [1, 2, 3, 4, 5]
  1. Reverse All: [5, 4, 3, 2, 1]
  2. Rev 0..k-1 : [4, 5, 3, 2, 1]
  3. Rev k..n-1 : [4, 5, 1, 2, 3]  <-- Done!
  ```

```java
package array;

import java.util.Arrays;

public class RotateArray {

	public static void reverse(int[] arr, int start, int end) {
		while (start < end) {
			int temp = arr[start];
			arr[start] = arr[end];
			arr[end] = temp;
			start++;
			end--;
		}
	}

	public static void rotateRight(int[] arr, int k) {
		int n = arr.length;
		if (n == 0) return;
		k = k % n;          // Handle k >= n
		if (k < 0) k += n;  // Handle negative k
		if (k == 0) return;

		reverse(arr, 0, n - 1);
		reverse(arr, 0, k - 1);
		reverse(arr, k, n - 1);
	}

	public static void main(String[] args) {
		int[] arr = { 1, 2, 3, 4, 5 };
		rotateRight(arr, 2);
		System.out.println(Arrays.toString(arr)); // [4, 5, 1, 2, 3]
	}
}
```
*(Tip: To rotate **LEFT** by `k` steps instead, replace `k = k % n` with `k = n - (k % n)` and run the exact same 3 reverses!)*

---

#### A8. Frequency of Each Element & Remove Duplicates *(Top Exam Question)*
* **Problem:** Count how many times each element appears in an array, and also print unique elements.

```java
package array;

import java.util.LinkedHashMap;
import java.util.Map;

public class FrequencyAndDuplicates {

	public static void printFrequency(int[] arr) {
		// LinkedHashMap preserves original array order
		Map<Integer, Integer> freq = new LinkedHashMap<>();

		for (int num : arr) {
			freq.put(num, freq.getOrDefault(num, 0) + 1);
		}

		System.out.println("Frequencies:");
		for (Map.Entry<Integer, Integer> entry : freq.entrySet()) {
			System.out.println(entry.getKey() + " -> " + entry.getValue() + " time(s)");
		}

		System.out.println("Unique Elements: " + freq.keySet());
	}

	public static void main(String[] args) {
		int[] arr = { 4, 2, 4, 5, 2, 3, 1 };
		printFrequency(arr);
	}
}
```
* **Output:**
```text
Frequencies:
4 -> 2 time(s)
2 -> 2 time(s)
5 -> 1 time(s)
3 -> 1 time(s)
1 -> 1 time(s)
Unique Elements: [4, 2, 5, 3, 1]
```
*(No-Map Variant Tip: If your exam says "without Collections", sort the array or use a `boolean[] visited = new boolean[arr.length];` array with nested loops to count and skip already-counted elements!)*

---

### 🔴 Tricky & AI/Interview Favorites

#### A9. Bubble Sort (Without `Arrays.sort()`) *(Classic Exam Question)*
* **Problem:** Sort an integer array in ascending order manually.

```java
package array;

import java.util.Arrays;

public class BubbleSort {

	public static void sort(int[] arr) {
		for (int i = 0; i < arr.length - 1; i++) {
			boolean swapped = false;
			for (int j = 0; j < arr.length - 1 - i; j++) {
				if (arr[j] > arr[j + 1]) {
					int temp = arr[j];
					arr[j] = arr[j + 1];
					arr[j + 1] = temp;
					swapped = true;
				}
			}
			if (!swapped) break; // Optimization: already sorted!
		}
	}

	public static void main(String[] args) {
		int[] arr = { 64, 25, 12, 22, 11 };
		sort(arr);
		System.out.println(Arrays.toString(arr)); // [11, 12, 22, 25, 64]
	}
}
```

---

#### A10. Missing Number in `1` to `N` *(Top AI / Placement Question)*
* **Problem:** Given an array of `N - 1` distinct numbers from `1` to `N`, find the single missing number.
* **Sample:** `{ 1, 2, 4, 5, 6 }` (`N = 6`) $\rightarrow$ Missing = `3`
* **Formula:** $\text{Expected Sum} = \frac{N \times (N + 1)}{2}$, then $\text{Missing} = \text{Expected Sum} - \text{Actual Sum}$.

```java
package array;

public class MissingNumber {

	public static int findMissing(int[] arr, int n) {
		long expectedSum = (long) n * (n + 1) / 2;
		long actualSum = 0;
		for (int num : arr) {
			actualSum += num;
		}
		return (int) (expectedSum - actualSum);
	}

	public static void main(String[] args) {
		int[] arr = { 1, 2, 4, 5, 6 };
		System.out.println("Missing Number: " + findMissing(arr, 6)); // 3
	}
}
```

---

#### A11. Two Sum — Find Pair with Target Sum *(Top AI / Placement Question)*
* **Problem:** Find indices (or values) of two elements in an array that add up to `target`.
* **Sample:** `{ 2, 7, 11, 15 }`, `target = 9` $\rightarrow$ Indices `[0, 1]` (`2 + 7 = 9`)

```java
package array;

import java.util.HashMap;
import java.util.Map;

public class TwoSum {

	// Optimal O(n) HashMap approach
	public static void findPair(int[] arr, int target) {
		Map<Integer, Integer> seen = new HashMap<>(); // Value -> Index

		for (int i = 0; i < arr.length; i++) {
			int needed = target - arr[i];
			if (seen.containsKey(needed)) {
				System.out.println("Pair indices: [" + seen.get(needed) + ", " + i + "] (" + needed + " + " + arr[i] + ")");
				return;
			}
			seen.put(arr[i], i);
		}
		System.out.println("No pair found.");
	}

	public static void main(String[] args) {
		int[] arr = { 2, 7, 11, 15 };
		findPair(arr, 9);
	}
}
```

---

#### A12. Majority Element (`> n / 2` times — Boyer–Moore Voting) *(Eclipse: `array/AllInOne.java`)*
* **Problem:** Find the element that appears **strictly more than `n / 2` times** in an array, or return `-1` if none exists.
* **Sample:** `{ 2, 2, 1, 1, 1, 2, 2 }` (`n = 7`, `7/2 = 3`) $\rightarrow$ `2` (appears `4` times)

```java
package array;

public class MajorityElement {

	public static int findMajority(int[] arr) {
		int candidate = 0, count = 0;

		// Phase 1: Find potential majority candidate
		for (int num : arr) {
			if (count == 0) {
				candidate = num;
				count = 1;
			} else if (num == candidate) {
				count++;
			} else {
				count--;
			}
		}

		// Phase 2: Verify candidate actually occurs > n / 2 times!
		int verifyCount = 0;
		for (int num : arr) {
			if (num == candidate) verifyCount++;
		}
		return (verifyCount > arr.length / 2) ? candidate : -1;
	}

	public static void main(String[] args) {
		int[] arr = { 2, 2, 1, 1, 1, 2, 2 };
		System.out.println("Majority Element: " + findMajority(arr)); // 2
	}
}
```
> **Dry Run (`{2, 2, 1, 1, 1, 2, 2}`):**
> `2`(cand=2,c=1) $\rightarrow$ `2`(c=2) $\rightarrow$ `1`(c=1) $\rightarrow$ `1`(c=0) $\rightarrow$ `1`(cand=1,c=1) $\rightarrow$ `2`(c=0) $\rightarrow$ `2`(cand=2,c=1). Phase 2 counts `2` $\rightarrow$ `4 > 3` $\rightarrow$ **`2`**.

---

# 🚀 PART C (Bonus): Remaining Full-Marks Exam Programs (N13–N15 & A13–A18)

---

## 🔢 Bonus Number Programs

#### N13. Harshad (Niven) Number & Tech Number *(Common AI/Placement Favorites)*
* **Harshad Number:** A number divisible by the **sum of its digits** (e.g., `18` $\rightarrow$ $1 + 8 = 9$, and $18 \% 9 == 0$).
* **Tech Number:** A number with an **even count of digits** that, when split into two equal halves, has $(\text{left} + \text{right})^2 == \text{number}$ (e.g., `2025` $\rightarrow$ $(20 + 25)^2 = 45^2 = 2025$).

```java
package Programming;

public class HarshadAndTech {

	public static boolean isHarshad(int n) {
		if (n <= 0) return false;
		int temp = n, sum = 0;
		while (temp > 0) {
			sum += temp % 10;
			temp /= 10;
		}
		return n % sum == 0;
	}

	public static boolean isTechNumber(int n) {
		int temp = n, digits = 0;
		while (temp > 0) {
			digits++;
			temp /= 10;
		}
		if (digits == 0 || digits % 2 != 0) return false;

		int divisor = (int) Math.pow(10, digits / 2);
		int left = n / divisor;
		int right = n % divisor;
		int sum = left + right;

		return (sum * sum) == n;
	}

	public static void main(String[] args) {
		System.out.println("18 Harshad?   " + isHarshad(18));       // true
		System.out.println("2025 Tech?    " + isTechNumber(2025));  // true
	}
}
```

---

#### N14. Decimal to Binary & Binary to Decimal Conversion *(Without Built-in Helpers)*
* **Decimal $\rightarrow$ Binary:** Repeatedly divide by `2` and collect remainders from bottom to top (`13` $\rightarrow$ `"1101"`).
* **Binary $\rightarrow$ Decimal:** Multiply each bit from right to left by powers of `2` ($1, 2, 4, 8 \dots$).

```java
package Programming;

public class NumberConversion {

	public static String decimalToBinary(int n) {
		if (n == 0) return "0";
		StringBuilder sb = new StringBuilder();
		while (n > 0) {
			sb.append(n % 2);
			n /= 2;
		}
		return sb.reverse().toString();
	}

	public static int binaryToDecimal(long bin) {
		int dec = 0, base = 1; // base = 2^0, 2^1, 2^2...
		while (bin > 0) {
			int lastBit = (int) (bin % 10);
			dec += lastBit * base;
			base *= 2;
			bin /= 10;
		}
		return dec;
	}

	public static void main(String[] args) {
		System.out.println("13 in Binary : " + decimalToBinary(13));   // 1101
		System.out.println("1101 in Dec  : " + binaryToDecimal(1101)); // 13
	}
}
```

---

#### N15. Sunny Number & Duck Number
* **Sunny Number:** `n` is Sunny if `n + 1` is a **perfect square** (e.g., `8` $\rightarrow$ $8 + 1 = 9 = 3^2$).
* **Duck Number:** Contains at least one `'0'`, and does **not** start with `'0'` (e.g., `"3210"` is Duck; `"0123"` is NOT Duck).

```java
package Programming;

public class SunnyAndDuck {

	public static boolean isSunny(int n) {
		if (n < 0) return false;
		int next = n + 1;
		int root = (int) Math.sqrt(next);
		return root * root == next;
	}

	public static boolean isDuck(String num) {
		if (num == null || num.isEmpty() || num.charAt(0) == '0') {
			return false;
		}
		return num.contains("0");
	}

	public static void main(String[] args) {
		System.out.println("8 Sunny?      " + isSunny(8));        // true
		System.out.println("3210 Duck?    " + isDuck("3210"));    // true
		System.out.println("0123 Duck?    " + isDuck("0123"));    // false
	}
}
```

---

## 📊 Bonus Array Programs

#### A13. Remove Duplicates Without Using Collections (`HashSet`/`HashMap`)
* **Problem:** Remove duplicate elements from an unsorted `int[]` using **only plain arrays and loops** (often restricted in college/core Java tests).
* **Sample:** `{ 4, 2, 4, 5, 2, 3 }` $\rightarrow$ `[4, 2, 5, 3]`

```java
package array;

import java.util.Arrays;

public class RemoveDuplicatesPlain {

	public static int[] removeDuplicates(int[] arr) {
		int[] temp = new int[arr.length];
		int k = 0; // Count of unique elements added to temp

		for (int i = 0; i < arr.length; i++) {
			boolean alreadyExists = false;
			for (int j = 0; j < k; j++) {
				if (arr[i] == temp[j]) {
					alreadyExists = true;
					break;
				}
			}
			if (!alreadyExists) {
				temp[k++] = arr[i];
			}
		}
		return Arrays.copyOf(temp, k);
	}

	public static void main(String[] args) {
		int[] arr = { 4, 2, 4, 5, 2, 3 };
		System.out.println(Arrays.toString(removeDuplicates(arr))); // [4, 2, 5, 3]
	}
}
```

---

#### A14. Merge Two Sorted Arrays Into One Sorted Array *(Top Exam Question)*
* **Sample:** `a = {1, 3, 5}`, `b = {2, 4, 6, 8}` $\rightarrow$ `[1, 2, 3, 4, 5, 6, 8]`

```java
package array;

import java.util.Arrays;

public class MergeSortedArrays {

	public static int[] merge(int[] a, int[] b) {
		int[] res = new int[a.length + b.length];
		int i = 0, j = 0, k = 0;

		while (i < a.length && j < b.length) {
			if (a[i] <= b[j]) {
				res[k++] = a[i++];
			} else {
				res[k++] = b[j++];
			}
		}
		while (i < a.length) res[k++] = a[i++]; // Copy leftovers from a
		while (j < b.length) res[k++] = b[j++]; // Copy leftovers from b

		return res;
	}

	public static void main(String[] args) {
		int[] a = { 1, 3, 5 };
		int[] b = { 2, 4, 6, 8 };
		System.out.println(Arrays.toString(merge(a, b))); // [1, 2, 3, 4, 5, 6, 8]
	}
}
```

---

#### A15. Common Elements (Intersection) of Two Arrays
* **Sample:** `a = {1, 2, 3, 4, 2}`, `b = {2, 4, 4, 6}` $\rightarrow$ Common: `2 4`

```java
package array;

import java.util.HashSet;
import java.util.Set;

public class ArrayIntersection {

	public static void printCommon(int[] a, int[] b) {
		Set<Integer> set = new HashSet<>();
		for (int num : a) set.add(num);

		System.out.print("Common Elements: ");
		for (int num : b) {
			if (set.contains(num)) {
				System.out.print(num + " ");
				set.remove(num); // Prevents printing the same common number twice!
			}
		}
	}

	public static void main(String[] args) {
		int[] a = { 1, 2, 3, 4, 2 };
		int[] b = { 2, 4, 4, 6 };
		printCommon(a, b); // Common Elements: 2 4
	}
}
```

---

#### A16. Binary Search on a Sorted Array ($O(\log n)$)
* **Prerequisite:** Array **must be sorted** in ascending order.

```java
package array;

public class BinarySearch {

	public static int search(int[] arr, int target) {
		int low = 0, high = arr.length - 1;

		while (low <= high) {
			int mid = low + (high - low) / 2; // Overflow-safe midpoint
			if (arr[mid] == target) {
				return mid;
			} else if (arr[mid] < target) {
				low = mid + 1;
			} else {
				high = mid - 1;
			}
		}
		return -1;
	}

	public static void main(String[] args) {
		int[] arr = { 10, 20, 30, 40, 50, 60 };
		System.out.println("Index of 40: " + search(arr, 40)); // 3
	}
}
```

---

#### A17. Swap Odd-Even Indexed & Reverse Even-Indexed *(From Eclipse `array/AllInOne.java`)*
* **Problem 1:** Swap every odd-indexed element with the next even-indexed element (`1<->2`, `3<->4`, ...).
* **Problem 2:** Reverse **only the even-indexed** elements (`0, 2, 4...`) in-place without touching odd indices.

```java
package array;

import java.util.Arrays;

public class IndexSpecificOps {

	public static void swapOddWithNextEven(int[] arr) {
		for (int i = 1; i < arr.length - 1; i += 2) {
			int temp = arr[i];
			arr[i] = arr[i + 1];
			arr[i + 1] = temp;
		}
	}

	public static void reverseEvenIndices(int[] arr) {
		if (arr.length < 2) return;
		int i = 0;
		int j = ((arr.length - 1) % 2 == 0) ? arr.length - 1 : arr.length - 2;

		while (i < j) {
			int temp = arr[i];
			arr[i] = arr[j];
			arr[j] = temp;
			i += 2;
			j -= 2;
		}
	}

	public static void main(String[] args) {
		int[] a1 = { 1, 2, 3, 4, 5, 6 };
		swapOddWithNextEven(a1);
		System.out.println("Swap Odd-Even : " + Arrays.toString(a1)); // [1, 3, 2, 5, 4, 6]

		int[] a2 = { 10, 20, 30, 40, 50 };
		reverseEvenIndices(a2);
		System.out.println("Rev Even Idx  : " + Arrays.toString(a2)); // [50, 20, 30, 40, 10]
	}
}
```

---

#### A18. Maximum Subarray Sum (Kadane's Algorithm) *(Classic AI/Placement Favorite)*
* **Problem:** Find the contiguous subarray with the **largest sum** (works even with negative numbers).
* **Sample:** `{ -2, 1, -3, 4, -1, 2, 1, -5, 4 }` $\rightarrow$ Max Sum = **`6`** (subarray `[4, -1, 2, 1]`)

```java
package array;

public class MaxSubarraySum {

	public static int kadane(int[] arr) {
		int currSum = arr[0];
		int maxSum = arr[0];

		for (int i = 1; i < arr.length; i++) {
			currSum = Math.max(arr[i], currSum + arr[i]); // Either extend subarray OR start fresh at arr[i]
			maxSum = Math.max(maxSum, currSum);
		}
		return maxSum;
	}

	public static void main(String[] args) {
		int[] arr = { -2, 1, -3, 4, -1, 2, 1, -5, 4 };
		System.out.println("Max Subarray Sum: " + kadane(arr)); // 6
	}
}
```