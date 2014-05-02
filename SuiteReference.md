## Overview
_Suite references_ are simple references within a [[suite|Suite]] to another [[module's|Module]] [[project|Project]].

When possible, `bari` will generate _Visual Studio solutions_ in a way that module references are represented by [project-to-project references](http://msdn.microsoft.com/en-us/library/ez524kew(v=vs.110).aspx).

## References

The form of _suite references_ is simply

    suite://modulename/projectname
