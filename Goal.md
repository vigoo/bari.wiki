_Goals_ can be used to customize suite definition based on the goal of the executed build. By default `bari` has two predefined _goals_: `debug` and `release`. `debug` *is the default*.

There are also two hidden goals in `bari`, called `x86` and `x64`. These are not top-level _goals_ so they cannot be specified as targets (with the `--target` command line option) but other goals can _incorporate_ them to automate the configuration of 32/64 bit projects.

A _goal_ can incorporate any other goals, defining a _goal hierarchy_. In the _suite definition_ with the `when X:` syntax parts of the definition can made dependent on the _active goal_.

## Defining goals
_Goals_ are defined in the [[suite-level|Suite]] block called `goals`. 
The following example creates specific 32 and 64 bit debug/release goals:

```YAML
goals:
    - name: debug-x86
      incorporates:
          - debug
          - x86
    - name: debug-x64
      incorporates:
          - debug
          - x64 
    - name: release-x86
      incorporates:
          - release
          - x86
    - name: release-x64
      incorporates:
          - release
          - x64 
```

If _goal definitions_ are included in the _suite definition_, the default `debug` and `release` goals are no longer available as top level goals. With the above example, only these four goals can be selected as _active goal_:
* `debug-x86`
* `debug-x64`
* `release-x86`
* `release-x64`

The goal hierarchy means that by setting `release-x64` the _active goal_, any of the following conditional blocks will be included in the build:
* `when release:`
* `when x64:`
* `when release-x64`

### Default goal
If the target goal was not set with the `--target` command line option, the default target goal is `debug`.
This can be changed with the suite-level parameter `default-goal`, for example (together with the goal definition above):

```yaml
default-goal: debug-x64
```

## Examples
The conditional blocks can be used anywhere in the suite definition. The following example forces the C# compiler to either 32 or 64 bit based on the presence of `x86` or `x64` goals (the default is _any CPU_):

```YAML
csharp:
  when x86: 
    platform: x86
  when x64:
    platform: x64
```

It is also possible to use the `when` keyword in lists:

```YAML
defines:
  - when debug:
    - _DEBUG
  - when release:
    - NDEBUG
  - WIN32  
```

This means that the compiler will either get `_DEBUG;WIN32` or `NDEBUG;WIN32` defines, depending on the _active goal_.