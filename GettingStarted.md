# Overview
`bari` is a _build management tool_ for .NET projects. The main idea is to provide a concise, human readable build definition from which `bari` can automatically generate the Visual Studio _solutions_ and _projects_ when necessary. To keep the simplicity of build definitions, `bari` prefers _convention_ over _configuration_ everywhere it is possible.

This guide helps installing `bari`, shows how a simple project looks like and has links for the more detailed documentation.

# Installing bari
`bari` currently requires _.NET 4_ and runs both on Windows and Mono.

The first step is to download the [latest version](https://github.com/vigoo/bari/releases). Then simply unpack it somewhere and add it to the `PATH`.

## Building the latest version
The actual source code can always built with the latest release. After downloading it, to build the latest version of `bari` you have to _clone_ <https://github.com/vigoo/bari.git> and build with:

    bari --target release build full

After running the above command, the `target/full` directory will hold the latest version of `bari`.

# First project
Let's start with a simple example, a single C# project that prints the usual _Hello world_. Create a new empty directory as the root of your experiment, then create the following directory structure with two empty files `suite.yaml` and `hello.cs`:

    root
      suite.yaml
      src
        Example1
          HelloWorld
           cs
             hello.cs      

Although this deep directory structure may look like an overkill for this simple hello-world project, `bari` gets a lot of information from directory structure which otherwise would have to be written in the build definition itself. 

In this example, `root` holds a complete *suite*, in this case containing only one *module* called `Example1`. This module consists of a single *project*, `HelloWorld` which is built from a *C# source set* indicated by the `cs` directory.

The `hello.cs` is a simple C# file:

```csharp
    using System;

    namespace HelloWorld
    {
        public class Hello
        {
            public static void Main()
            {
                Console.WriteLine("Hello world!");
            }
        }
     }
```

If you don't provide any additional information, `bari build` would compile this single class to a _library_ in `target/Example1/HelloWorld.dll`. But we want an _executable_, so we have to write the *suite definition* as well.

`suite.yaml` is a [YAML](http://www.yaml.org/) file defining all the information required to build the *suite* which cannot be inferred from the file system. For our example it would look like this:

```YAML
    ---
    modules:
      - name: Example1
        projects:
          - name: HelloWorld
            type: executable
```

That's all, now run `bari` and then the result with

    bari build
    target\Example1\HelloWorld.exe

# Concepts

* `bari` works on [[suites|Suite]] 
* It can execute [[commands|Command]]
* A _suite_ consist of one or more [[modules|Module]]
* Each module has one or more [[projects|Project]] and optionally some test projects
* The _dependencies_ of a project are defined by [[references|Reference]]
* A set of modules define a [[product|Product]]
* The [[goal|Goal]] of the build can alter the properties of the projects
