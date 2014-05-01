# Overview
`bari` is a _build management tool_ for .NET projects. The main idea is to provide a concise, human readable build definition from which `bari` can automatically generate the Visual Studio _solutions_ and _projects_ when necessary. To keep the simplicity of build definitions, `bari` prefers _convention_ over _configuration_ everywhere it is possible.

This guide helps installing `bari`, shows how a simple project looks like and has links for the more detailed documentation.

# Installing bari
`bari` currently requires _.NET 4_ and runs only on Windows. 

The first step is to download the [latest version](https://github.com/vigoo/bari/releases). Then simply unpack it somewhere and add it to the `PATH`.

## Building the latest version
The actual source code can always built with the latest release. After downloading it, to build the latest version of `bari` you have to _clone_ <https://github.com/vigoo/bari.git> and build with:

    bari --target release build full

After running the above command, the `target/full` directory will hold the latest version of `bari`.

# First project
# Concepts