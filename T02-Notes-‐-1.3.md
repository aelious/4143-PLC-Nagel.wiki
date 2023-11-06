# T02 Notes

## 1.3 - Compile versus Interpret

Compiled languages and interpreted languages are 2 separate approaches to executing code.
### Compiled:
- Code is translated by a compiler into machine language before execution.
- Works on the entire program at once.
- They are generally faster and more efficient than interpreted languages but are less portable.
- Examples of compiled languages: C, C++, GoLang
- **Advantages**: High-performance, optimized via compiler, generally faster than interpreted code.
- **Disadvantages**: Recompilation required for various platforms. Requires strict understanding of syntax and limitations. Requires more memory because the object code must reside in memory. Difficult to debug.

***

### Interpreted:
- Code is executed directly by an interpreter.
- Works on one line/statement at a time.
- More portable but slower execution than compiled code.
- Examples of interpreted languages: Python, Perl, Ruby
- **Advantages**: Portable, does not require recompilation based on platform, only requires an available interpreter. Does not require additional memory to execute. Easy to debug.
- **Disadvantages**: Slower than compiled code on average. 

***

### Combination:
- Code gets compiled into byte code and is then run by a virtual machine which is usually a software-based interpreter.
- Can run on any platform since the VM is already configured.
- Examples of combo languages: C# and Java
- Java uses the JVM (Java VM) and C# uses the CLR (Common Language Runtime)
- **Advantages**: The VMs contain a large array of tools for performance optimization, monitoring, and industry-grade deployments. VMs support multiple languages.
- Note: Python also uses a virtual machine to compile its code into bytecode that will be executed by the PVM, however it doesn’t utilize JIT compilation and is therefore much slower than the alternatives.


***


### Metrics:
- **Execution Method**: The way code is executed. 

>Compiled: Translated into machine code.

>Interpreted: Executed one line at a time by an interpreter.


- **Portability**: Availability across different platforms. 
>Compiled: Poor portability as code is designed for specific CPU architecture.

>Interpreted: Overall great portability depending on the platform’s available software.
- **Development Speed**: How quickly you can generally develop in a certain language. 
>Compiled: Generally, is very strict which takes extra time to write, and requires adequate maintenance of system resources.

>Interpreted: Offers quick development as there is no need for compilation or maintenance of resources.
- **Performance**: The amount of useful work that can be accomplished in terms of speed and resources required. 
>Compiled: Allows for better performance since code is pre-compiled, less work to do at run-time.

>Interpreted: Far slower than compiled code as it requires interpretation at run-time.
- **Debugging**: How easy it is to trace and rectify errors in code. 
>Compiled: More difficult to find semantic-based errors as they will generally be allowed to compile.

>Interpreted: Semantic-based errors may be easier to spot when typing is determined at runtime as the interpreter will be able to detect that there is a clear point of derailment with type mismatches.



[1.3 Lecture](https://github.com/rugbyprof/4143-PLC/blob/main/Lectures/02_Intro-Programming-Languages/1.3-Compile-Vs-Interpret.md)