## Overview
A _python builder script_ is a python script working on a [[source set|SourceSet]] to create additional outputs for building a [[project|Project]]. 

It is implemented by the _PythonScripts_ `bari` plugin which is included in `bari` releases.

## Mappings
By default, for an unknown [[source set|SourceSet]] named `x`, the plugin will look for a build script called `scripts/x.py` in the _suite root_. 

Custom mappings between _source sets_ and _builders_ may be possible but currently not implemented.

## Scripts
The scripts get the following global variables and functions defined:

* `project` refers to the project's object model which is being built
* `sourceSet` is a _list_ of absolute paths to all the files in the [[source set|SourceSet]]
* `targetRoot` is the absolute path to the `target` directory
* `targetDir` is the absolute path to the directory where the project's outputs should be generated
* `getTool` is a function allowing the script to get _tools_ using `bari`'s unified dependency [[reference system|Reference]]

Let's see a simple example:

```py
import os
from os.path import basename

# Getting the MessageGenerator tool
genExe = get_tool("fsrepo://MessageGenerator/*.*", "MessageGenerator.exe")
# genExe now has the absolute path to MessageGenerator.exe

results=[]
for file in sourceSet:
    print "Script is processing " + file
    name = basename(file)

    # Opening each file in the source set and running the tool
    with open(file, "r") as f:
        msg="Hello " + f.read()		
        cmd = genExe + ' "' + targetDir+'\\'+name+'.txt" "' + msg + '"'
        os.system(cmd)
        results.append(name+".txt")

# Returning the generated files in results
```

The scripts must return the `targetDir` relative paths to all the files they generated in the global variable called `results`.
