## Overview

For C# projects `bari` generates `.csproj` files for _Visual C#_. The generated project file depends on the following:
* General [[project properties|Project]] like name, version, references
* The `cs`, `manifest`, `appconfig` and `resources` [[source sets|SourceSet]]
* The `csharp` and `wpf` property blocks

## Source sets
### cs source set
The `cs` source set holds the `.cs` C# source files and optionally `.xaml` files. The code-behind for XAML files is automatically paired with the XAML file if they are named correctly, for example:

* `Panel.xaml` 
* `Panel.xaml.cs`

### manifest source set
The `manifest` source set must contain a single [application manifest](http://msdn.microsoft.com/en-us/library/aa375365(v=vs.85).aspx) file. It's name does not matter, `app.manifest` is common.

### appconfig source set
Similarly to the `manifest` source set, the `appconfig` source set holds a single `app.config` file holding the [application configuration](http://msdn.microsoft.com/en-us/library/aa374182(v=VS.85).aspx).

### resources source set
The `resources` source set defines the [[embedded resources|EmbeddedResources]] of the project.

## Configuration blocks
### C# compiler options

### Special WPF properties
The `wpf` block has the following properties:

* `application-definition` is a _source set relative path_ to a `.xaml` file, which will be the application object of the WPF project. Typically this is a file called `app.xaml`. The difference in the generated project is that normal `.xaml` files are added as `Page`, while this particular file will be added as `ApplicationDefinition`.