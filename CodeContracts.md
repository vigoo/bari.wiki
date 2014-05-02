The _code contracts_ plugin adds support for C# projects to use [code contracts](http://msdn.microsoft.com/en-us/library/dd264808(v=vs.110).aspx).

To enable and configure it, use the `contracts` block on either [[suite level|Suite]], [[module level|Module]] or [[project level|Project]].

## Simple configuration
If the _default_ settings (see below) are acceptable, the following syntax simply enables _code contracts_:

```YAML
contracts:  enabled
```

### Advanced configuration
Advanced configuration is possible by giving any subset of the following properties within the `contracts` block. Please refer [to the official documentation](http://research.microsoft.com/en-us/projects/contracts/userdoc.pdf) to understand what these options do!

* `assembly-mode` can be `CustomParameterVerification` or `StandardContractRequires`. Default is `StandardContractRequires`
* `enable-runtime-checking`, default is `yes`
* `runtime-only-public-surface`, default is `no`
* `runtime-throw-on-failure`, default is `yes`
* `runtime-call-site-requires`, default is `no`
* `runtime-skip-quantifiers`, default is `no`
* `run-code-analysis`, default is `no`
* `non-null-obligations`, default is `yes`
* `bounds-obligations`, default is `yes`
* `arithmetic-obligations`, default is `yes`
* `enum-obligations`, default is `yes`
* `redundant-assumptions`, default is `yes`
* `run-in-background`, default is `no`
* `show-squigglies`, default is `yes`
* `use-base-line`, default is `no`
* `emit-xml-docs`, default is `no`
* custom-rewriter-assembly` is a _string_, not specified by default
* `custom-rewriter-class` is a _string, not specified by default
* `lib-paths` is a _string, not specified by default
* `extra-rewrite-options` is a _string, not specified by default
* `extra-analysis-options` is a _string, not specified by default
* `base-line-file` is a _string, not specified by default
* `cache-analysis-results`, default is `no`
* `runtime-checking-level` can be one of
 * `Full`, this is the default
 * `PreAndPost`
 * `Preconditions`
 * `ReleaseRequires`
 * `None`
* `reference-assembly` can be one of
 * `None`
 * `Build`, this is the default
 * `DoNotBuild`
* `analysis-warning-level` is an _integer_, default is `0`
* `infer-requires`, default is `yes`
* `infer-ensures`, default is `yes`
* `infer-object-invariants`, default is `yes`
* `suggest-assumptions`, default is `no`
* `suggest-requires`, default is `yes`
* `suggest-ensures`, default is `yes`
* `suggest-object-invariants`, default is `yes`
* `disjunctive-requires`, default is `no`
