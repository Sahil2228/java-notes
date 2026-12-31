
---
# Topic 01: Programming Languages & Paradigms

## 1. Core Concept: What is a Programming Language?

> **Programming Language:** A formal set of instructions, keywords, and syntax rules used by humans to communicate with a computer machine and instruct it to perform specific tasks.

### Why Do We Need Programming Languages?
At the hardware level, a computer processor (CPU) does **not** understand English, numbers like `25`, or mathematical formulas. It is an electronic circuit made of billions of tiny switches (transistors) that only understand two electrical states:
* **ON (High Voltage)** $\rightarrow$ represented as **`1`**
* **OFF (Low Voltage)** $\rightarrow$ represented as **`0`**

This system of `0`s and `1`s is called **Binary (Machine Language)**. Because writing an entire software application (like a banking app or web browser) directly in millions of `0`s and `1`s is practically impossible for humans, programming languages act as a **bridge between human logic and machine hardware**.

```mermaid
flowchart LR
    H["Human Logic<br/>(English & Math)"] --> PL["Programming Language<br/>(Structured Rules)"]
    PL --> TR["Translator<br/>(Assembler / Compiler / Interpreter)"]
    TR --> CPU["CPU Hardware<br/>(Binary Signals: 0s and 1s)"]
```

---

## 2. Levels of Programming Languages

Programming languages are divided into three levels based on how close they are to **machine hardware** versus **human language**. As you move from Low-Level to High-Level, **human readability and portability increase**, while **direct hardware control decreases**.

```mermaid
flowchart TB
    L3["3. High-Level Language (Java, C, Python)<br/>Closest to Humans • Portable • Easiest to Debug"]
    L2["2. Mid-Level / Assembly Language (ADD, SUB, MOV)<br/>Uses Mnemonics • Needs Assembler • Hardware-Specific"]
    L1["1. Low-Level / Machine Language (0s and 1s)<br/>Closest to CPU • Fastest • No Translator Needed"]

    L3 -->|"More Abstraction & Portability"| L2
    L2 -->|"Direct CPU Execution"| L1
```

### 2.1 Low-Level Language (Machine / Binary Language)
Instructions are written strictly using **`0`s and `1`s**. Every CPU instruction (like adding two numbers or reading memory) has a specific binary pattern.

* **Translator Needed:** None (the CPU executes it directly).
* **Pros:**
  * Fastest possible execution speed.
  * Direct control over hardware registers and memory.
* **Cons:**
  * Extremely hard for humans to write, read, or debug.
  * **Machine-dependent:** Binary code written for one CPU architecture (e.g., Intel x86) will not work on another (e.g., ARM).

```text
Conceptual Machine Code Example:
10110000 01100001
```

---

### 2.2 Mid-Level Language (Assembly Language)
To solve the unreadability of raw `0`s and `1`s, Assembly language replaced binary patterns with short English-like keywords called **mnemonics** (for example, `ADD`, `SUB`, `MOV`).

* **Translator Needed:** **Assembler** (converts mnemonics into machine binary).
* **Pros:**
  * Much easier to read and remember than raw binary.
  * High performance and direct hardware access (used in device drivers, BIOS, microcontrollers).
* **Cons:**
  * **Machine-dependent:** Assembly instructions are tied to a specific CPU family.
  * Takes many lines of code to perform simple tasks.

```mermaid
flowchart LR
    A["Assembly Code<br/>(ADD, SUB, MOV)"] --> B["Assembler<br/>(Translator)"] --> C["Machine Code<br/>(0s and 1s)"]
```

```text
Conceptual Assembly Example:
MOV A, 10    ; Put 10 into register A
ADD A, 5     ; Add 5 to register A
```

---

### 2.3 High-Level Programming Language (HLPL)
High-level languages use human-readable **English keywords** (`class`, `if`, `else`, `while`, `return`) and **mathematical symbols** (`+`, `-`, `*`, `/`, `=`).

* **Translator Needed:** **Compiler**, **Interpreter**, or **both**.
* **Pros:**
  * Easy to write, read, debug, and maintain.
  * **Portable / Platform-independent** (especially Java): Developers focus on business logic instead of hardware wiring.
* **Cons:**
  * Requires translation before the CPU can run it, introducing a slight translation overhead compared to raw machine code.

```java
// High-Level Language (Java): Clear and human-readable
int a = 10;
int b = 5;
int sum = a + b;
```

### Quick Comparison: Language Levels

| Feature | Low-Level (Machine) | Mid-Level (Assembly) | High-Level (Java, C, Python) |
| :--- | :--- | :--- | :--- |
| **Written Using** | `0`s and `1`s | Mnemonics (`ADD`, `SUB`, `MOV`) | English words & math symbols |
| **Translator** | None required | **Assembler** | **Compiler**, **Interpreter**, or **both** |
| **Readability** | Extremely difficult | Moderate | Very easy |
| **Portability** | Machine-dependent | Machine-dependent | Portable across systems |
| **Execution Speed** | Fastest | Very fast | Fast (optimized via modern compilers/JIT) |
| **Primary Use** | Direct CPU execution | Firmware, drivers, embedded systems | Web apps, mobile apps, enterprise software |

---

## 3. Language Translators: Assembler vs. Compiler vs. Interpreter

Any code written by a programmer is called **Source Code**. Before the CPU can run it, a translator must convert it into **Machine Code** (or an intermediate format).

```mermaid
flowchart TD
    HL["High-Level Source Code"] --> COMP["Compiler<br/>Translates ENTIRE file at once"]
    HL --> INT["Interpreter<br/>Translates & executes LINE-BY-LINE"]
    COMP --> OBJ["Intermediate / Machine Code<br/>(e.g., Java .class Bytecode)"]
    INT --> EXEC["Immediate Execution"]
```

| Feature | Assembler | Compiler | Interpreter |
| :--- | :--- | :--- | :--- |
| **Input** | Assembly code | High-level source code | High-level code or Bytecode |
| **How It Translates** | Converts mnemonics to binary | Translates the **entire file** at once before execution | Translates and executes **line-by-line** at runtime |
| **Error Detection** | Reports assembly errors before execution | Scans the whole file and lists **all syntax errors** together | Stops immediately at the **first line** with an error |
| **Output File** | Produces machine object code | Generates an executable or intermediate file (`.class`) | Does not produce a separate machine-code file |
| **Speed** | Fast | Faster overall execution once compiled | Slower line-by-line execution unless paired with JIT |
| **Examples** | NASM, MASM | C (`gcc`), C++, Java (`javac`) | Python, Ruby, JavaScript (V8 uses JIT), Java JVM |

> **Crucial Java Insight (Interview Favorite):**
> Java is **both Compiled and Interpreted**.
> 1. First, the **Java Compiler (`javac`)** compiles your `.java` source file all at once into **Bytecode (`.class`)**.
> 2. Then, the **JVM** uses an **Interpreter** (along with a **JIT Compiler** for speed) to execute that bytecode on your specific OS and CPU.

---

## 4. Programming Paradigms: POP vs. OOP

> **Programming Paradigm:** A design philosophy or style of structuring and organizing code.

High-level languages primarily follow two foundational paradigms:

```mermaid
flowchart TD
    HLPL["High-Level Programming Languages"] --> POP["Procedure-Oriented (POP)<br/>Focus: Functions / Actions<br/>Design: Top-Down<br/>Examples: C, Fortran, Pascal"]
    HLPL --> OOP["Object-Oriented (OOP)<br/>Focus: Objects & Protected Data<br/>Design: Bottom-Up<br/>Examples: Java, C++, Python, C#, JS, PHP"]
```

### 4.1 Procedure-Oriented Programming (POP)
* **Core Idea:** Breaks a program down into a list of **procedures (functions)** that execute step by step.
* **Design Approach (Top-Down):** You start with the main task (`main()`), break it into smaller helper functions, and pass data between them.
* **The Big Limitation (Weak Data Security):** Data is often stored globally or passed openly between functions. Any function can accidentally overwrite or corrupt shared data. As a program grows to thousands of lines, tracking which function modified what data becomes a nightmare.

```mermaid
flowchart LR
    GD["Shared Global Data<br/>(Exposed to all functions)"]
    F1["Function 1: deposit()"]
    F2["Function 2: withdraw()"]
    F3["Function 3: buggyFunction()"]

    GD <--> F1
    GD <--> F2
    GD <--> F3
```

