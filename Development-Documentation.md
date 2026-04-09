# Task Manager: Development Documentation

This document is about how to replicate the development environment for this project.

# Setup

## SDKs & Tools

* Install .NET SDK Version 10 from [Microsoft's official page](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
* Install Git from the official [Git Page](https://git-scm.com/install/) or through packages in your Linux distribution

## Clone the repository in your local

Run the following command to clone it in your local:

```bash
git clone git@github.com:coldicefisher/CS690-FinalProject4.git
```

OR via https:

```bash
git clone https://github.com/coldicefisher/CS690-FinalProject4.git
```

## Running

Go inside the cloned root directory:

```bash
# Change into the project directory 
cd TaskManager

dotnet run
```

# Development

## Contributing

The repository is protected so you cannot directly commit to the main branch. Please follow the steps to contribute to the project:

* Create a branch
* Do your changes
* Test locally and make sure they pass
* Commit/push your branch
* Create a pull request

## Making a release

Inside the solution (cloned root) directory:

```bash
dotnet publish
```
Change into the release directory:

```bash
# IF you are in the TaskManager directory
cd bin/Release/net10.0

# IF you are not. cd into the cloned root directory and...
cd TaskManager/bin/Release/net10.0
```

Zip the files using:

```bash
zip -r TaskManager.zip * 
```

This will create the zip file of the executables.

Finally, create a new release in GitHub with the appropriate version number and notes.

# Release

Version: 3.0.0
Author: Jamey Harris
Framework: .NET 10
Libraries:

* Spectre.Console


# Technology Stack

Runtime: .NET 10
Language: C#
UI: Spectre.Console
Data Storage: Local JSON
Architecture: Layered
