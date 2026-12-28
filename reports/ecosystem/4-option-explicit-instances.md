# 4. Option C: explicit instances

## Idea

Plugin validators don't go through `v::`. They are plain objects:

```php
use Acme\Validation\Brazil\Validators\Cnpj;

v::stringType()->with(new Cnpj())->assert($input);
v::init(new Cnpj())->assert($input);
v::not(new Cnpj());
v::key('document', new Cnpj());
```

`ValidatorBuilder::with()` and `init()` already exist. PHPStan is happy today,
because every call is a real method and a real constructor.

I'd document this as the fallback whatever else we pick. It only makes sense as
the whole answer if we decide the ecosystem isn't worth a Composer plugin.

## What the spike verified

`v::intType()->with(new Something())->assert($x)` passes PHPStan with no
configuration.

It has one defect: **`with()` drops the narrowed type.** After
`v::intType()->with(...)->assert($x)`, `$x` is `mixed`, not `int`. PHPStan
reaches `with()` through `@mixin ValidatorBuilder`, and `with()` returns `self`,
so the `Chain<int>` is lost.

## Good

- It works now. No installer, no generation, no PHPStan extension.
- There is no namespace lookup, so plugins can't shadow core or collide with
  each other.
- PHPStan checks the constructor arguments, and any IDE completes them.
- It should work the same in Psalm, because these are plain method calls. Not
  tested.
- We have nothing to maintain.

## Bad

- It's not `v::cnpj()`. People pick this library for the fluent style, and
  plugin validators would look second-class next to core ones.
- No prefix sugar. `v::notCnpj()` becomes `v::not(new Cnpj())`.
- Container autowiring doesn't apply to `new`. If a validator depends on
  services, you build it by hand.
- If we later move core validators into packages, every call site changes from
  `v::cnpj()` to `->with(new Cnpj())`. That's a breaking change, so this option
  doesn't help us shrink core.

## Cheap improvements worth doing regardless

1. Add `with()` to the generated `Chain` as a terminal-style method that returns
   `Chain<TSure>`, so narrowing survives. `LintMixinCommand` already declares
   `assert`, `check` and `isValid` this way.
2. Rewrite `docs/custom-validators.md`. It still says "the `Factory` class"
   creates validators, and it asks for "an exception to go with the validator".
   Neither is true anymore. Show `with(new X())` first, as the path that needs
   no setup, and namespaces second.

## When to pick this

Always, as the documented fallback. As the only answer, if we decide the
ecosystem isn't worth a Composer plugin. It doesn't get us to "install a
package and `v::cnpj()` works".
