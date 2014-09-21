A _product_ is the union of two or more [[modules|Module]]. It can be used as a target for the [[build command|BuildCommand]] or [[visual studio command|VsCommand]]. 

When building a _product_, all the product's modules output will be merged to `target/productname` directory.

## Defining a product
The _products_ are defined in a [[suite level|Suite]] block called `products`. The definition consists of a _name_ and a list of [[modules|Module]]. Example:

```YAML
products:
  - name: full
    modules:
      - core
      - dotnetplugins
      - scripting
    postprocessors:
      - custom-postprocessor-1
```

## Post-processors
_Post-processors_ perform additional changes on a product at the end of the [[build command|BuildCommand]].

Currently the only supported _post-processor_ type is the [[python scripted post-processor|PythonScriptedPostProcessor]].
