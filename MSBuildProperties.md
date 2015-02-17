Currently the only customization for _MSBuild_ is the ability to set *which version to use*:

```yaml
msbuild:
    version: Net40x86
```

The following versions are available:

- **`Net40x86`** is located in `\Windows\Microsoft.NET\Framework\v4.0.30319\`
- **`Net40x64`** is located in `\Windows\Microsoft.NET\Framework64\v4.0.30319\`
- **`VS2013`** is located in `\Program Files (x86)\MSBuild\12.0\Bin\`
- **`Default`** uses the `MSBuild.exe` which is found in the `PATH`
