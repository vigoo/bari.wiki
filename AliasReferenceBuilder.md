The `AliasReferenceBuilder` is a [[reference builder|ReferenceBuilders]]. It is a placeholder for a set of other real references, given by a name.

<center>![AliasReferenceBuilder](https://raw.github.com/vigoo/bari/master/doc/AliasReferenceBuilder.png)</center>

### Cache dependencies ###
The builder depends on the set of *references* it holds together. This is done by [[ReferenceDependency]], combined using [[MultipleDependencies]].

### Build dependencies ###
Creates a [[reference builder|ReferenceBuilders]] for all the references it holds together, and depends on them.

### Result ###
The result is the union of the results of all the [[reference builders|ReferenceBuilders]] it refers to.