A _project_ consists of one ore more [[source sets|SourceSet]] which are processed by _project builders_ to produce the _build outputs_.

# File system
The [[source sets|SourceSet]] are represented by subdirectories of the project. The _name_ of the directory is important as it determines how the files in that [[source set|SourceSet]] will be built.

# Project-level properties

### Name
The _name_ of the project in the _suite definition_ must match the project's root directory's name. Example:

```YAML
name: Bari.Core
```

### Version
Projects can override the [[module's|Module]] and the [[suite's|Suite]] _version_ by their own version property:

```YAML
version: 3.0.3.7
```

### Type
The project type can be one of the following:
* `windows-executable` means the output is a windows application (`.exe`)
* `executable` means the output is a console application (`.exe`)
* `library` means the output will be a `.dll`. *This is the default*
* `static-library` means the output will be a static `.lib`. This is only supported by [[C++ projects]].

Example:

```YAML
type: executable
```

### References
The `references` section is a list of [[reference URIs|Reference]]. Example:

```YAML
references:
  - gac://System
  - gac://System.Xml
```

### Other properties
The different _project builders_ and bari plugins can all look for additional project level properties for customizing their behavior. The following list contains all the currently supported blocks with links to their documentation page:

* [[C# projects]] can 
 * customize the compiler options in the `csharp` block
 * specify WPF related options in the `wpf` block
* [[F# projects]] can
 * customize the compiler options in the `fsharp` block
 * specify the _build order_ in the `order` block
* [[C++ projects]] can
 * customize compiler options in the `cpp-compiler` block
 * customize linker options in the `cpp-linker` block
 * set up the manifest generator in the `manifest` block
 * configure the MIDL compiler in the `midl` block
 * enable C++/CLI with the `cli` block
 * set up ATL support with the `atl` block

### Sharing properties
The above listed _property blocks_ can be specified on [[module level|Module]] or [[suite level|Suite]] as well. For example:

```YAML
contracts: enabled
modules: 
  - name: Mod1
    contracts: disabled
    projects:
      - name: Proj1
      - name: Proj2
  - name: Mod2
    projects:
      - name: Proj3
      - name: Proj4
        contracts: disabled
```

The `Proj3` will have [[code contracts|CodeContracts]] _enabled_, while `Proj1`, `Proj2` and `Proj4` will have it _disabled_.