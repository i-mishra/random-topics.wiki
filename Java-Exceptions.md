# Exceptions
An exception is an unwanted or unexpected event, which occurs during the execution of a program, that disrupts the normal flow of the program's instructions. If an exception is not handled in the application, then it will propagate to JVM and JVM will usually terminate the program itself. In reality, most applications should recover from pretty much any exception (checked/unchecked). The action/transaction that failed should be aborted but the application has to stay alive and be ready to serve the next action/transaction.

"Error" is for things that should never be caught (VM has a peanut allergy and someone dropped a jar of peanuts on it)
"RuntimeException" is for things that the programmer did wrong (programmer walked off the end of an array)
"Exception" (except RuntimeException) is for things that are out of the programmer's control (disk fills up while writing to the file system, file handle limit for the process has been reached and you cannot open any more files)

# Checked Vs Unchecked Exceptions:
![exception](https://github.com/i-mishra/random-topics/assets/59416083/5c631115-aa8b-47e3-ba35-8456d46ea189)

Checked exceptions (or compile-time exceptions) are a set of exceptions that the compiler is programmed to detect/check. Usually these exceptions are not because of coding mistakes but due to conditions outside the control of the code (IOExcption, FileNotFoundException, ClassNotFoundException etc). Compiler forces the developer to acknowledge and handle these exceptional conditions either using try-catch block or throws keyword.

There are exceptions that arises not because of external conditions but due to bad coding. Compiler is not programmed to check for such exceptions (as it may happen too often), but the programmers are supposed not to hit these scenarios. If these exceptional conditions are hit, program is not suppose to recover (as programmer has coded it wrong). Such exceptions are called unchecked exceptions (or runtime exceptions).
Note: "Errors" are not "Exception". All Errors are unchecked. E.g OutOfMemmryError

### Checked Exception
- are checked by compiler at compile time
- exceptional conditions that are out of the control of the program but can be anticipated during development
- a method must either handle the exception or it must specify the exception using throws keyword
- many programmers hate checked exceptions because they're forced to deal with APIs that overuse them or incorrectly specify checked exceptions (instead of unchecked exceptions) as part of their contracts

### Unchecked Exception
- the occurrences are not checked by the compiler
- indicates programming errors
- you are not forced by compiler to use try-catch blocks or "throws" keyword in method signature
- e.g. NullPointerException, ArithmeticException, IndexOutOfBoundsException etc. 
- except Error and RuntimeException, everything else under throwable is checked
	
### Controversy
There is a section of programmers which loves the checked exception, as it provides them a flexible ways to handle the bad scenarios at different levels. However, there is another section that hate checked exceptions for following reasons:
- It clutter the client implementation by forcing them to use try-catch or throws
- It tempts them to catch and bury/swallow the exception (happens to lazy programmers)
- In a way, checked exceptions are not really exceptions but they are API alternative return values

# Exception handling best practices:
- Throw the exception only if it is not possible to handle them inside method. Method should first try to handle it as soon as it encounters. 
- While defining and exception (by extending any of the exception classes) if a client can reasonably be expected to recover from an exception, make it a checked exception. If a client cannot do anything to recover from the exception, make it an unchecked exception. 
- Since compiler does not require methods to catch or to specify runtime exceptions or errors, programmers may get tempted to write code that throws only runtime exceptions or to make all their exception subclasses inherit from RuntimeException. This is a harmful practice.
- Though unchecked exceptions are not checked by compiler, programmer should very carefully handle/catch such exceptions.
- Handling or re-throwing the exceptions using try-catch/throw/throws keyword is mandatory only for checked exceptions. Unchecked exceptions from an API are not mandatory to be handled/re-thrown by its client implementer. 
 
# Q&A:
- **Errors vs Exceptions?** =>
  - Error: An Error indicates serious problem that a reasonable application should not try to catch/handle. E.g. OutOfMemory Error
  - Exception: Exception indicates conditions that a reasonable application might try to catch/handle. E.g. NullPointerException
- **Why not specify all the runtime exceptions too in method signature?** => Runtime exceptions can occur anywhere in a program and in a typical program can be very numerous. Having to add runtime exceptions in every method declaration would reduce a program's clarity. Thus, the compiler does not require that you catch or specify runtime exceptions (although you can). 
- **Should we make our exceptions checked or unchecked?** => If a client can reasonably be expected to recover from an exception, make it a checked exception. If a client cannot do anything to recover from the exception, make it an unchecked exception.
