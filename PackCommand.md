The `pack` command creates a package from a _previously built_ [[product|Product]].

It does not perform the build automatically!

Example:
```
bari build ExampleProduct
bari pack ExampleProduct
```

## Packager types
bari currently supports the following packagers:

* [[NuGet|NugerPackager]]
* [[InnoSetup|InnoSetupPackager]]

