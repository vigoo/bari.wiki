The `ModuleReferenceBuilder` is a [[reference builder|ReferenceBuilders]] which represents a reference to another *project* in the same *module* as the project using the reference.

The builder creates a set of **subtasks**, which are the [[project builders|ProjectBuilders]] registered for the referenced *project*. 

### Cache dependencies ###
Depends on each subtask's dependencies ([[SubtaskDependency]]). If there is more than one, they are combined using [[MultipleDependencies]].

### Build dependencies ###
Depends on all the subtasks.

### Result ###
The result is the union of all its subtask's results.