---

### 4.2 Object-Oriented Programming (OOP)
* **Core Idea:** Models software around **real-world entities (Objects)**—such as `BankAccount`, `Student`, `Car`, or `Order`.
* **Design Approach (Bottom-Up):** You first design individual blueprints (`class`) that bundle **data (variables)** and **behavior (methods)** together, then connect objects to build the complete application.
* **The Big Advantage (High Data Security & Scalability):** Data inside an object can be marked `private` (**Data Hiding / Encapsulation**). Other parts of the program cannot touch the data directly—they must go through controlled, validated methods (`deposit()`, `withdraw()`).

```mermaid
flowchart LR
    subgraph OBJ1 ["Object 1: Rahul's Account"]
        D1["private balance = 5000"]
        M1["public deposit() / withdraw()"]
        M1 -- "Validated Access" --> D1
    end

    subgraph OBJ2 ["Object 2: Priya's Account"]
        D2["private balance = 10000"]
        M2["public deposit() / withdraw()"]
        M2 -- "Validated Access" --> D2
    end

    EXT["External Code"] -- "Cannot touch balance directly!" --> M1
```

### POP vs. OOP Master Comparison Table

| Feature | Procedure-Oriented Programming (POP) | Object-Oriented Programming (OOP) |
| :--- | :--- | :--- |
| **Core Focus** | Functions / Procedures (actions) | Objects & Data (real-world entities) |
| **Program Structure** | Divided into functions | Divided into classes and objects |
| **Data Security** | **Low** (data moves freely between functions) | **High** (data hiding via `private` and encapsulation) |
| **Design Approach** | **Top-Down** approach | **Bottom-Up** approach |
| **Code Reusability** | Limited (function-level reuse) | High (Inheritance, Composition, Polymorphism) |
| **Maintainability** | Harder in large systems | Easy to scale and maintain in enterprise apps |
| **Real-World Modeling** | Weak | Strong (directly maps to real-world objects) |
| **Examples** | C, Fortran, Pascal | Java, C++, Python, C#, JavaScript, PHP |

---

## 5. Practical Implementation in Eclipse

### 5.1 Existing Project Example: High-Level Java Code

Your Eclipse project (`JavaBaiscs`) demonstrates a clean High-Level Language program inside the `Basics` package.

* **Package:** `Basics`
* **File:** `Demo.java`

```java
package Basics;

// Every Java program wraps code inside a class (OOP structure)
public class Demo {

	// Execution starts from the main method
	public static void main(String[] args) {
		// High-level instruction to print text on screen
		System.out.println("Hello World!!");

	}

}
```

#### How It Works
1. **Human-Readable Syntax:** Instead of writing raw CPU binary signals or hardware register moves (`MOV`, `INT`), you write a single clear statement: `System.out.println("Hello World!!");`.
2. **Translation Behind the Scenes:** When you save and run `Demo.java` in Eclipse, `javac` compiles it into `Demo.class` (bytecode), and the JVM translates that bytecode into machine-specific binary instructions.
3. **Output:**
```text
Hello World!!
```

---

### 5.2 Additional Program – Created for Conceptual Understanding (POP vs. OOP in Code)

To make the difference between **Procedure-Oriented** and **Object-Oriented** thinking crystal clear, compare how the exact same banking logic is structured in both styles.

#### Approach A: Procedure-Oriented Style (Data & Functions Exposed)
* **Package:** `paradigms`
* **File:** `ProceduralBankDemo.java`

```java
package paradigms;

public class ProceduralBankDemo {

	// Global data exposed directly to any method in the class
	static double accountBalance = 5000.0;

	public static void deposit(double amount) {
		accountBalance += amount;
		System.out.println("Deposited: " + amount);
	}

	public static void withdraw(double amount) {
		accountBalance -= amount;
		System.out.println("Withdrawn: " + amount);
	}

	public static void main(String[] args) {
		deposit(1500.0);

		// Problem in procedural design: nothing prevents accidental data corruption!
		accountBalance = -99999.0;

		System.out.println("Current Balance: " + accountBalance);
	}
}
```
* **Output:**
```text
Deposited: 1500.0
Current Balance: -99999.0
```
* **Key Takeaway:** Because `accountBalance` is freely accessible, any part of the program can accidentally set it to an invalid negative value (`-99999.0`). Also, creating 500 separate customer accounts in this style requires messy parallel arrays or variables.

---

#### Approach B: Object-Oriented Style (Protected Objects, Independent States)
* **Package:** `paradigms`
* **File:** `BankAccountOOP.java`

```java
package paradigms;

// Blueprint modeling a real-world Bank Account entity
public class BankAccountOOP {

	// Private data: hidden and protected from direct external tampering
	private String ownerName;
	private double balance;

	public BankAccountOOP(String ownerName, double initialBalance) {
		this.ownerName = ownerName;
		this.balance = (initialBalance >= 0) ? initialBalance : 0.0;
	}

	// Controlled behavior with validation
	public void deposit(double amount) {
		if (amount > 0) {
			balance += amount;
			System.out.println(ownerName + " deposited: " + amount);
		}
	}

	public void withdraw(double amount) {
		if (amount > 0 && amount <= balance) {
			balance -= amount;
			System.out.println(ownerName + " withdrew: " + amount);
		} else {
			System.out.println("Transaction blocked: Invalid amount or insufficient funds for " + ownerName);
		}
	}

	public void printBalance() {
		System.out.println(ownerName + " Balance: " + balance);
	}
}
```

* **Package:** `paradigms`
* **File:** `BankOOPDriver.java`

```java
package paradigms;

public class BankOOPDriver {

	public static void main(String[] args) {
		// Each customer gets an independent, self-contained object
		BankAccountOOP acc1 = new BankAccountOOP("Rahul", 5000.0);
		BankAccountOOP acc2 = new BankAccountOOP("Priya", 10000.0);

		acc1.deposit(1500.0);
		acc1.withdraw(2000.0);
		acc2.withdraw(15000.0); // Blocked safely by validation!

		// acc1.balance = -99999.0; // Compile-Time Error! Direct corruption is impossible.

		acc1.printBalance();
		acc2.printBalance();
	}
}
```
* **Output:**
```text
Rahul deposited: 1500.0
Rahul withdrew: 2000.0
Transaction blocked: Invalid amount or insufficient funds for Priya
Rahul Balance: 4500.0
Priya Balance: 10000.0
```
* **Key Takeaway:** In OOP, `acc1` and `acc2` manage their own protected data independently. Validation rules live inside the object, making corrupt state impossible and scaling to millions of accounts effortless.

---

## 6. Important Rules & Common Misconceptions

### Key Rules to Remember
1. Computers **only** execute binary (`0` and `1`).
2. **Low-Level (Machine):** Binary only, fastest, no translator, machine-dependent.
3. **Mid-Level (Assembly):** Mnemonics (`ADD`, `SUB`, `MOV`), requires an **Assembler**, machine-dependent.
4. **High-Level:** Human-readable syntax, requires a **Compiler**, **Interpreter**, or **both**.
5. **POP** focuses on **functions** and uses a **Top-Down** design (`C`, `Fortran`).
6. **OOP** focuses on **objects** (data + methods bundled together) and uses a **Bottom-Up** design (`Java`, `C++`, `Python`, `C#`).

### Common Mistakes & Interview Traps
* **Trap 1: Thinking the CPU understands Assembly or Java directly.**
  * *Correction:* Every language above binary must be translated into `0`s and `1`s before execution.
* **Trap 2: Calling Java "only compiled" or "only interpreted."**
  * *Correction:* Java uses **both**! `javac` compiles source code into Bytecode (`.class`), and the JVM interprets + JIT-compiles that bytecode at runtime.
* **Trap 3: Confusing `C` with `C++` as an OOP language.**
  * *Correction:* `C` is strictly **Procedure-Oriented (POP)**. `C++` introduced OOP concepts (classes, objects, inheritance) on top of C.
* **Trap 4: Thinking Top-Down vs. Bottom-Up refers to the order lines execute.**
  * *Correction:* It refers to **software design methodology**—whether you break a problem down into functions starting from the main routine (Top-Down in POP) or build independent entity classes first and assemble them into a system (Bottom-Up in OOP).

