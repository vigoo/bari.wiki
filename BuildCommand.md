When used without parameter, it builds every module in the *suite*. 
Example: 
    
    bari build

When used with a *module* or *product* name, it builds the specified module together with every required dependency of it.
Example: 

    bari build HelloWorldModule

When used with a *project* name prefixed by its module, it builds the specified project only, together with every required dependency of it.
Example: 

    bari build HelloWorldModule.HelloWorld

When the special `--dump` argument is specified, the build is not executed, but the build graph and the dependency graph will be dumped
to GraphViz dot files.

Example: 

    bari build --dump 

or 

    bari build HelloWorldModule --dump

## Global parameters

Global parameters must be placed before the command name. 
* `-v` enables verbose logging
* `--target X` sets the target [[goal|Goal]] to X.