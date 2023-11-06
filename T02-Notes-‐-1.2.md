# T02 Notes

## 1.2 - Syntax versus Semantics

- Syntax is strict structure of code. If syntax is off, the code will not run properly and likely throw errors. 
- Syntax is so precise that errors are easy to find and fix. Typically, you will receive an error code that can be followed to find any syntactic errors.
- Semantics is the logic and design idea behind the code. It is the meaning and thought process followed to form the overall flow of the program.
- Semantics errors are trickier to fix. If your program compiles but does not produce the expected result, it can be much harder to trace and find the point of error. Typically, this requires a deep dive into the code and close analysis to find a logic flaw.
- Semantics errors can also cause compile errors. In the case of adding an integer and a string, while some languages may allow this, most will not and will throw an error. In this case, the semantics are wrong, and you can follow the error to rectify the mistake.
- In statically typed languages like Go, the boundary between semantics and syntax blurs. Things that might syntactically be appropriate may still not semantically follow credible logic patterns.


### Examples of Syntax:

- Comment blocks
- Operators
- Control structures (loops/conditionals)
- Variables and Data Types
- Function/Method Definitions
- Array/List Creation
- **ANYTHING THAT MUST BE TYPED OUT IN A SPECIFIC WAY**

### Examples of Semantics:
- Languages that use strict typing of variables
- Scope
- Intention of specific statements
- Function Usages: definition, call instances, return values.
- Concurrency expectations
- **ANYTHING THAT IS EXPECTED FROM YOUR CODE**

[1.2 Lecture](https://github.com/rugbyprof/4143-PLC/blob/main/Lectures/02_Intro-Programming-Languages/1.2-Syntax-Vs-Semantics.md)