---

## 7. Real-World Applications

* **Low-Level / Assembly:** Bootloaders (BIOS/UEFI), microcontrollers, hardware device drivers, and performance-critical chip instructions.
* **POP (`C`):** Operating system kernels (Linux, Windows core), embedded systems, and database engines where direct memory control and minimal overhead are needed.
* **OOP (`Java`):** Enterprise applications (banking, insurance, e-commerce backends like Flipkart/Amazon), Android apps, and microservices—where modeling real-world entities (`User`, `Payment`, `Order`) with strong security and maintainability is critical.

---

## 8. Interview Questions & Answers

**Q1. What is a programming language in one simple line?**
> A programming language is a formal set of instructions used to communicate with a computer machine to perform a specific task.

**Q2. Why can't a computer directly execute High-Level Language code?**
> A computer processor only understands electrical signals represented in binary (`0`s and `1`s). High-level code is written in human-readable words and symbols, so it must first be translated into machine code using a compiler, an interpreter, or both.

**Q3. What is the difference between an Assembler, a Compiler, and an Interpreter?**
> * **Assembler:** Translates Assembly language mnemonics (`ADD`, `MOV`) into binary machine code.
> * **Compiler:** Translates the *entire* high-level source file at once into intermediate code (like Java Bytecode) or machine code before execution, reporting all syntax errors together.
> * **Interpreter:** Translates and executes code *line-by-line* at runtime, stopping immediately at the first error encountered.

**Q4. Is Java a compiled language or an interpreted language?**
> Java is **both compiled and interpreted**. First, the Java compiler (`javac`) compiles `.java` source code into platform-independent **Bytecode** (`.class`). Next, the **JVM** uses an Interpreter and a JIT (Just-In-Time) Compiler to translate that bytecode into native machine code at runtime.

**Q5. Is `C` an Object-Oriented language? Why do we categorize languages into POP and OOP?**
> No, `C` is a **Procedure-Oriented (POP)** language. We categorize languages based on how programs are structured and how data is managed: POP organizes programs around step-by-step functions with freely accessible data, whereas OOP organizes software around real-world objects that securely combine data and behavior.

**Q6. Why does OOP provide better data security than POP?**
> In POP, data is often shared globally or passed between functions without access restrictions, meaning any function can modify it accidentally. In OOP, data can be declared `private` inside a class (Encapsulation / Data Hiding) and accessed only through validated public methods.

**Q7. What does "Top-Down" vs. "Bottom-Up" approach mean in POP and OOP?**
> * **Top-Down (POP):** You start with the main high-level task and break it down into smaller functions/procedures step by step.
> * **Bottom-Up (OOP):** You start by designing small, reusable, self-contained components (classes/objects like `Customer`, `Product`, `Cart`) and combine them to build the complete application.

**Q8. Why is Assembly language considered a Mid-Level language instead of Low-Level or High-Level?**
> Assembly sits right in the middle: it is **not** raw binary `0`s and `1`s (it uses human-readable mnemonics like `MOV` and `ADD`), yet it is still tied directly to specific CPU registers and hardware architecture, unlike portable high-level languages.
# Topic 02: Introduction to Java & Its Features

## 1. Core Concept & History

> **Java:** A **High-Level, Object-Oriented, Compiled, and Interpreted** programming language designed for reliability, security, and cross-platform portability.

### Quick History & Facts
* **Created By:** **James Gosling** and his team (the "Green Team") at **Sun Microsystems**.
* **Original Name:** Originally named **Oak** (1991), later renamed **Java** and officially released in **1995**.
* **Current Owner:** **Oracle Corporation** (acquired Sun Microsystems in **2010**).
* **Core Motto:** **WORA** — *Write Once, Run Anywhere*.

### What Does WORA Actually Mean?
Before Java, if you wrote and compiled a `C` or `C++` program on Windows, the compiler produced a Windows-specific `.exe` file. That `.exe` would **not** run on Linux or macOS—you had to recompile (and often rewrite OS-specific parts) for every operating system.

Java solved this with **WORA**:
1. You write your Java source code **once** (`Demo.java`).
2. You compile it **once** using `javac`, producing **Bytecode** (`Demo.class`).
3. You can take that exact same `Demo.class` file and run it on **Windows, Linux, or macOS** without recompiling—as long as that machine has a **JVM (Java Virtual Machine)** installed.

```mermaid
flowchart LR
    SRC["Demo.java<br/>(Written Once)"] -->|"javac Compiler"| BC["Demo.class<br/>(Platform-Independent Bytecode)"]
    BC -->|"Windows JVM"| WIN["Runs on Windows"]
    BC -->|"Linux JVM"| LIN["Runs on Linux"]
    BC -->|"macOS JVM"| MAC["Runs on macOS"]
```

---

## 2. The 8 Core Features of Java (Deep Dive)

### 2.1 Simple
Java was designed to be easy to learn and use, especially for programmers coming from `C` or `C++`, while eliminating the features that cause most bugs and crashes:
* **No explicit pointers:** You cannot directly manipulate raw memory addresses.
* **No manual memory deallocation:** No `free()` or `delete` calls—Java's **Garbage Collector** cleans unused memory automatically.
* **No user-defined operator overloading:** Prevents confusing code where symbols like `+` or `*` behave unpredictably.
* **No multiple inheritance using classes:** Avoids ambiguity (the Diamond Problem).

---

### 2.2 Platform Independent
> **Platform** = Operating System + Processor Architecture (e.g., Windows + x64, Linux + ARM).

Java code compiled on one operating system produces **Bytecode (`.class`)**, which is not tied to any operating system. Each operating system has its own **JVM** that translates that universal bytecode into native machine instructions at runtime.

* **Java *code* (Bytecode)** $\rightarrow$ Platform Independent
* **The *JVM* itself** $\rightarrow$ Platform Dependent (Windows needs a Windows JVM; Linux needs a Linux JVM)

---

### 2.3 Object-Oriented
Everything in Java is organized around **classes** and **objects** (representing real-world entities). Java supports all four core OOP pillars:
1. **Encapsulation** (bundling & protecting data)
2. **Inheritance** (reusing properties/behavior)
3. **Polymorphism** (one interface, many forms)
4. **Abstraction** (hiding complexity, showing essentials)

> **Interview Trap — Is Java 100% (Purely) Object-Oriented?**
> **No.** Technically, Java is **not** 100% purely Object-Oriented for two main reasons:
> 1. It supports **8 primitive data types** (`byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`) that are raw values, not objects.
> 2. It allows **`static`** variables and methods that can be accessed directly via a class without creating an object.
> *(However, for all practical software design, Java is treated as an Object-Oriented language.)*

---

### 2.4 Architecture Neutral
> **Architecture Neutrality** means the language specification—especially the memory size and behavior of data types—stays **100% identical** regardless of CPU or OS architecture (32-bit vs. 64-bit).

In `C` / `C++`, data type sizes depend on the underlying hardware:
* On a **16-bit / older 32-bit** system, `int` might be **2 bytes**.
* On a **32-bit / 64-bit** system, `int` is **4 bytes**.

In **Java**, `int` is **strictly 4 bytes** on every system—whether 32-bit, 64-bit, Windows, Linux, or macOS. No surprises when moving code across hardware!

---

### 2.5 Portability
Portability and Platform Independence work hand in hand:
* **Platform Independence** means the compiled `.class` file can run on any OS.
* **Architecture Neutrality** ensures numbers and data behave identically everywhere.
* Together, they make Java **Portable**—you can carry your compiled `.class` or `.jar` file to any machine and run it immediately with zero changes.

---

### 2.6 Scalability
Java applications scale smoothly across every tier of software development:
* **Small Scale / Mobile:** Android apps (powered by Java/JVM ecosystem) and lightweight utilities.
* **Enterprise Scale:** High-traffic banking, e-commerce, payment gateways, and distributed microservices handling millions of concurrent requests.

---

### 2.7 Robust (Strong & Reliable)
**Robust** means strong, stable, and resistant to sudden crashes. Java achieves robustness through four built-in safeguards:
1. **Automatic Memory Management (Garbage Collection):** Automatically destroys unused objects in RAM, preventing memory leaks.
2. **Exception Handling:** Structured `try-catch-finally` blocks catch runtime errors (like divide-by-zero or missing files) and allow the program to recover gracefully instead of crashing.
3. **Strong Compile-Time Type Checking:** Catches type mismatches before the program even runs.
4. **No Explicit Pointers:** Eliminates segmentation faults and invalid memory corruption common in `C/C++`.

