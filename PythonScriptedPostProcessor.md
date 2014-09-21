## Overview
A _python post-processor script_ is a python script working on a fully built [[product|Product]], altering it and/or modifying its items.

The scripts are very similar to the [[python builder scripts|PythonScriptedBuilder]]. 

It is implemented by the _PythonScripts_ `bari` plugin which is included in `bari` releases.

## Mappings
By default for a post-processor named `x` the plugin will look for a build script called `scripts/postprocessors/x.py` in the _suite root_. 

Custom mappings between _post-processor names_ and _scripts_ may be possible but currently not fully implemented.

## Scripts
The scripts get the following global variables and functions defined:

- `targetRoot` is the absolute path to the `target` directory
- `targetDir` is the absolute path to the directory where the product's outputs are generated
- `getTool` is a function allowing the script to get _tools_ using `bari`'s unified dependency [[reference system|Reference]]

## Example
The following example script first gets a _tool_ from a [[file system repository|FileSystemRepository]], then calls it to generate an extra file for the product. Finally the script has to return the target directory relative names of the generated and/or modified items.

```python
import os

genExe = get_tool("fsrepo://MessageGenerator/*.*", "MessageGenerator.exe")

cmd = genExe + ' "' + targetDir+'\\generated.txt"
os.system(cmd)

results = ['generated.txt']
```
