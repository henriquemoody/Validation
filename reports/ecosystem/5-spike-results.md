# 5. Spike results

With hand-written mixins and a hand-written stub, Option A passes on PHPStan
2.4.1, narrowing included. The installer and the mixin generation for plugins
don't exist yet, so nothing tested them. For Option B, the method lookup works,
but FluentAnalysis doesn't install here. The runs are below.

Environment: this worktree, PHPStan 2.4.1, level 8, `respect/fluent` 3.0.0.

The spike files are in
`/private/tmp/claude-501/s/093177689712/scratchpad/spike`. That directory is
temporary, and a reboot can clear it. The spike changed nothing in the
repository.

## Setup

A plugin validator outside the core namespace:

```php
namespace Acme\Validators;

#[Template('{{subject}} is something', '{{subject}} is not something')]
#[Assurance(type: 'string')]
final class Something extends Simple
{
    public function __construct(private readonly int $size = 3) {}
    public function isValid(mixed $input): bool { /* ... */ }
}
```

The PHPStan runs (1 to 6) analysed this usage file. `another()` exists only in
the mixins, not as a validator class. The outputs below shorten class names and
leave out file paths and error identifiers:

```php
v::something()->assert($x);  assertType('string', $x);   // line 8-9
v::intType()->something(5)->assert($x);                   // line 13
v::notSomething()->assert($x);                            // line 17
v::something('wrong');                                    // line 18, must fail
v::nope();                                                // line 19, must fail
v::intType()->with(new Something())->assert($x);          // line 23
assertType('int', $x);                                    // line 24
v::another()->something()->intType()->notSomething()->assert($x); // line 28
v::key('a', v::something())->assert($x);                  // line 29
v::nullOrIntType()->another()->check($x);                 // line 30
```

## Runtime

With `respect.validation.rule_factory.namespaces` set to
`['Acme\\Validators', 'Respect\\Validation\\Validators']`:

| Call | Result |
| --- | --- |
| `v::something()->isValid('abc')` | `true` |
| `v::notSomething()->isValid('abc')` | `false` |
| `v::nullOrSomething(2)->isValid(null)` | `true` |
| `v::intType()->something()->isValid('abc')` | `false` |
| `v::something()->validate('abcd')->getMessage()` | `"abcd" is something` |

Prefixes and constructor arguments work for plugin validators.

The last row looks odd, but it's correct. `'abcd'` fails the validator, and the
failure message is `"abcd" is something`, because the first `#[Template]`
argument is the failure message. The spike copied the wording from
`docs/custom-validators.md`, where the example reads as if the first argument
were the success text. Core validators use `must be ...` / `must not be ...`.
The doc example should do the same.

## Run 1: no configuration (baseline)

```
8:  Call to an undefined static method ValidatorBuilder::something()
9:  Expected type string, actual: mixed
13: Call to an undefined method Chain<int>::something()
17: Call to an undefined static method ValidatorBuilder::notSomething()
18: Call to an undefined static method ValidatorBuilder::something()
19: Call to an undefined static method ValidatorBuilder::nope()
24: Expected type int, actual: mixed
28: Call to an undefined static method ValidatorBuilder::another()
29: Call to an undefined static method ValidatorBuilder::something()
30: Call to an undefined method Chain<int|null>::another()
```

Line 24 is `with()` losing the narrowed type. It has nothing to do with plugins.

## Run 2: one stub, real mixin interfaces (Option A)

```
18: Parameter #1 $size of static method Acme\Mixins\Builder::something() expects int, string given
19: Call to an undefined static method ValidatorBuilder::nope()
24: Expected type int, actual: mixed
```

Lines 18 and 19 are the two errors that should be there. Line 24 is the same
`with()` loss as in the baseline. Everything else passes, including the
narrowing on line 9 and longer chains such as
`v::another()->something()->intType()->notSomething()`.

## Run 3: two stubs, one per plugin

```
Class Respect\Validation\ValidatorBuilder declared multiple times
Class Respect\Validation\Mixins\Chain declared multiple times
```

Stubs from several plugins can't be combined.

## Run 4: mixin interfaces declared only in the stub

Same errors as the baseline. **Stubs add PHPDoc to existing classes; they do not
create classes.**

## Run 5: stub without shells for the classes it references

Usage passes, but PHPStan reports the stub itself:

```
PHPDoc tag @mixin contains unknown class Acme\Mixins\Builder
PHPDoc tag @mixin contains unknown class Respect\Validation\Mixins\Builder
PHPDoc tag @mixin contains unknown class Acme\Mixins\Chain
```

Empty `interface X {}` shells in the stub fixed it.

## Run 6: minimal `MethodsClassReflectionExtension` (Option B)

The extension declared `something`, `notSomething` and `another` on
`ValidatorBuilder`, with no parameters and a fixed `Chain<string>` return type.

```
8:  Static call to instance method ValidatorBuilder::something()
13: Method ValidatorBuilder::something() invoked with 1 parameter, 0 required
17: Static call to instance method ValidatorBuilder::notSomething()
18: Call to method ValidatorBuilder::something() on a separate line has no effect
18: Method ValidatorBuilder::something() invoked with 1 parameter, 0 required
18: Static call to instance method ValidatorBuilder::something()
19: Call to an undefined static method ValidatorBuilder::nope()
24: Expected type int, actual: mixed
28: Static call to instance method ValidatorBuilder::another()
29: Call to method Chain<array|ArrayAccess>::assert() with string will always evaluate to false
29: Static call to instance method ValidatorBuilder::something()
30: Call to method Chain<string>::check() with *NEVER* will always evaluate to true
```

Line 19 should fail, and line 24 is the `with()` loss again. The other errors
come from the crude spike, not from the approach. What matters is
that PHPStan found the methods on `ValidatorBuilder` and, on line 13, on
`Chain<int>` through its `@mixin ValidatorBuilder`.

## Run 7: installing FluentAnalysis

```
composer require --dev --dry-run respect/fluent-analysis

respect/fluent-analysis[dev-main, 1.0.0, 2.0.0, 2.0.1] require respect/fluent ^2.0
-> found respect/fluent[2.0.0, 2.0.1] but it conflicts with your root composer.json require (^3.0)
```

## Not run

- The full core PHPStan suite with the generated stub loaded. One attempt gave
  no usable output, and the spike didn't repeat it.
- Psalm.
- Any Composer plugin code.