---

### 2.8 Secured
In `C` or `C++`, compiled programs run **directly on top of the Operating System** and can access memory via pointers—making them vulnerable to buffer overflows and unauthorized memory tampering.

In **Java**, programs run inside an isolated, protected sandbox environment called the **JRE (Java Runtime Environment)**:
* **JRE Sandbox Isolation:** Separates the Java app from direct OS memory.
* **Bytecode Verifier:** Inspects `.class` files before execution to ensure no illegal memory access or stack corruption exists.
* **ClassLoader Separation:** Keeps local classes isolated from untrusted network classes.
* **No Pointers:** Prevents external code from reading/overwriting arbitrary RAM addresses.

```mermaid
flowchart TB
    subgraph OS ["Operating System (Windows / Linux / macOS)"]
        subgraph JRE ["JRE (Isolated & Secure Sandbox)"]
            CL["ClassLoader"] --> BV["Bytecode Verifier"]
            BV --> APP["Running Java Application<br/>(No direct raw RAM/pointer access)"]
        end
    end
```

---

### Bonus Interview Features (Often Asked Alongside the 8 Core Features)

| Feature | Meaning & Practical Significance |
| :--- | :--- |
| **Multithreaded** | Built-in support for running multiple tasks concurrently inside a single program (sharing memory efficiently). |
| **High Performance** | Although bytecode is interpreted, the JVM's **JIT (Just-In-Time) Compiler** compiles frequently used code into fast native machine code at runtime. |
| **Distributed** | Designed for networked applications (HTTP APIs, sockets, RMI, microservices across servers). |
| **Dynamic** | Supports loading classes dynamically at runtime (even over a network) and inspecting objects at runtime. |

---

## 3. Key Comparisons (Interview Clarity)

### 3.1 Platform Independent vs. Architecture Neutral vs. Portable

| Term | Exact Meaning | Example |
| :--- | :--- | :--- |
| **Platform Independent** | Same compiled `.class` bytecode runs on any Operating System (Windows, Linux, Mac). | Compile `Demo.java` on Windows $\rightarrow$ run `Demo.class` on Linux. |
| **Architecture Neutral** | Language rules and primitive sizes never change across CPU architectures (32-bit vs. 64-bit). | `int` is **always 4 bytes** in Java (unlike `C/C++` where it can be 2 or 4 bytes). |
| **Portable** | Because Java is both platform-independent and architecture-neutral, you can move compiled code anywhere without recompiling or tweaking. | Shipping a `.jar` file to any cloud server and running it immediately. |

---

### 3.2 `C / C++` vs. `Java`

| Feature | C / C++ | Java |
| :--- | :--- | :--- |
| **Platform Dependency** | Platform-dependent (compiled `.exe` is OS-specific) | **Platform-independent** (`.class` bytecode runs anywhere with JVM) |
| **Pointers** | Explicit pointers supported (`*ptr`, `&var`) | **No explicit pointers** (uses safe object references) |
| **Memory Management** | Manual (`malloc`/`free`, `new`/`delete`) | **Automatic** (Garbage Collector) |
| **`int` Size** | Architecture-dependent (2 or 4 bytes) | **Architecture-neutral** (always 4 bytes) |
| **Multiple Inheritance (Classes)** | Supported in C++ (can cause Diamond Problem) | **Not supported via classes** (achieved cleanly via Interfaces) |
| **Operator Overloading** | Supported in C++ | **Not supported** for user-defined classes (only `+` is internally overloaded) |
| **Execution Environment** | Runs directly on the OS | Runs inside the **JRE** sandbox |

---

## 4. Practical Implementation in Eclipse

### 4.1 Existing Project Example: WORA in Action

Your Eclipse project (`JavaBaiscs`) already has a working Java program in the `Basics` package that demonstrates Java's simplicity and WORA workflow.

* **Package:** `Basics`
* **File:** `Demo.java`

```java
package Basics;

// Simple, readable class structure without pointers or header files (#include)
public class Demo {

	public static void main(String[] args) {
		System.out.println("Hello World!!");

	}

}
```

#### Step-by-Step Execution & WORA Meaning
1. Notice there are **no `#include <stdio.h>` headers**, **no pointers**, and **no manual memory cleanup**.
2. When Eclipse compiles `Demo.java`, it generates `Demo.class` (bytecode).
3. That single `Demo.class` file can be copied onto a Windows laptop, a MacBook, or an Ubuntu Linux server—and all three will output the exact same result:
```text
Hello World!!
```

---

### 4.2 Additional Program 1 – Created for Conceptual Understanding (Proving Architecture Neutrality)

* **Purpose:** Proves that Java's primitive data type sizes are strictly fixed and architecture-neutral across all machines (32-bit, 64-bit, Windows, Linux, macOS).
* **Package:** `features`
* **File:** `ArchitectureNeutralDemo.java`

```java
package features;

public class ArchitectureNeutralDemo {

	public static void main(String[] args) {
		// Java defines exact, fixed byte sizes for every primitive type across ALL platforms
		System.out.println("byte   size: " + Byte.BYTES + " byte(s)");
		System.out.println("short  size: " + Short.BYTES + " byte(s)");
		System.out.println("int    size: " + Integer.BYTES + " byte(s)");
		System.out.println("long   size: " + Long.BYTES + " byte(s)");
		System.out.println("float  size: " + Float.BYTES + " byte(s)");
		System.out.println("double size: " + Double.BYTES + " byte(s)");
		System.out.println("char   size: " + Character.BYTES + " byte(s)");
	}
}
```

#### Execution Flow & Output
* Each wrapper class (`Byte`, `Integer`, `Double`, etc.) exposes a constant `BYTES` showing the exact size allocated by the JVM specification.
```text
byte   size: 1 byte(s)
short  size: 2 byte(s)
int    size: 4 byte(s)
long   size: 8 byte(s)
float  size: 4 byte(s)
double size: 8 byte(s)
char   size: 2 byte(s)
```
* **Key Learning:** No matter which computer runs this code, `int` is always `4` bytes and `char` is always `2` bytes (Unicode).

---

### 4.3 Additional Program 2 – Created for Conceptual Understanding (Proving Robustness)

* **Purpose:** Demonstrates **Robustness**—how Java handles a runtime error gracefully via **Exception Handling** (`try-catch`) and manages memory safely without manual `free()`/`delete` calls.
* **Package:** `features`
* **File:** `RobustnessDemo.java`

```java
package features;

public class RobustnessDemo {

	public static void main(String[] args) {
		int totalMarks = 450;
		int subjects = 0; // Risky input that causes divide-by-zero

		// 1. Exception Handling prevents abrupt crash
		try {
			int average = totalMarks / subjects;
			System.out.println("Average: " + average);
		} catch (ArithmeticException e) {
			System.out.println("Handled safely: Cannot divide by zero!");
		}

		// 2. Automatic Memory Management (Garbage Collection)
		String temp = new String("Temporary Data");
		temp = null; // Object is now unreachable; Garbage Collector will reclaim its RAM automatically

		System.out.println("Program continued smoothly without crashing.");
	}
}
```

#### Execution Flow & Output
1. `totalMarks / subjects` triggers an `ArithmeticException` at runtime.
2. Instead of crashing the program or corrupting OS memory, the `catch` block intercepts the error safely.
3. Assigning `temp = null` leaves `"Temporary Data"` unreferenced—the JVM's Garbage Collector frees that memory automatically.
4. Execution continues normally to the final print statement:
```text
Handled safely: Cannot divide by zero!
Program continued smoothly without crashing.
```

---

## 5. Common Mistakes & Misconceptions

1. **Misconception: "The JVM is platform-independent."**
   * **Correction:** **Java code (Bytecode) is platform-independent; the JVM is platform-dependent.** Every OS needs its own tailored JVM installation.
2. **Misconception: "Architecture Neutral and Platform Independent mean the exact same thing."**
   * **Correction:** *Platform Independent* = `.class` runs on any OS. *Architecture Neutral* = primitive sizes and behavior stay fixed across 32-bit/64-bit hardware.
