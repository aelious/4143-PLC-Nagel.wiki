# T02 Notes

## 1.4 - Static versus Dynamic

### Static typing:
- Type is checked at compile-time.
- Requires explicit type declarations.
- Emphasis on error detection and type safety.
- Go counts as static typing despite having potential implicit declarations of variables. These variables are still typed by the compiler.
- Minimizes risk of run-time errors caused by type mismatches.
- Examples: C, C++, C#, Java, Rust, and Go

### Dynamic Typing:
- Type is checked at run-time.
- Verifies the data type as the code is executed.
- Allows variables to change their data type implicitly during execution.
- Errors are detected at run-time. This may lead to exceptions or run-time errors.
- Added flexibility and quick development cycles.
- Examples: Python, Ruby, JS, PHP, Perl

### Type Safety:
- Type safety: Variance in functions and methods being usable/unusable on certain types, like IsNullOrEmpty() on an integer in C#
- Strong type checking: Checks permission of data types (type safety) to use given funcs/methods at compile time. You cannot add an integer to a string for example. Can be compiled or interpreted languages based on the language’s constraints.
- Weak type checking: Check happens at runtime by throwing an exception. More permissive in how different data types may interact with each other. Can be compiled or interpreted languages based on the language’s constraints.

[1.4 Lecture](https://github.com/rugbyprof/4143-PLC/blob/main/Lectures/02_Intro-Programming-Languages/1.4-Static-Vs-Dynamic.md)