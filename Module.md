A _module_ is simply a named set of [[projects|Project]] and test projects. 
It has the following capabilities:

* It can specify a common _version_ for its projects
* This is the level where we distinguish between _projects_ and _test projects_
* [[Products|Product]] refer to _modules_ to merge them into the final output of the build
* It can be passed to [[commands|Command]] as a single unit 

# File system
Each _module_ has a directory under `src` with the module's _name_. 

Every child directory is treated as a [[project|Project]] except the special directory `tests` which is the root for the _test projects_.

Example:
    
    root
      src
        module1
           project1
           project2
           tests
             testproject1
             testproject2
        module2
          ...

# Module-level properties

### Name
The module has a `name`. The name specified in the _suite definition_ must be the same as the module's _directory name_.

```YAML
name: Example1
```

### Version
The module can override the _suite version_. Every [[project|Project]] within the module which has no overridden version will get its module's version.

```YAML
version: 3.0.3.7
```

### Projects
The _module's_ `projects` section holds the named collection of [[project definitions|Project]]. It's syntax is the same as for the `modules` and `products` sections on the [[suite level|Suite]]:

```YAML
projects:
  - name: Bari.Core
#   ...
  - name: bari
#   ...
```

### Test projects
_Test projects_ are projects which are only built when _unit tests_ are being executed by the [[test command|TestCommand]]. Otherwise they are completely the same as normal [[projects|Project]]. They are listed in the `tests` section of the _module definition_:

```YAML
tests:
  - name: Bari.Core.Test
#   ...
```