3. **Misconception: "Java has no pointers at all, so it cannot reference objects."**
   * **Correction:** Java uses **object references** internally, but does not expose **explicit pointer arithmetic** (`*ptr++`) to the programmer for security and robustness.
4. **Misconception: "Java is 100% Object-Oriented."**
   * **Correction:** Primitive types (`int`, `char`, `boolean`, etc.) and `static` members prevent Java from being *strictly* 100% pure OOP (unlike Smalltalk), though it is an Object-Oriented language in design.

---

## 6. Real-World Applications (Why Companies Choose Java)

* **Enterprise Backends & Banking (Scalability + Security):** Core banking platforms, payment systems, and enterprise APIs (Spring Boot) rely on Java's strong typing, exception handling, and JRE security.
* **Cross-Platform Cloud Deployment (WORA + Portability):** Developers build and test Java apps on Windows/macOS laptops and deploy the exact same `.jar` bytecode onto Linux cloud servers (AWS, Azure, GCP).
* **Android Mobile Ecosystem:** Android's core app model and SDKs were built around Java's OOP and robust memory management principles.
* **Big Data & Distributed Systems:** Frameworks like Apache Kafka, Hadoop, and Elasticsearch run on the JVM because of Java's multithreading and scalability.

---

## 7. Interview Questions & Answers

**Q1. Who developed Java, when, and who owns it today?**
> Java was developed in **1995** by **James Gosling** and his team at **Sun Microsystems**. Today, it is owned and maintained by **Oracle Corporation** (which acquired Sun Microsystems in 2010).

**Q2. What does WORA stand for, and how does Java achieve it?**
> **WORA** stands for **Write Once, Run Anywhere**. Java achieves it by compiling `.java` source code into platform-independent **Bytecode (`.class`)** using `javac`, which can then be executed on any operating system (Windows, Linux, macOS) using that OS's **JVM**.

**Q3. Is the JVM platform-independent or platform-dependent?**
> **The JVM is platform-dependent.** Each operating system and CPU architecture requires its own specific JVM implementation. Java *programs* (Bytecode) are platform-independent precisely because each OS has a custom JVM to translate that bytecode for its local hardware.

**Q4. How is "Architecture Neutral" different from "Platform Independent"?**
> * **Platform Independent** means the compiled `.class` bytecode can run across different operating systems without recompiling.
> * **Architecture Neutral** means the language's data type sizes and specifications remain identical across CPU architectures—for example, `int` is strictly **4 bytes** on both 32-bit and 64-bit machines, whereas in `C/C++` it varies by platform.

**Q5. Why is Java called a "Robust" language?**
> Robust means strong and reliable. Java achieves robustness through:
> 1. **Automatic Garbage Collection** (prevents memory leaks)
> 2. **Built-in Exception Handling** (`try-catch-finally` prevents abrupt crashes)
> 3. **Strong Compile-Time Type Checking**
> 4. **No Explicit Pointers** (prevents accidental memory corruption)

**Q6. How does Java ensure security during execution?**
> Unlike `C/C++` binaries that interact directly with the Operating System, Java applications execute inside an isolated sandbox called the **JRE**. The JVM's **Bytecode Verifier** validates code before running it, **ClassLoaders** isolate namespaces, and the absence of explicit pointers prevents unauthorized access to raw RAM.

**Q7. Is Java 100% Object-Oriented? Why or why not?**
> Technically, **no**. Java supports **8 primitive data types** (`byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`) which are not objects, and allows **`static`** members that work without creating an object. However, aside from those, everything in Java revolves around classes and objects.

**Q8. Why did Java remove pointers and operator overloading from C++?**
> Java removed **explicit pointers** because pointer arithmetic easily causes memory leaks, dangling pointers, and security vulnerabilities. It removed **user-defined operator overloading** to keep code simple, readable, and predictable across large teams.
# Topic 03: Java Structure, Source Files & Platform Independence

## 1. Anatomy of a Java Source File

> **Source File:** A plain text file containing human-readable high-level Java code. Every Java source file **must** be saved with the **`.java`** extension (for example, `Demo.java`).

### Strict Order of Sections Inside a `.java` File
The Java compiler enforces a strict top-to-bottom order inside any `.java` source file:

1. **`package` declaration** *(Optional — at most **1** per file; must be the very first non-comment statement)*
2. **`import` statements** *(Optional — **any number**; must come after `package` and before any class/interface/enum)*
3. **Top-level type declarations** *(At least **1** required — `class`, `interface`, or `enum`)*

```mermaid
flowchart TD
    F["Java Source File (Demo.java)"] --> P["1. package statement<br/>(Optional, max 1, always first)"]
    P --> I["2. import statements<br/>(Optional, any number)"]
    I --> T["3. Top-Level Components<br/>(class / interface / enum)"]
```

---

## 2. Top-Level Components of Java

Every Java program must wrap its code inside one of three top-level structures (nothing can exist freely outside them—unlike C or Python):

1. **`class`** *(Most common)* — Blueprint for creating objects and writing executable programs (`main()`).
2. **`interface`** — Pure contract specifying abstract behaviors that classes implement.
3. **`enum`** — Special type defining a fixed set of named constants (e.g., `MONDAY`, `TUESDAY`, `SUCCESS`, `FAILED`).

*(Modern Java Note: Java 14/16 introduced **`record`** as a concise top-level type for immutable data-carrier classes.)*

### Allowed Access & Non-Access Modifiers for Top-Level Types
A top-level `class`, `interface`, or `enum` can **only** use:
* **Visibility:** `public` **or** `default` *(package-private — no keyword written)*
* **Behavior (for classes):** `final` or `abstract`
* **Illegal at Top Level:** `private`, `protected`, and `static` are **NOT allowed** on a top-level class (they cause a Compile-Time Error).

---

## 3. Source File Naming & Multi-Class Rules (Interview Favorite)

Understanding how the filename relates to `public` and non-`public` classes is one of the most frequently tested Core Java rules.

### Rule 1: If a `public` class exists
* A `.java` file can have **at most ONE `public` top-level class** (or interface/enum).
* The filename **must strictly match** the `public` class name (including exact uppercase/lowercase spelling).
* *Violation:* Having `public class Demo` inside `Test.java` throws a **Compile-Time Error** (`class Demo is public, should be declared in a file named Demo.java`).

### Rule 2: If NO `public` class exists
* If all top-level classes in the file have `default` (package-private) visibility (no `public` keyword), the filename **does not have to match** any class name inside it.

### Rule 3: Multiple classes inside a single `.java` file
* A single `.java` file can contain **multiple top-level classes**, provided **at most one** of them is `public`.
* When compiled with `javac`, the Java compiler generates a **separate `.class` bytecode file for EVERY class** defined inside that `.java` file!

| Scenario Inside `Sample.java` | Valid or Compile-Time Error? | Generated `.class` File(s) |
| :--- | :--- | :--- |
| `public class Sample { }` | ✅ **Valid** | `Sample.class` |
| `public class Demo { }` | ❌ **CTE** (`Demo` must be in `Demo.java`) | None (compilation fails) |
| `class A { }` `class B { }` *(no `public`)* | ✅ **Valid** | `A.class`, `B.class` |
| `public class Sample { }` `public class Extra { }` | ❌ **CTE** (only one `public` type allowed) | None (compilation fails) |
| `class A { }` `public class Sample { }` | ✅ **Valid** | `A.class`, `Sample.class` |

---

## 4. Bytecode & How Platform Independence Works

Java is **not** platform-independent because of the JVM alone—it is platform-independent because of the **combination of Bytecode and platform-specific JVMs**.

### What is Bytecode?
> **Bytecode:** An intermediate, platform-independent, optimized binary instruction set generated by the Java Compiler (`javac`) and stored inside a `.class` file.

* Bytecode is **neither** human-readable source code **nor** native CPU machine code.
* Every `.class` file uses a standardized format (starting with the magic header `0xCAFEBABE`), so any JVM on any operating system can understand it.

### End-to-End Compilation & Execution Workflow

