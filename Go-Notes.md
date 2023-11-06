This file is just going to have my GoLang notes, I'm uploading them to keep all of the Go stuff in one place and to reference changes in the future. If you're struggling with any of this stuff, feel free to reach out.

### Getting Started:
- [Download Go](https://go.dev/doc/install)
- Ensure proper installation by entering this in the terminal: go version
- Download proper plugins if using VS Code. Switch to VS Code if not using VS Code.

### Running a program in Go:
- You have 2 options for running go files. 
1. Compile code and create an executable:
- From the command line inside the code directory run:
`go build fileName.go`
- After the executable is created run:
`fileName.exe`

2.  Run code without creating an executable:
- From the command line inside the code directory run:
`go run fileName.go`

### Packages
- Packages are like libraries in Go. They group similar functions under one umbrella. A package name is required for EVERY .go file. 
- An executable file requires a package name of main. This signals to the compiler that the code is intended to be executed.
- Packages are declared at the start of the file.
- Check other page for better descriptions
- Syntax:
```
package main
```
- Fmt is an I/O formatting package! To use its available functions, you must include it with an import statement. You can also group multiple imported packages in one statement!
- Syntax:

```
import {

  "fmt"

  "os"
}
```

### Variables
- Variables in Go do not require explicit typing if being assigned a value, otherwise they do require a type.
- Example:
```
myVarOne := 5 // This is OK! Assigns 5 to myVar and automatically assigns a type via implicit typing. Note the operator := implies implicit typing!
myVarTwo      // This is NOT ok! This will throw an error, the compiler has no idea what this is meant to be.
```
- Then how do we declare our variables without assigning their values? 
- Like this!:
```
var myVar int // This tells our compiler that myVar is an int, we just haven't defined it just yet.
```
- Go allows for a multitude of objects to be defined as variables including functions, as they are first class citizens in Go. This means they can be passed as parameters for other functions as well as a number of other fun, funky concepts!


### Functions
- Function declaration in Go looks very similar to C++
- Syntax:
```
func myFunc(paramOne int) int {       // func nameOfFunc(paramName paramType) returnTypeOfFunc <- can be more than one or empty for void { func instructions }
  // Do something with the parameter
}
```
- Syntax:
```
func main() {
	// Here we are calling the function Println from the package fmt and passing it our greeting.
	fmt.Println("Hello World.")
}
```