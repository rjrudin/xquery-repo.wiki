# The problem

Sharing code in MarkLogic currently involves just copying source files around. If you have a module that I'd like to use, my only choice is to get a copy of it and store it in my project's version control system. It's analogous to not having JAR files in Java and instead passing source files around without any concept of version numbers, dependencies, or origin. 

# A solution
The proposal below is for a package structure for sharing MarkLogic code - a zip format analogous to a JAR file. The goals of this structure are to allow MarkLogic modules to be packaged up and treated like any other dependency:

1. A package would have a group and a name and a version number
1. A package would be downloaded from an artifact repository
1. A package could be automatically installed by a build tool

## Package structure

In MarkLogic, a dependency can contribute two kinds of things to an application - modules and configuration, where configuration includes things such as database range indexes, scheduled tasks, or CPF settings. Thus, a package should have two top-level directories in it:

* modules
* config

### modules structure

