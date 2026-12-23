- An Exception is an unwanted or unexpected condition which disturbs our normal flow of execution.
- Example:- 
	- Corona Exception. 
	- LockDown Exception.
- Once Exception occured remaining part of program will not be executed.
- So it is our responsibilty to haandle the exception.
- Exception handling doesn't means we are resolving an exception, it is just like providing an alternate solution so that even though exception occurs our program should work properly.

---
# Exeception hierarchy.

### Hierarchy of Java Exceptions

```mermaid
flowchart TD
    T[Throwable] --> EX[Exception]
    T --> ER[Error]

    EX --> IO["I/O Exception"]
    EX --> SQL["SQL Exception"]
    EX --> CNF["ClassNotFound Exception"]
    EX --> RE["Runtime Exception"]

    RE --> AE["Arithmetic Exception"]
    RE --> NPE["NullPointer Exception"]
    RE --> NFE["NumberFormat Exception"]
    RE --> IOOB["IndexOutOfBound Exception"]

    IOOB --> AIOOB["Array IndexOutOfBound"]
    IOOB --> SIOOB["String IndexOutOfBound"]

    ER --> SOE["Stack Overflow Error"]
    ER --> VME["Virtual Machine Error"]
    ER --> OOME["Out of Memory Error"]

    %% Styling to match the image
    style T fill:#4a7ebb,stroke:#2c4d75,color:#ffffff,stroke-width:2px
    style EX fill:#c0392b,stroke:#78281f,color:#ffffff,stroke-width:2px
    style ER fill:#7fb3d5,stroke:#2980b9,color:#ffffff,stroke-width:2px
```

- It depends on hierarchy exceptions are divided into two types:-
1. Checked Exception (Compile Time Exception).
2. Unchecked Exception (RunTime Exception).

> [!note] Note
> Exception will occur in RunTime Only.

> [!note] Note
> The Exception Classes who are directly child of Exception class, they are Checked Exception on the other hand the Child of RunTime Exception, they are UnChecked Exception.
> 

# Checked Exception.
- Exceptions which are Checked ( Identified or FoundOut ) during compile time by compiler, such type of exceptions are called has Checked Exceptions. 
- Checked Exceeptions are also called has Compile Time Exceptions.
- Example.
	- ClassNotFoundException
	- IOException
	- SQLException
	- InterruptedException
	- ParseException
	- 
---
# UnChecked Exception.
-  Exception which are Checked during runtime or execution time, such type of exceptions are called as Unchecked Exception.
- In Case of UnChecked Exception our program wiill atleast Compile's Succcessfully.
- UnChecked Exceptions are also called as RunTime Exceptions.
- RunTime Exception class is the super class for all UnChecked Exception Classes.
- Example:-  
	- NullPointerException
	- ArithmeticException
	- ArrayIndexOutOfBoundsException
	- StringIndexOutOfBoundsException
	- ClassCastException

---
