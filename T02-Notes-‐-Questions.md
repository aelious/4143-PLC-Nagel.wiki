## Study Guide Questions

***

1. Why are programming languages essential in technology and computer science?

* They enable us to communicate with computers, create software, and drive innovation.

***

2. Which programming languages are crucial for data analysis and machine learning? 

* Python, R, Java, SQL, Scala, Julia

***

3.	What is the role of programming languages in web development?

* They provide the tools and frameworks necessary to build dynamic, feature-rich, interactive websites and web applications.

***

4.	What drives innovation in the field of programming languages? 

* New languages that are developed to address specific needs or take advantage of emerging technologies directly promote innovation.

***

5.	What opportunities arise from proficiency in programming languages? 

* Career opportunities and logic-based problem solving.

***

6.	Know the difference between a syntax error vs a semantic (logic) error? 

* Syntax error is an issue with the format or ‘grammar’ of your code. It will ALWAYS throw an error. Semantic errors may or may not trigger an error when running, however they will usually lead to incorrect outcomes from your code.

***

7.	What could be the result of a semantic error in your code? 

* Depending on the language, a semantic error could either throw an error or generate an inaccurate result.

***

8.	Think about statically typed languages and what they give us vs dynamically typed languages. 

* Statically typed languages provide better safety when it comes to semantic errors as they are less flexible and far stricter than dynamically typed languages, however they generally take more time to develop.

***

9.	Discuss the relationship between syntax and semantics in programming languages and why both are crucial for writing reliable and functional software. 

* Syntax is the grammar of code while semantics is the underlying logic of the code. Both are responsible for correctness of code and are equally responsible for generating appropriate outputs.

***

10.	In compiled languages, what is the role of a compiler? 

* The compiler translates the language into machine code.

***

11.	What languages are known as cross-platform portability due to the lack of a separate compilation step? 

* Interpreted languages are considered highly portable due to the lack of compilation.

***

12.	What is a major advantage of interpreted languages over compiled languages? 

* The major advantage of interpreted languages over compiled languages is their portability. They are easily used cross-platform and generally take less time to develop as well.

***

13.	What optimizations might a compiler perform? 

* A compiler can optimize the resources used on a program, including management of physical hardware and better allocation of memory.

***

14.	Which virtual machines use Just-In-Time compilation for performance? 

* JVM (Java Virtual Machine) and CLR (Common Language Runtime)

***

15.	Compiled languages like ____________  are preferred for ____________  applications. 

* [Go (Golang) and C++], [performance-critical]

***

16.	Interpreted languages such as ____________  are often used for their ____________. 

* [Python and Perl], [portability and ease of development].

***

17.	Briefly explain the difference between semantic errors and syntax errors in the context of compiled versus interpreted languages. 

* Semantic errors in both compiled and interpreted languages can look similar and lead to incorrect outputs. Syntax errors on the other hand will be displayed differently depending on the implementation. For example, compiled programs will display every syntax error upon attempted compilation. Interpreted programs, on the other hand, will only display the first syntax error detected, as the interpreter only processes one line at a time. This leads to a frustrating debugging process in which each error must be fixed one at a time.

***

18.	In statically typed languages, what is required for variables? 

* A data type is required for statically typed language variables. Depending on the language, this must be explicitly stated or determined by the compiler, however the variable MUST have a data type.

***

19.	What does dynamic typing prioritize over static typing? 

* Dynamic typing prioritizes ease of development and more flexibility over static typing. This way of typing utilizes late binding, in which the variable type is resolved at runtime and the type may change over the duration of the program’s execution.

***

20.	Static and Dynamic typing do checks when respectively? 
* Static typing is checked at compile time while dynamic typing is checked at runtime.

***

21.	In a weakly typed language, you can ____________. In a strongly typed language, you cannot ____________. 

* [Perform implicit type conversions], [Perform implicit type conversions]

***

22.	Explain in your own words what the difference is between static typing and dynamic typing. 

* Static typing is strict and allows very little flexibility in terms of changing existing variables data types. Once a variable is declared, its type may not be altered. Dynamic typing, on the other hand, allows far greater flexibility during both declaration and computations using the variables. For instance, you can change an int to a float in dynamically typed languages and you can alter data sets in ways that aren’t allowed in static typing.

***

23.	Which of the following code samples is an example of procedural programming? In terms of programming paradigms, how would you classify this 
code? 

* Procedural programming will emphasize an explicit procedure using functions to facilitate the procedure. It will have limited use of objects/classes and focus on algorithms instead.

***

24.	Given a code snippet identify if it is imperative or procedural or OOP. 

* Imperative: use of logical steps to solve a problem. Heavy use of control flow statements (loops/conditionals). Procedural: use of logical steps to solve a problem with heavy focus on functional programming to perform these tasks. Typically, will have a main routine calling subroutines. OOP: Focus on splitting portions of the problem into modifiable objects and classes. Use of OOP concepts such as inheritance, polymorphism, and encapsulation.

***

25.	What is the main characteristic that differentiates procedural programming from imperative programming? 

* While both procedural and imperative programming use logic-based steps to complete tasks, procedural programming places a heavy emphasis on using procedures (routines & subroutines) to solve problems.

***

26.	What are attributes in Python? 

* Attributes are values associated with an object. They represent characteristics and properties of an object. These can be instance attributes or class attributes.

***

27.	How do you write a function with annotated parameters in Python? 

`
def add_numbers(x: int, y: int) -> int:
    """
    Add two numbers and return the result.

    Parameters:
    - x (int): The first number.
    - y (int): The second number.

    Returns:
    int: The sum of x and y.
    """
    return x + y

# Accessing function annotations
print(add_numbers.__annotations__)
`

***

28.	What are annotations in Python primarily used for? 

* Annotations are used to provide metadata about a function. They can specify its usage and associated parameters and return values. 

***

29.	What is the purpose of a decorator in Python? 

* A decorator is a type of function that can modify another function or method. Example:  

***

30.	What is reflection in programming languages primarily used for? 

* Introspection, dynamic operation, flexibility/generalization, and debugging. They allow for a program to inspect and modify its own data using information determined at runtime/compile time.

***

31.	Which Python function would you use to check if an object has an attribute? 

* hasattr(object, attr)

***

32.	In Python, how can you get a list of all function objects in a module? 

*  

***

33.	What is the purpose of the doc attribute in Python classes and functions? 

* The doc attribute provides the docstring of a module/class/method/function. It can be accessed by using func.__doc__ or help(func)

***

34.	What does dynamic typing prioritize over static typing? 

* Dynamic typing prioritizes flexibility and ease of development.

***

35.	Is it possible for a single programming language to support multiple programming paradigms? Give examples of paradigm and language. 

* Yes. An example of this is found in C++, which provides functionality for OOP, procedural programming, generic programming, and functional programming.

***