```mermaid
flowchart LR
    OS1["Developer Machine<br/>(e.g., Windows OS)"] --> SRC["Demo.java<br/>(High-Level Source Code)"]
    SRC -- "1. Compile: javac Demo.java" --> BC["Demo.class<br/>(Platform-Independent Bytecode)"]
    BC -- "2. Execute: java Demo" --> JVM1["Windows JVM"] --> W["Native Machine Code<br/>(Runs on Windows)"]
    BC -- "2. Execute: java Demo" --> JVM2["Linux JVM"] --> L["Native Machine Code<br/>(Runs on Linux)"]
    BC -- "2. Execute: java Demo" --> JVM3["macOS JVM"] --> M["Native Machine Code<br/>(Runs on macOS)"]
```

### Step-by-Step Lifecycle
1. **Write Source Code:** Save human-readable Java code in `Demo.java`.
2. **Compile (`javac Demo.java`):**
   * The **Java Compiler (`javac`)** checks syntax, data types, and language rules.
   * If zero compile-time errors exist, it creates `Demo.class` containing **Bytecode**.
3. **Execute (`java Demo`):**
   * You can copy `Demo.class` to Windows, Linux, or macOS.
   * Running `java Demo` invokes the local **JVM** on that OS, which loads `Demo.class`, verifies the bytecode, and translates it into native CPU instructions for that machine.

> **Real-World Analogy:**
> Think of **Bytecode (`.class`)** as a **PDF file**, and the **JVM** as a **PDF Reader app**.
> You create a PDF once on Windows and send it to a MacBook and an Android phone. The PDF file itself never changes (**platform-independent**), and each device opens it using its own OS-specific PDF Reader (**platform-dependent**).

---

## 5. Compilation (`javac`) vs. Execution (`java`) Commands

| Stage | Terminal Command | Input Expected | What Happens |
| :--- | :--- | :--- | :--- |
| **Compilation** | `javac Demo.java` | **Filename** *(with `.java` extension)* | Checks syntax & creates `Demo.class` bytecode file |
| **Execution** | `java Demo` | **Class name** *(NO `.class` extension)* | Starts JVM, loads `Demo.class`, and runs `main()` |
| **With Package** | `javac -d . Demo.java`<br/>`java Basics.Demo` | Package folder structure | `-d .` creates the `Basics/` folder; `java` runs using `packageName.ClassName` |

> **Java 11+ Modern Feature (Single-File Source Execution):**
> Starting in **Java 11**, you can run a single `.java` file directly with `java Demo.java` for quick testing. Behind the scenes, the JVM still compiles the file in memory before executing it—it does **not** skip compilation.

---

## 6. Practical Implementation in Eclipse

### 6.1 Existing Project Example 1: `package` + `public class` Structure

Your Eclipse project (`JavaBaiscs`) demonstrates the standard `package` + `public class` source structure where the filename strictly matches the `public` class name.

* **Package:** `Basics`
* **File:** `Demo.java`

```java
package Basics; // 1. Package declaration (must be first statement)

// 2. Public top-level class: filename MUST be Demo.java
public class Demo {

	public static void main(String[] args) {
		System.out.println("Hello World!!");

	}

}
```

#### Output
```text
Hello World!!
```

#### Key Learning
- Eclipse automatically puts `Demo.java` inside `src/Basics/` and compiles its bytecode into `bin/Basics/Demo.class`.

---

### 6.2 Existing Project Example 2: Top-Level `interface` Component

Your Eclipse project also demonstrates using **`interface`** (rather than `class`) as the top-level structure of a `.java` file, using `default` (package-private) visibility.

* **Package:** `abstraction`
* **File:** `Payment.java`

```java
package abstraction;

// Top-level structure is an 'interface' instead of a 'class'
interface Payment {

	void pay();// by default public and abstract.
}
```

#### Key Learning
- A `.java` file does not always have to declare a `class`—it can declare an `interface` (like `Payment.java`) or an `enum`. Notice also that `interface Payment` has no `public` keyword, so it is accessible only inside the `abstraction` package.

---

### 6.3 Additional Program 1 – Created for Conceptual Understanding (Top-Level `enum`)

* **Purpose:** Demonstrates the third top-level component in Java—an **`enum`** saved in its own `.java` file.
* **Package:** `structure`
* **File:** `Day.java`

```java
package structure;

// Top-level structure is an 'enum' representing fixed constant values
public enum Day {
	MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}
```

#### Key Learning
- Just like `class` and `interface`, an `enum` can be a standalone top-level file (`Day.java`), and when compiled with `javac`, it produces `Day.class`.

---

### 6.4 Additional Program 2 – Created for Conceptual Understanding (Multiple Classes in One `.java` File)

* **Purpose:** Demonstrates what happens when a single `.java` source file contains multiple top-level classes and which `.class` files `javac` generates.
* **Package:** `structure`
* **File:** `MultiClassDemo.java`

```java
package structure;

// Non-public helper class 1 -> compiles to HelperOne.class
class HelperOne {
	void greet() {
		System.out.println("Hello from HelperOne!");
	}
}

// Non-public helper class 2 -> compiles to HelperTwo.class
class HelperTwo {
	void greet() {
		System.out.println("Hello from HelperTwo!");
	}
}

// Only ONE public class allowed -> filename MUST be MultiClassDemo.java
public class MultiClassDemo {

	public static void main(String[] args) {
		HelperOne h1 = new HelperOne();
		HelperTwo h2 = new HelperTwo();

		h1.greet();
		h2.greet();
	}
}
```

#### Compilation & Execution Visualization
```mermaid
flowchart LR
    SRC["MultiClassDemo.java<br/>(1 Source File)"] -->|"javac -d . MultiClassDemo.java"| C1["HelperOne.class"]
    SRC -->|"javac"| C2["HelperTwo.class"]
    SRC -->|"javac"| C3["MultiClassDemo.class"]
```

#### Output
```text
Hello from HelperOne!
Hello from HelperTwo!
```

#### Key Learning
- **1 `.java` file $\neq$ 1 `.class` file!** One source file can produce **multiple `.class` files**—one for every class/interface/enum defined inside it.

---

## 7. Common Mistakes & Interview Traps

1. **Running `java Demo.class` instead of `java Demo`:**
   * **What happens:** Throws `Error: Could not find or load main class Demo.class` (`ClassNotFoundException` / `NoClassDefFoundError`).
   * **Why:** The `java` command takes a **fully qualified class name**, not a file extension. Passing `Demo.class` tells the JVM to look for a package named `Demo` containing a class named `class`.
2. **Putting `import` before `package`:**
   * **What happens:** Compile-Time Error (`class, interface, enum, or record expected`).
   * **Fix:** Always write `package` first, `import` second, and `class`/`interface`/`enum` third.
3. **Declaring two `public` classes in one `.java` file:**
   * **What happens:** Compile-Time Error (`class SecondClass is public, should be declared in a file named SecondClass.java`).
   * **Fix:** Keep at most one `public` top-level type per `.java` file (matching the filename), or split each `public` class into its own `.java` file.
4. **Marking a top-level class `private` or `static`:**
   * **What happens:** Compile-Time Error (`modifier private not allowed here`). Only **nested (inner) classes** can be `private`, `protected`, or `static`.
5. **Assuming a class with no `main()` won't compile:**
   * **Reality:** `javac` checks syntax, not `main()`. A file like `Payment.java` or `Book.java` compiles into `.class` bytecode cleanly! You only get a runtime error if you try to *execute* (`java Payment`) a class that lacks `main()`.

---

## 8. Interview Questions & Answers

**Q1. What are the three components used to create a top-level structure in Java?**
> `class`, `interface`, and `enum` *(plus `record` in modern Java 16+)*.

**Q2. What is the mandatory order of elements inside a Java source file?**
> 1. `package` statement *(optional, max one, must be first)*
> 2. `import` statements *(optional, any number)*
> 3. Top-level type declarations (`class`, `interface`, `enum`)

**Q3. What is Bytecode, and who creates it?**
> Bytecode is an intermediate, platform-independent, optimized binary instruction set generated by the **Java Compiler (`javac`)** after successfully compiling a `.java` source file. It is stored inside a `.class` file.

**Q4. Is the JVM platform-independent or platform-dependent?**
> **The JVM is platform-dependent.** Windows has its own JVM, Linux has its own JVM, and macOS has its own JVM. Java *programs* (Bytecode) are platform-independent precisely because each operating system has a custom JVM built to translate universal bytecode into native machine instructions for that specific hardware.

