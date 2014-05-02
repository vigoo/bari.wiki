## Overview
The _reference aliases_ gives a simple name to a set of references. This has many advantages:

* Easy to replace to another version of the dependency or to extend with additional dependencies
* Makes [[project definitions|Project]] more readable and shorter
* Provides an _abstraction_ over dependencies. For example a project may depend on _logging_ without the need to indicate what kind of logging library it use.

## References
The alias references has a very simply form:

* `alias://aliasname`

## Alias definitions
The aliases are defined on [[suite level|Suite]] in the `aliases` block. It is a _key-value_ object where the keys are the _alias names_ and the values are lists of references covered by the given alias reference.

Some examples:

```YAML
aliases:
  clrbase:
    - gac://System
    - gac://System.Core
    - gac://System.Xml                                 
  logging:
    - nuget://log4net

  complicated-dep:
    - fsrepo://MyDep/1.2.3.4/dep.dll
    - { uri: 'fsrepo://MyDep/1.2.3.4/dep-rt.dll', type: Runtime }
    - when special-goal:
       - fsrepo://MyDep/1.2.3.4/dep-spec.dll
```