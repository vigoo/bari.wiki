# Overview
`bari` has the following _commands_:

* [[help|HelpCommand]] lists the available _commands_ and can get detailed information about them
* [[clean|CleanCommand]] _deletes_ all the generated files and the cache
* [[info|InfoCommand]] _lists_ the [[modules|Module]], [[projects|Project]], [[source sets|SourceSet]] and [[products|Product]] of the suite
* [[build|BuildCommand]] _builds_ the suite or its subset
* [[rebuild|RebuildCommand]] first _cleans_ the whole suite, then _builds_ it or its subset
* [[test|TestCommand]] builds the suite and runs _unit tests_
* [[vs|VsCommand]] generates Visual Studio solutions for the suite
* [[pack|PackCommand]] packs a built product
* [[selfupdate|SelfUpdateCommand]] updates bari from _NuGet_

# Command line syntax
`bari` has a simple command line interface of the following form:

    bari [-v] [--target X] <command> [command specific parameters]

where
* `-v` enables verbose output
* `--target X` sets the target [[goal|Goal]] to `X`