**Q5. What are the exact commands to compile and run a file named `Demo.java`?**
> * **Compile:** `javac Demo.java` *(requires the `.java` extension)*
> * **Execute:** `java Demo` *(uses the class name **without** the `.class` extension)*

**Q6. What happens if you run `java Demo.class` instead of `java Demo`?**
> The JVM throws `ClassNotFoundException` / `NoClassDefFoundError` (`Could not find or load main class Demo.class`), because the `java` launcher expects a **class name**, not a filename, and interprets `Demo.class` as a class named `class` inside a package named `Demo`.

**Q7. Can a single `.java` file contain more than one class? How many `.class` files will be created?**
> **Yes**, a single `.java` file can contain multiple top-level classes, as long as **at most one** of them is declared `public` (and the filename matches that `public` class). Upon successful compilation, `javac` creates **one `.class` file for every class** declared inside the source file.

**Q8. Can a Java source file have a name different from the class inside it?**
> **Yes, ONLY if that class is NOT `public`.** For example, `class A { }` can be saved inside `MyTest.java` and compiled with `javac MyTest.java` (which produces `A.class`). However, if the class is declared `public class A`, the filename **must** be `A.java`.

**Q9. Can a `.java` file be completely empty and still compile with `javac`?**
> **Yes!** An empty `.java` file compiles cleanly with zero errors—it simply produces **zero `.class` files** because no class, interface, or enum was declared inside it.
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

---

# 📌 Topic 14: Variable Scope & Shadowing Rules

## 1. Core Rule of Scope
> **Scope Rule:** We **cannot** declare two variables with the **same name** inside the **same scope** (`{ ... }`), which causes a **Compile-Time Error (CTE)**. However, a **local variable** inside a method *can* have the same name as a **global (class-level) variable**—this is called **Variable Shadowing**.

### Code & Memory Trace (From Notebook)
```java
public class Book {
    static int a; // Global (Static) Variable -> initialized to default 0 in Heap (SPA)

    public static void main(String[] args) {
        int a = 10;                  // Local Variable 'a' shadows Global 'a'
        System.out.println(a);       // Output: 10 (Local variable gets priority)
        System.out.println(Book.a);  // Output: 0  (Accessing Global variable via class name)

        { // Inner Block Scope Starts
            int b = 40;              // Local to this inner block { ... }
            System.out.println(a);   // Output: 10 ('a' is still in outer block scope)
            System.out.println(b);   // Output: 40 ('b' is inside its declared block)
        } // Inner Block Scope Ends -> 'b' is destroyed from Stack!

        // System.out.println(b);    // ❌ CTE: cannot find symbol 'b' (outside block scope)
    }
}
```

### Visual Scope Hierarchy

```mermaid
flowchart TB
    subgraph CLASS ["Class Scope: public class Book"]
        G["static int a = 0; (Global Scope — accessible everywhere in class)"]
        subgraph MAIN ["Method Scope: main()"]
            L1["int a = 10; (Shadows global 'a' inside main)"]
            subgraph INNER ["Inner Block Scope { ... }"]
                L2["int b = 40; (Exists ONLY inside this inner block)"]
            end
        end
    end
```

---

## 🎯 Topic 14 — Mock Interview Q&A Bank

**Q1. Why does `public static class Book` at the top level cause a Compile-Time Error?**
> Top-level classes in Java **cannot** be declared `static` (only nested/inner classes inside another class can be `static`). A top-level class can only use `public`, `default` (package-private), `final`, or `abstract`.

**Q2. If a global variable and a local variable have the exact same name `a`, which one gets printed when you write `System.out.println(a)`?**
> The **local variable** gets printed because it is closer to the executing method in Stack memory. To access the shadowed `static` global variable inside the same method, use `ClassName.a`.

**Q3. Can we declare a variable with the same name `b` in two separate sequential `{ ... }` blocks inside `main()`?**
> **Yes!** Once the first `{ int b = 40; }` block closes, `b` is destroyed from memory, so declaring `int b = 50;` in a subsequent block is completely valid. However, declaring `int b = 40;` inside an inner block when `int b = 10;` already exists in the enclosing `main()` block causes a **Compile-Time Error** (`variable b is already defined`).

---
---

# 📌 Topic 15: Logical Operators (`&&`, `||`, `!`) & Short-Circuiting

## 1. Core Concept
> **Logical Operators:** Operators used to combine two or more `boolean` conditions (relational expressions) to make complex decisions. Every logical operator **always returns a `boolean`** (`true` or `false`).

### The 3 Logical Operators in Java
1. **Logical AND (`&&`)** — Binary operator
2. **Logical OR (`||`)** — Binary operator
3. **Logical NOT (`!`)** — Unary operator

---

## 2. Logical AND (`&&`)
* Returns `true` **only when ALL conditions are `true`**.
* If **any one condition is `false`**, the entire result is `false`.
* **Short-Circuit Rule (`&&`):** If Condition 1 (`C1`) evaluates to `false`, Java **does NOT evaluate** Condition 2 (`C2`) because the final result is guaranteed to be `false` (`X` = skipped/ignored).

### Truth Table (`&&`)

| Condition 1 ($C_1$) | Condition 2 ($C_2$) | Final Result ($R$) | Evaluation Note |
| :---: | :---: | :---: | :--- |
| `true` (`T`) | `true` (`T`) | **`true` (`T`)** | Both must be checked |
| `true` (`T`) | `false` (`F`) | **`false` (`F`)** | $C_1$ is true, so $C_2$ is checked |
| `false` (`F`) | `X` *(Not Evaluated)* | **`false` (`F`)** | **Short-circuited!** $C_2$ is skipped |

### Code Examples (From Notebook)

**Example 1: Largest of 3 Numbers using `&&` and Ternary Operator**
```java
class LargestOfThree {
    public static void main(String[] args) {
        int a = 10, b = 20, c = 30;

        String res = (a > b && a > c) ? (a + " is greater") :
                     (b > c)          ? (b + " is greater") : (c + " is greater");

        System.out.println(res); // Output: 30 is greater
    }
}
```

**Example 2: Mobile Purchase Filter (Budget + Brand + Color)**
```java
class MobilePurchase {
    public static void main(String[] args) {
        // Customer Requirements
        int budget = 10000;
        String brandExpected = "Poco";
        String colorExpected = "Black";

        // Available Mobile Details
        int priceOfMobile = 7000;
        String brandOfMobile = "Poco";
        String colorOfMobile = "Blue";

        String res = (priceOfMobile <= budget &&
                      brandOfMobile.equals(brandExpected) &&
                      colorOfMobile.equals(colorExpected))
                      ? "Eligible to buy" : "Not eligible to buy";

        System.out.println(res); // Output: Not eligible to buy (Color is Blue, not Black)
    }
}
```
*(Interview Best Practice: While `==` compares memory references for `String`, always use `.equals()` in real-world Java code to compare `String` text content!)*

---

## 3. Logical OR (`||`)
* Returns `true` if **AT LEAST ONE condition is `true`**.
* Returns `false` **only when ALL conditions are `false`**.
* **Short-Circuit Rule (`||`):** If Condition 1 (`C1`) evaluates to `true`, Java **does NOT evaluate** Condition 2 (`C2`) because the final result is guaranteed to be `true` (`X` = skipped/ignored).

### Truth Table (`||`)

| Condition 1 ($C_1$) | Condition 2 ($C_2$) | Final Result ($R$) | Evaluation Note |
| :---: | :---: | :---: | :--- |
| `true` (`T`) | `X` *(Not Evaluated)* | **`true` (`T`)** | **Short-circuited!** $C_2$ is skipped |
| `false` (`F`) | `true` (`T`) | **`true` (`T`)** | $C_1$ is false, so $C_2$ is checked |
| `false` (`F`) | `false` (`F`) | **`false` (`F`)** | Both are false |

