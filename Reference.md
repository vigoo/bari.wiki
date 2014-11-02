`bari` unifies the handling of _project references_ in an extensible way where every project reference is defined by a URI. The URI's protocol section defines the reference's _type_.

## Supported types:
* [[Alias references|AliasReference]]
* [[Module references|ModuleReference]]
* [[Suite references|SuiteReference]]
* [[GAC references|GACReference]]
* [[Nuget references|NugetReference]]
* [[File system repository references|FileSystemRepository]]
* [[Direct file references|FileReference]]

## Runtime references
Runtime references are not added to the [[project|Project]] as a reference, but copied to the _target directory_. It can be used to reference native dependencies of a .NET project for example. The following [[alias reference|AliasReference]] contains a normal and a _runtime reference_, both contained in a [[file system repository|FileSystemRepository]]:

```yaml
    scintilla:
        - fsrepo://Scintilla/2.5.2/ScintillaNET.dll
        - { uri: 'fsrepo://Scintilla/2.5.2/SciLexer.dll', type: Runtime }
```
