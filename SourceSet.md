## Overview
A _source set_ is a named collection of _source files_, used somehow by `bari` to build a project. Physically they are subdirectories of a [[project|Project]], the directory's name is the _source set's_ name. 

Organizing the source files to _source sets_ is a very important step in setting how `bari` should build the suite. For example by creating a _source set_ named `cs`, `bari` will create a Visual C# project building all the files in that _source set_ with the C# compiler.

A [[project|Project]] can have multiple _source sets_. The system will run all the builders it finds to build the project.

It is possible to create _source sets_ which are not supported by any of the builders. These can store additional files such as documentation, etc.

## Supported source sets
* [[C# projects]] can have
 * `cs` with the `.cs` and `.xaml` files
 * `manifest` holding the application's manifest (usually `app.manifest`)
 * `appconfig` holding the application's configuration file (usually `app.config`)
 * `resources` holding the [[embedded resources|EmbeddedResources]]
* [[F# projects]] can have
 * `fs` with the `.fs` files
* [[C++ projects]] can have 
 * `cpp` with all the C++ sources, headers and `.rc` files. Extensions `.h`, `.hpp` and `.h++` will be treated as _header files_.
* `content` source set, its contents are simply copied to the build output

## Custom source sets
It is possible to create _custom build steps_ working on _custom source sets_.
Currently the only supported way is to use [[python scripts|PythonScriptedBuilder]].
