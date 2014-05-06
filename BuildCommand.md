When used without parameter, it builds every module in the [[suite|Suite]]. 
Example: 
    
    bari build

When used with a [[module|Module]] or [[product name|Product]], it builds the specified [[module|Module]] together with every required dependency of it.
Example: 

    bari build HelloWorldModule

When used with a [[project|Project]] name prefixed by its [[module|Module]], it builds the specified [[project|Project]] only, together with every required dependency of it.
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