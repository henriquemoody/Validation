# 3. Option B: PHPStan extension (FluentAnalysis)

## Idea

We generate nothing. A PHPStan extension tells PHPStan at analysis time which
methods `ValidatorBuilder` has. It scans the registered namespaces and reads
constructor signatures and `#[Assurance]` attributes.

This is the nicer end state, but I wouldn't start with it, because it has the
most upstream work.

The Respect organisation already has this extension:
[Respect/FluentAnalysis](https://github.com/Respect/FluentAnalysis). Its README
describes this exact use case:

```neon
parameters:
    fluent:
        builders:
            - builder: Respect\Validation\ValidatorBuilder
              namespace: App\Validators
```

Entries from several neon files merge, so each plugin can add its own line.
`phpstan/extension-installer` picks them up from `extra.phpstan.includes`.

## What the spike found

**It cannot be installed here today.**

```
respect/fluent-analysis[dev-main, 1.0.0, 2.0.0, 2.0.1] require respect/fluent ^2.0
-> conflicts with your root composer.json require (^3.0)
```

**`ValidatorBuilder` is not a `FluentBuilder`.** FluentAnalysis registers its
return-type and type-narrowing extensions for
`Respect\Fluent\Builders\FluentBuilder`. `ValidatorBuilder` is a standalone
`final readonly class` with its own `__call`. So even after the version fix, we
would get the method lookup but not the narrowing.

**Core went the other way in June.** Commit `f46099a2` says: "Make validator
chains narrow types for IDEs and PHPStan without the FluentAnalysis
extension, driven entirely by the generated src/Mixins PHPDoc." Now the two
systems describe the same thing in two ways: FluentAnalysis types a chain as
`Builder<array{A, B}>`, core types it as `Chain<TSure>`. An extension for
plugins has to produce `Chain<TSure>` to mix with core methods in one chain.

**The mechanism itself works.** The spike used a throwaway
`MethodsClassReflectionExtension` that declares `something()` on
`ValidatorBuilder`. PHPStan then found it as `v::something()`. It also found it
in the middle of a chain, `v::intType()->something()`, through `Chain`'s
`@mixin ValidatorBuilder`. The spike was crude (no parameters, not static, fixed
return type), so PHPStan reported other errors, but not "undefined method".

**A plugin cannot just ship the neon line.** PHPStan rejects parameters it
doesn't know. A plugin with `parameters.fluent.builders` in its neon breaks
analysis for every app that doesn't have FluentAnalysis installed. Either each
plugin requires FluentAnalysis, which pulls PHPStan into production installs, or
a bridge package reads the Composer contract from report 1 and feeds the
namespaces to the extension. The bridge is the better choice.

## Good

- No generated files, so nothing goes stale. A new validator has types as soon
  as the class exists.
- If a validator class is deprecated, the method is too.
- Plugin authors ship only validators and the `extra` declaration.
- FluentAnalysis already has most of the hard part, written and tested.

## Bad

- It's blocked on upstream: FluentAnalysis has to support Fluent 3.
- We have to decide on narrowing. Either FluentAnalysis learns to return
  `Chain<TSure>` for builders that are not a `FluentBuilder`, or we move
  `ValidatorBuilder` onto `FluentBuilder` and drop the generated narrowing. The
  second undoes `f46099a2`.
- It's PHPStan only. No Psalm, and no help for an IDE that doesn't run PHPStan.
- Method signatures live in memory, not in files. An agent can only learn them
  by running PHPStan or reading the validator class.
- Discovery uses PSR-4 prefixes from the Composer class loader and a flat
  `glob('*.php')`. It doesn't find classes
  that are only in a classmap, or in sub-namespaces.
- Analysis reflects every plugin class at boot.

## Work to do

1. FluentAnalysis: support `respect/fluent ^3.0`.
2. FluentAnalysis: narrowing for a builder that is not a `FluentBuilder`, with
   `Chain<TSure>` as the return type, or the alternative above.
3. A bridge package (`respect/validation-phpstan`, type `phpstan-extension`)
   that requires FluentAnalysis and turns the Composer contract into
   `fluent.builders` entries.
4. Decide what happens to `src/Mixins` for core: keep both systems, or let the
   extension take over.

## When to pick this

Pick it when the Fluent packages work together again and we want core and plugins
on one mechanism with no generated code. Not as the first step: it has the most
upstream work before a plugin author gets anything from it.
