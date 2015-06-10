# The problem

Sharing code in MarkLogic currently involves just copying source files around. If you have a module that I'd like to use, my only choice is to get a copy of it and store it in my project's version control system. It's analogous to not having JAR files in Java and instead passing source files around without any concept of version numbers, dependencies, or origin. 

In addition, if your code includes REST API resources such as services or transforms, there's no standard way to indicate those to me. So not only do I have to copy all of your code into my project (in essence forking it), I have to figure out where to put each different kind of module. 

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

The modules structure should account for two kinds of dependencies - those whose modules should be loaded via the REST API, and those whose modules can just be loaded directly into the modules database. For modules loaded via the REST API, the structure is based on what [samplestack does](https://github.com/marklogic/marklogic-samplestack/tree/master/database). The structure under the "config" directory then is:

* ext - assets loaded either [via the REST API](http://docs.marklogic.com/REST/PUT/v1/ext/[directories]/[asset]) or XCC/mlcp
* options - search options loaded [via the REST API](http://docs.marklogic.com/REST/PUT/v1/config/query/['default'-or-name])
* services - services/resources loaded [via the REST API](http://docs.marklogic.com/REST/PUT/v1/resources/[name])
* src - modules loaded directly into the root of the modules database, most likely via XCC/mlcp
* transforms - transforms loaded [via the REST API](http://docs.marklogic.com/REST/PUT/v1/config/transforms/[name])

With this standard structure, build tools can then be written that understand this structure and how to load all of the modules in the different directories. 

### config structure

The config structure should be based on the new [Management REST API](http://docs.marklogic.com/REST/management) in ML8. This API breaks down MarkLogic configuration into a set of nouns - e.g. databases, forests, groups, clusters - with some of those nouns breaking down into lower-level nouns - e.g. security breaks down into users, roles, amps, and more. These nouns suggest a directory structure which can then be used for the config directory in the package structure. Each directory would then contain JSON or XML files for configuring a particular resource, with the structure of those files defined by the Management API. The config directory would only define directories for the resources that a dependency wishes to configure.

Thus, a dependency config directory could look like:

    /databases
        content-database.json
        triggers-database.json
    /scheduled-tasks
        my-task.json
    /security
        /users
            jane.json
            john.json
        /roles
            my-role.json