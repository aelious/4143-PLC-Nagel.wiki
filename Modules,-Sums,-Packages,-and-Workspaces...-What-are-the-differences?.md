### Modules

In go, a module is an encapsulation of the dependencies of your main executable file. A go.mod file is necessary in order to run or compile any go file. If you try to run a go file without a go.mod file, you're gonna have a bad time! When creating your module, use go mod init somePath. The go standard seems to have this be a link to the github repo/source where the file will reside.

### Sums

A go.sum file is a versioning control tool that provides a checksum so that every time you run your code, you don't re-download packages that you already have the latest version of. Using go mod tidy will provide this checksum and provide cleanup tools.

### Packages

Every (as far as I know) .go file NEEDS to include a package name. Every file counts as a package. These packages can be coupled or standalone. Your module also needs to include a package name. If you're working on your main executable file, you'll need to call this package main so the compiler knows that this file is an executable. You can have multiple files included in the main package, you just need to be sure that they're given different file names.

### Workspaces

A workspace is basically the mac daddy module supreme overlord of .go files. If a go.work file is included in the root directory of your tree, every .go file will look to it for their dependencies. It's used for mass version control and scalability, especially in teams. (AKA, we won't be using it!) It overwrites any similar data in go.mod files the inner .go files contain.
