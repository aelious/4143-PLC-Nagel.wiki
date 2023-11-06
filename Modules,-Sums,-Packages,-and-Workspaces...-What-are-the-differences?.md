We'll cover the difference between all these fun Go concepts here. They can be a bit confusing, so hopefully this helps!

### Modules

In go, a module is an encapsulation of the dependencies of your executable files. A go.mod file is necessary in order to run or compile any go file that includes ANY external package. If you try to run a go file that has one of these packages without a go.mod file, you're gonna have a bad time! When creating your module, use go mod init somePath. The go standard seems to have this be a link to the github repo/source where the file will reside.

### Sums

A go.sum file is a versioning control tool that provides a checksum so that every time you run your code, you don't re-download packages that you already have the latest version of. Using go mod tidy will provide this checksum and provide cleanup tools.

### Packages

Every .go file NEEDS to include a package name. Every file counts as a package. These packages can be coupled or standalone. If you're working on any file you want to execute, you'll need to call this package main so the compiler knows that this file is an executable. You can have multiple files included in the main package, you just need to be sure that they're given different file names.

A good way to think of packages is to approach it as multiple .go files that contain similar grouped functions with different purposes that all share the same package name. For instance, a set of math functions can be packaged under a common package 'math' and then have their own .go files for each variety of function needed. This would be something like add.go multiply.go etc etc and each .go file would be part of the package math! Then, to use these functions in an executable file, all you'd need to do is import the package math and the functions of these go files would be accessible within main!

### Workspaces

A workspace is basically the mac daddy module supreme overlord of .go files. If a go.work file is included in the root directory of your tree, every .go file will look to it for their dependencies. It's used for mass version control and scalability, especially in teams. (AKA, we won't be using it!) It overwrites any similar data in go.mod files the inner .go files contain.
