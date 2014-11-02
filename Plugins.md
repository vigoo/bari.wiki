The top level `plugins` list is a list of [[references|Reference]] to bari _plugins_. Not every reference type can be used to refer plugins, currently the following ones are supported:

- [[Nuget references|NugetReference]]
- [[Direct file references|FileReference]]

Example:

```yaml
plugins:
    - file://test-plugin.dll
```