# 2. Option A: plugin-shipped mixins + one generated stub

## Idea

Do for plugins exactly what core does for itself, and connect the pieces with
one PHPStan stub file.

1. Each plugin generates and commits its own `Mixins\Builder` and
   `Mixins\Chain` interfaces with FluentGen, the same way `bin/console
   lint:mixin` does here.
2. The installer (report 1, R2) writes one stub. The stub adds a `@mixin` line
   per plugin to `ValidatorBuilder` and to `Chain`.
3. The installer package is also a `phpstan-extension`. So
   `phpstan/extension-installer` loads its neon, and the neon points at the
   stub.

The app developer runs `composer require acme/validation-brazil` and nothing
else.

## What the plugin ships

```php
namespace Acme\Validation\Brazil\Mixins;

use Respect\Validation\Mixins\Chain as CoreChain;

interface Builder
{
    /** @return CoreChain<string> */
    public static function cnpj(): CoreChain;

    /** @return CoreChain<mixed> */
    public static function notCnpj(): CoreChain;
}

/** @template-covariant TSure */
interface Chain
{
    /** @return CoreChain<TSure> */
    public function cnpj(): CoreChain;

    /** @return CoreChain<TSure> */
    public function notCnpj(): CoreChain;
}
```

## What the installer generates

```php
namespace Respect\Validation {
    /**
     * @mixin \Respect\Validation\Mixins\Builder
     * @mixin \Acme\Validation\Brazil\Mixins\Builder
     */
    final readonly class ValidatorBuilder {}
}

namespace Respect\Validation\Mixins {
    interface Builder {}

    /**
     * @template-covariant TSure
     * @mixin \Respect\Validation\ValidatorBuilder
     * @mixin \Acme\Validation\Brazil\Mixins\Chain<TSure>
     */
    interface Chain {}
}

namespace Acme\Validation\Brazil\Mixins {
    interface Builder {}

    /** @template-covariant TSure */
    interface Chain {}
}
```

Plus a neon file with `stubFiles: [generated/validation.stub]`.

## What the spike verified

With this exact shape, on PHPStan 2.4.1 at level 8:

- `v::something()->assert($x)` passes and narrows `$x` to `string`.
- `v::intType()->something(5)`, `v::notSomething()`,
  `v::another()->something()->intType()->notSomething()`,
  `v::key('a', v::something())` and `v::nullOrIntType()->another()` all pass.
- PHPStan reports `v::something('wrong')` as a wrong argument type.
- PHPStan still reports `v::nope()` as undefined.

The spike found three rules the hard way:

- **Two stubs cannot declare the same class.** PHPStan stops with
  `Class Respect\Validation\ValidatorBuilder declared multiple times`. So
  plugins can't each ship their own stub, and one central place has to generate
  it. This is why the installer exists.
- **A class that exists only in a stub does not exist.** The mixin interfaces
  have to be real PHP files. With the methods in the stub alone, PHPStan gave
  `undefined method` again.
- **Every class the stub mentions needs an empty shell in the stub.** Without
  it, the stub validator reports `@mixin contains unknown class`. The shells
  don't remove the real methods.

## Good

- It works with the current code. `ValidatorBuilder`, the core mixins and Fluent
  don't change.
- Narrowing behaves the same as for core validators, because it's the same
  mechanism.
- The generated part is tiny and has no logic: a list of class names.
- Plugin CI can check that its mixins are up to date, like core CI does.
- The mixin files are real code. An IDE or an agent that reads the plugin sees
  the method signatures.

## Bad

- Plugin authors need FluentGen in their dev setup. We need a shared command for
  this (`vendor/bin/respect-validation mixins`), or authors will copy
  `LintMixinCommand`.
- FluentGen finds prefixes by scanning the source directory. A plugin directory
  has no `Not` or `NullOr` class, so to generate `notCnpj()` FluentGen has to
  accept prefixes from another namespace. Not verified; likely a FluentGen
  change.
- The mixins can go stale. A plugin can release a validator without generating
  its mixins again, and only plugin CI catches that.
- The stub is written for PHPStan. I don't expect PhpStorm to connect `v::` to
  the plugin interfaces from it, but nobody tested that. IDEs matter less to me
  now, so this may be fine.
- It needs the Composer plugin from report 1.

## Variant: the installer generates everything

The installer could run FluentGen itself over every plugin namespace, and write
the mixin interfaces into its own directory. Then plugins ship validators and
nothing else.

- Good: zero work for plugin authors, never stale.
- Bad: FluentGen (with `nette/php-generator`) becomes a dependency of every
  project that uses this. Code generation runs inside `composer install`. And
  if reflection fails in one plugin, the install breaks.

I'd start with plugin-shipped mixins, and only move to this if authors find the
generation step too much.

## Work to do

1. Composer plugin: collect `extra`, write `GeneratedConfig.php`, the stub and
   the neon.
2. `ContainerRegistry`: take the default namespaces from `GeneratedConfig` when
   it's there.
3. FluentGen: generate for a plugin namespace against core prefixes.
4. A generation command that plugin authors can reuse.
5. Docs: "Writing an extension package".
