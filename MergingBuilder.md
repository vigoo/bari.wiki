The `MergingBuilder` is a *virtual builder* that combines the operation of two or more other builders. This can be used to represent and treat a set of builders as a single builder, which often makes the code easier.

<center>![MergingBuilder](https://raw.github.com/vigoo/bari/master/doc/MergingBuilder.png)</center>

### Cache dependencies ###
Depends on the union of all its sub-builders dependencies, using the [[MultipleDependencies]].

### Build dependencies ###
Depends on all its sub-builders.

### Result ###
Returns the union of the result of all its sub-builders.