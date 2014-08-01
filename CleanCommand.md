When used without parameter, it deletes the `target` and `cache` directories belonging to the active [[goal|Goal]].
Example: 

    bari clean

## Parameters

* `--keep-references` or `--keep-refs` prevents deletion of 3rd party references ([[nuget|NugetReference]], [[file system repository|FileSystemRepository]], etc.) from the cache

## Global parameters

Global parameters must be placed before the command name. 
* `-v` enables verbose logging
* `--target X` sets the target [[goal|Goal]] to X.