### Code Example (From Notebook — Color Preference)
```java
class ColorChoice {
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
* It is a **Unary Operator** (works on a single `boolean` operand).
* Used to **negate (invert)** boolean data (`true` becomes `false`, and `false` becomes `true`).
* **Syntax:** `!(boolean_expression)`

### Truth Table (`!`)

| Input ($C_1$) | Output (`!C_1`) |
| :---: | :---: |
| `true` (`T`) | **`false` (`F`)** |
| `false` (`F`) | **`true` (`T`)** |

### Code Example (From Notebook)
```java
class NotOperatorDemo {
    public static void main(String[] args) {
        String color1 = "Black";
        String availableColor = "Red";

        String res = !(color1.equals(availableColor)) ? "Ready to buy" : "Not ready to buy";

        System.out.println(res); // Output: Ready to buy (!(false) -> true)
    }
}
```

---

## 🎯 Topic 15 — Mock Interview Q&A Bank

**Q1. Why are `&&` and `||` called "Short-Circuit" Logical Operators?**
> Because Java stops evaluating the remaining conditions as soon as the final outcome is certain:
> * In `C1 && C2`, if `C1` is `false`, `C2` is skipped.
> * In `C1 || C2`, if `C1` is `true`, `C2` is skipped.
> This improves performance and prevents runtime errors like `NullPointerException` (e.g., `if (str != null && str.length() > 0)`).

**Q2. What is the difference between Logical AND (`&&`) and Bitwise AND (`&`) when used with booleans?**
> * `&&` **short-circuits**: if the left side is `false`, the right side is never executed.
> * `&` **does NOT short-circuit**: it always evaluates both sides, even if the left side is already `false`.

**Q3. Can we apply Logical Operators (`&&`, `||`, `!`) to integers like `10 && 20` or `!5` in Java?**
> **No.** Unlike C/C++, Java strictly requires `boolean` operands for logical operators. Writing `10 && 20` or `!5` causes a **Compile-Time Error**.

---
---

# 📌 Topic 16: Operator Practice Lab (8 Ternary & Logical Programs)

Here are complete, runnable solutions for all **8 practice problems** listed on your notebook page using **only operators** (no `if-else`).

### 1. Check Whether a Number is Positive, Negative, or Zero
```java
class CheckSign {
    public static void main(String[] args) {
        int num = -15;
        String res = (num > 0) ? "Positive" : (num < 0) ? "Negative" : "Zero";
        System.out.println(num + " is: " + res);
    }
}
```

### 2. Check Whether a Number is Even or Odd (or Zero)
```java
class CheckEvenOdd {
    public static void main(String[] args) {
        int num = 24;
        String res = (num == 0) ? "Zero" : (num % 2 == 0) ? "Even" : "Odd";
        System.out.println(num + " is: " + res);
    }
}
```

### 3. Check Whether a Person is Eligible to Vote or Not
```java
class VoteEligibility {
    public static void main(String[] args) {
        int age = 19;
        String res = (age >= 18) ? "Eligible to Vote" : "Not Eligible to Vote";
        System.out.println(res);
    }
}
```

### 4. Check Whether a Student Passed or Failed (`marks >= 35` AND `attendance > 60%`)
```java
class StudentResult {
    public static void main(String[] args) {
        int marks = 42;
        double attendance = 75.5;

        String res = (marks >= 35 && attendance > 60.0) ? "Passed" : "Failed";
        System.out.println("Result: " + res);
    }
}
```

### 5. Check Whether a Given Number is Present in Range `10` to `100`
```java
class RangeCheck {
    public static void main(String[] args) {
        int num = 55;
        String res = (num >= 10 && num <= 100) ? "Present in range 10 to 100" : "Out of range";
        System.out.println(res);
    }
}
```

### 6. Find the Smallest Number Among 3 Numbers
```java
class SmallestOfThree {
    public static void main(String[] args) {
        int a = 45, b = 12, c = 29;
        int smallest = (a < b && a < c) ? a : (b < c) ? b : c;
        System.out.println("Smallest number is: " + smallest);
    }
}
```

### 7. Check Whether a Character is Uppercase, Lowercase, Digit, or Special Character
```java
class CharacterType {
    public static void main(String[] args) {
        char ch = '@';

        String res = (ch >= 'A' && ch <= 'Z') ? "Uppercase Alphabet" :
                     (ch >= 'a' && ch <= 'z') ? "Lowercase Alphabet" :
                     (ch >= '0' && ch <= '9') ? "Digit" : "Special Character";

        System.out.println("'" + ch + "' is a: " + res);
    }
}
```

### 8. Employee Salary Increment (`experience > 4` → `+20,000`, else `+10,000`)
```java
class SalaryIncrement {
    public static void main(String[] args) {
        double salary = 50000;
        int experience = 5;

        salary += (experience > 4) ? 20000 : 10000;

        System.out.println("Updated Salary: " + salary); // Output: 70000.0
    }
}
```

---
---

# 📌 Topic 17: Methods, Modifiers & Return Types

## 1. What is a Method?
> **Method:** A named block of instructions written inside a class to perform a specific task. Methods enable **code reusability** (write once, call any number of times).

### Method Syntax & Anatomy
```java
// <--------- Method Header ---------> <---- Method Signature ---->
   public          static      void     printDetails(int id)      {
       // Method Body / Implementation
       return; // Optional for void, mandatory for specific return types
   }
```

### 3 Strict Rules for Creating Methods
1. A method **must always** be created inside a `class` (or `interface`/`enum`).
2. We **cannot** create a method inside another method (nested methods are illegal in Java; we can only *call* one method from another).
3. We can create **any number of methods** inside a single class.

---

## 2. Modifiers in Java
> **Modifiers:** Reserved keywords that define the **accessibility** and **behavior** of class members (classes, variables, methods, constructors).

```mermaid
flowchart TD
    MOD["Java Modifiers"] --> ACC["1. Access Modifiers<br/>(Control Visibility)"]
    MOD --> NONACC["2. Non-Access Modifiers<br/>(Control Behavior)"]
    ACC --> A1["public"]
    ACC --> A2["protected"]
    ACC --> A3["default (package-private — no keyword)"]
    ACC --> A4["private"]
    NONACC --> NA1["static"]
    NONACC --> NA2["final"]
    NONACC --> NA3["abstract"]
    NONACC --> NA4["synchronized, transient, volatile, native"]
```

---

## 3. Return Type of a Method
> **Return Type:** A data type specified in the method header that tells the compiler and caller **what type of data** the method will send back once its execution finishes.

### The 3 Categories of Return Types
1. **Primitive Return Type:** Returns a single primitive value (`int`, `double`, `char`, `boolean`, etc.).
2. **Non-Primitive Return Type:** Returns an object reference (`String`, `Book`, `Scanner`) or an Array (`int[]`).
3. **`void` (No Return Value):** Indicates the method performs an action (like printing) and returns **no data** back to the caller.

### Rules of the `return` Statement
* Used to return a value and **immediately terminate (exit)** the method execution.
* Any statement written directly after `return;` inside the same block becomes an **Unreachable Statement** (Compile-Time Error).

---

## 4. Classification of Methods

```mermaid
flowchart TD
    METH["Types of Methods"] --> BY_ARG["Based on Arguments"]
    METH --> BY_MOD["Based on Modifiers"]
    BY_ARG --> ARG1["1. No-Argument Method<br/>void sum()"]
    BY_ARG --> ARG2["2. Parameterized Method<br/>void add(int a, int b)"]
    BY_ARG --> ARG3["3. Variable-Argument (Varargs) Method<br/>void printAll(int... nums)"]
    BY_MOD --> MOD1["Static vs. Non-Static Method"]
    BY_MOD --> MOD2["Concrete (Complete) vs. Abstract (Incomplete) Method"]
    BY_MOD --> MOD3["Final Method"]
```

---

## 🎯 Topic 17 — Mock Interview Q&A Bank

**Q1. What is the difference between Method Header and Method Signature?**
> * **Method Signature** = `MethodName(ParameterTypes)` (e.g., `add(int, int)`). The compiler uses the signature to uniquely identify methods during overloading.
> * **Method Header** = `Modifiers + ReturnType + MethodSignature` (e.g., `public static int add(int a, int b)`).

**Q2. Can we define a method inside `main()`?**
> **No.** Java does not allow nested methods. Every method must be declared directly inside the class body `{ ... }`, and then invoked from `main()` or another method.

**Q3. Can a `void` method contain a `return;` statement?**
> **Yes!** A `void` method cannot return a *value* (like `return 10;`), but it can use an empty `return;` statement to exit the method early based on a condition.

**Q4. Name all 4 Access Modifiers in Java.**
> `public`, `protected`, `default` (when no keyword is written), and `private`. *(Note: `default` is not written as a keyword for access control; omitting the modifier makes it package-private.)*

---
---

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