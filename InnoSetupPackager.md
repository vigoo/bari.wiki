The _InnoSetup packager_ uses [InnoSetup](http://www.jrsoftware.org/isinfo.php) to create installers for a bari-built [[product|Product]].

## Usage
The InnoSetup plugin automatically finds all the `.iss` files in the `setup` directory, and tries to assign them with [[products|Product]] by their file name.

For example the following file hierarchy:
```
setup
|-> full.iss
```

Would match the product named `full` without any further modification.

It is possible to explicitly refer to a setup script in the [[suite definition|Suite]]:

```YAML
    - name: full
      modules:
          - core
          - dotnetplugins
          - scripting
          - innosetup
          - addon
      packager:
        type: innosetup
        param:
          script: setup/custom.iss
```

## The setup script
In the _setup script_ the paths must be specified _relative to the script_. So for example in `full.iss` you may refer to all the built files of product `full` by:

```
[Files]
Source: ..\target\full\*.*; DestDir: {app}; 
```

It is also possible to refer to the [[suite's|Suite]] _version_ in the setup script using `{#VERSION}`:

```
AppVerName=bari {#VERSION}
```