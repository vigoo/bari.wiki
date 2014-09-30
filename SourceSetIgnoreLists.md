A [[source set|SourceSet]] _ignore list_ is a list of [regular expressions](http://en.wikipedia.org/wiki/Regular_expression) matching files within a source set to be *ignored* from the build.

They are defined on [[suite level|Suite]], per _source set type_:

```YAML
ignore-lists:    
    - name: cs
      ignore:
        - .+\.log$
        - .+\.tmp$
    - name: fs
      ignore:
        - .+\.orig$
```