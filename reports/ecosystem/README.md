# Validator ecosystem: options

I want third-party packages to add validators that work as `v::myValidator()`,
and I want PHPStan to accept those calls without every app wiring things by
hand.

There are three ways to get there. My proposal is to start with Option A, the
generated stub. The reasons are below, and the details are in the reports:

| File | What it covers |
| --- | --- |
| [1-discovery-contract.md](1-discovery-contract.md) | How a package says "I ship validators", and who reads that |
| [2-option-generated-stub.md](2-option-generated-stub.md) | Option A: plugins ship mixins, and we generate one PHPStan stub |
| [3-option-phpstan-extension.md](3-option-phpstan-extension.md) | Option B: a PHPStan extension (FluentAnalysis) finds the methods at analysis time |
| [4-option-explicit-instances.md](4-option-explicit-instances.md) | Option C: no magic, `->with(new MyValidator())` |
| [5-spike-results.md](5-spike-results.md) | What the spike ran against PHPStan 2.4.1, and what came out |

## Where the library stands today

- **Runtime is solved.** Set `respect.validation.rule_factory.namespaces`, and
  `v::something()`, `v::notSomething()`, `v::nullOrSomething(2)` and
  `v::intType()->something()` all work for a validator in another namespace.
  The spike ran this.
- **Runtime is not automatic.** Each app has to list each plugin namespace in
  the container. Nothing finds the installed packages.
- **PHPStan knows only the 159 core validators.** It learns them from the
  generated `src/Mixins/*` interfaces, through `@mixin Builder` on
  `ValidatorBuilder`. A plugin validator gives
  `Call to an undefined static method ValidatorBuilder::something()`.
- **`Chain` has `@mixin ValidatorBuilder`.** What PHPStan learns about
  `ValidatorBuilder` also works in the middle of a chain. Options A and B both
  need this, and both spikes confirmed it.
- **`NamespacedValidatorFactory` is deprecated.** `FluentValidatorFactory` +
  `AutowiringLookup` replace it, so the ecosystem should build on the Fluent
  one.

## The options in one table

| | A: generated stub | B: PHPStan extension | C: explicit instances |
| --- | --- | --- | --- |
| `v::myValidator()` passes PHPStan | Yes (verified) | Yes in principle (method lookup verified) | Not applicable, you write `new` |
| Type narrowing on `assert()` | Yes, same as core (verified) | Needs extra work for `Chain<TSure>` | Lost after `with()` (verified) |
| Prefixes (`notX`, `nullOrX`) typed | Yes, if the plugin generates them | Yes, computed | No prefixes |
| Works today, without upstream changes | Yes | No: `fluent-analysis` requires `respect/fluent ^2.0`, this repo is on `^3.0` | Yes |
| Generated files | One small stub per project, mixins per plugin | None | None |
| Works with many plugins together | Yes, through one central stub | Yes, neon lists merge | Yes |
| Psalm | Probably (it supports stubs), not tested | No | Should work (plain method calls), not tested |
| New code to maintain | Small Composer plugin + FluentGen support for plugin namespaces | Changes in FluentAnalysis + a bridge package | A doc page, one line in the mixin generator |

## Recommendation

1. **Define one contract in `composer.json`** (`type` + `extra`). It says which
   namespaces and which mixin interfaces a package ships. Options A and B can
   both read it, so plugin authors don't depend on which one we pick. Report 1
   has the details.
2. **Start with Option A.** It's the only one the spike got fully working
   today on the PHPStan side, narrowing included, with no change to this
   repository. Finding plugins automatically at runtime does need a small change
   in `ContainerRegistry`. The moving part is small: one stub with a `@mixin`
   line per plugin.
3. **Do the cheap part of Option C anyway.** Document `->with(new X())` as the
   path that needs no tooling. Then make `with()` keep `Chain<TSure>`, so it
   stops dropping the narrowed type.
4. **Keep Option B as the later upgrade.** It's the nicer end state,
   because nothing is generated. But two things block it: FluentAnalysis
   doesn't support Fluent 3, and `ValidatorBuilder` is not a `FluentBuilder`.

We have to decide one thing before any of this: should a discovered plugin be
allowed to shadow a core validator? Today the first namespace wins. If plugins
go first, a plugin with an `Email` class silently replaces `v::email()`. See
report 1.

## Not verified

- How to build the Composer plugin. The spike only covered the PHPStan side.
- Whether FluentGen can generate prefix interfaces (`NotBuilder`, ...) for a
  plugin namespace that doesn't have the prefix classes itself.
- How Psalm, PhpStorm and DevSense behave with the stub.
- The full core PHPStan suite with the stub loaded. The run gave no usable
  output, and the spike didn't chase it.
