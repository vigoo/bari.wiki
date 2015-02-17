Suite is the root of all `bari` _build environments_. It consists of [[modules|Module]], optionally [[product definitions|Product]] and [[goal definitions|Goal]] and other _suite-level properties_.

# File system
The _suite definition_ is always called `suite.yaml` and located in the _suite root_. `bari` uses the following subdirectories:

* `src` is the root of every [[module's|Module]] source code. Everything required to create the end-product is located here.
* `target` is created by `bari` and holds the _build outputs_ as well as external dependencies and other temporary generated files
* `cache` is maintained by `bari` and used to speed up builds by caching intermediate results when possible

# Suite-level properties

### Name
The suite has a *name*. This name is not used currently in the build so it serves only documentation purposes. To specify the suite's name use:

```YAML
name: bari
```

### Version
The suite's *version* is used as a default for [[modules|Module]] without their own version number. It can be any string but for .NET projects it will be used in [assembly version attributes](http://msdn.microsoft.com/en-us/library/system.reflection.assemblyversionattribute.aspx) so it should have the 

    <major version>.<minor version>.<build number>.<revision>

format. To specify a suite's version, use:

```YAML
version: 3.0.3.7
```

### Copyright
The suite's *copyright* is used as a default for [[modules|Module]] without their own copyright string. It will be used for .NET projects in [assembly copyright attributes](http://msdn.microsoft.com/en-us/library/system.reflection.assemblycopyrightattribute(v=vs.110).aspx).

To specify a suite's copyright, use:

```YAML
copyright: (c) Daniel Vigovszky, 2014
```
### Modules
Every non-trivial suite has definitions for the [[modules|Module]] and [[projects|Project]] in it. The suite's `modules` section is a collection of module definitions. The syntax is the following:

```YAML
modules:
    - name: core
#     ...
    - name: dotnetplugins
#     ...
```

For more details refer to the [[page about modules|Module]].

### Products
[[Products|Product]] are listed in the suite's `products` section, in the same way as the modules:

```YAML
products:
    - name: full
#     ...
````

For more details see the [[page about products|Product]].

### Others
* [[Goals|Goal]] are also specified on suite level
* [[Ignore lists|SourceSetIgnoreLists]] can be defined to skip files in [[source sets|SourceSet]]
* [[Code contracts|CodeContracts]] plugin has suite level options
* [[File system repositories|FileSystemRepository]] plugin requires its pattern definitions on suite level
* [[Reference aliases|AliasReference]] are defined on suite level
* [[Plugins|Plugins]] can be listed to extend bari's capabilities
* [[MSBuild properties|MSBuildProperties]] can be customized

