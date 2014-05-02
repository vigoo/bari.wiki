## Overview
The _file system repository references_ adds support for getting dependencies from a common shared file system based repository (most likely on a network share) where different versions of dependencies are stored and they can be located simply be assembling the correct path to them.

This is implemented by the _FSRepository_ plugin which is part of the `bari` releases.

## References
The URI can have one of the following structures:
* `fsrepo://depname/file.ext`
* `fsrepo://depname/version/file.ext`

Here `depname` is the name of the dependency, `version` is the required version and `file.ext` is the file from that dependency. 

When using _file system repository references_ to get _tools_ from a [[custom builder script|PythonScriptedBuilder]], it is also possible to use `*.*` in place of `file.ext` to get every file of the _tool_ the builder is depending on.

## Repository access patterns
The URI itself is no directly mapped to the directory structure of the _file system repository_. This mapping is specified separately in the [[suite level|Suite]] `fs-repositories` block.

This block is a _list_ of _patterns_, evaluated from top to bottom while trying to resolve a reference. The pattern must be a valid _path_, and it can contain the following placeholders:

* `$ENVVAR` replaced to the value of `ENVVAR` environment variable, if exists
* `%NAME` replaced with the name of the dependency
* `%FILENAME` replaced with the requested file name, without extension
* `%VERSION` replaced with the requested version, if any, otherwise with empty string
* `%EXT` replaced with the requested file name's extension

Example:

```YAML
fs-repositories:
  - $BINREPO\common\%NAME\%VERSION\%FILENAME.%EXT
  - $BINREPO\common\%NAME\%FILENAME.%EXT
  - when x86:
    - $BINREPO\x86\%NAME\%VERSION\%FILENAME.%EXT
    - $BINREPO\x86\%NAME\%FILENAME.%EXT
  - when x64:
    - $BINREPO\x64\%NAME\%VERSION\%FILENAME.%EXT
    - $BINREPO\x64\%NAME\%FILENAME.%EXT
```