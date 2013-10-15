The `AliasReferenceBuilder` is a [[ReferenceBuilders|reference builder]]. It is a placeholder for a set of other real references, given by a name.

### Cache dependencies ###
The builder depends on the set of *references* it holds together. This is done by [[ReferenceDependency]], combined using [[MultipleDependencies]].

### Build dependencies ###
Creates a [[ReferenceBuilders|reference builder]] for all the references it holds together, and depends on them.

### Result ###
The result is the union of the results of all the [[ReferenceBuilders|reference builders]] it refers to.