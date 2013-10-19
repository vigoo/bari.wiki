The `ContentBuilder` copies the contents of a given project's **content** source set to the target directory.

<center>![ContentBuilder](https://raw.github.com/vigoo/bari/master/doc/ContentBuilder.png)</center>

### Cache dependencies ###
Depends on all files in the **content** source set, using [[SourceSetDependencies]].

### Build dependencies ###
Does not depend on any other *builder*.

### Result ###
The builder returns the set of content files copied to the target directory.