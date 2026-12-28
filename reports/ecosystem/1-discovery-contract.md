# 1. Discovery contract

Every option starts with the same step: a package has to be able to say "I ship
validators for Respect/Validation". I'd put that in `composer.json` and let a
Composer plugin read it. This report covers how a package says it, and who
reads it.

## The declaration

Do what `phpstan/extension-installer` and
`dealerdirect/phpcodesniffer-composer-installer` do: a Composer `type` plus an
`extra` key.

```json
{
    "name": "acme/validation-brazil",
    "type": "respect-validation-extension",
    "require": {
        "respect/validation": "^3.0"
    },
    "extra": {
        "respect-validation": {
            "namespaces": ["Acme\\Validation\\Brazil\\Validators"],
            "mixins": {
                "builder": "Acme\\Validation\\Brazil\\Mixins\\Builder",
                "chain": "Acme\\Validation\\Brazil\\Mixins\\Chain"
            }
        }
    }
}
```

- Runtime needs `namespaces`.
- Option A needs `mixins`. Option B ignores it.
- The `type` lets Packagist list the packages, which is how people find PHPStan
  extensions today.

## Who reads it

### R1. Nobody (status quo)

The app lists namespaces in `ContainerRegistry::createContainer()`.

- Good: no new code.
- Bad: it's not an ecosystem. You install a package and nothing happens until
  you edit the app, and PHPStan still fails.

### R2. A Composer plugin (`respect/validation-installer`)

On `composer install` and `composer update`, the plugin reads `extra` from all
installed packages. Then it writes a generated PHP file into its own directory,
for example:

```php
final class GeneratedConfig
{
    public const array NAMESPACES = ['Acme\\Validation\\Brazil\\Validators'];
    public const array MIXINS = [/* ... */];
}
```

When the class exists, `ContainerRegistry` uses it for the default of
`respect.validation.rule_factory.namespaces`. The same plugin can write the
PHPStan stub for Option A.

- Good: this is the pattern I asked about. One install sets up both runtime and
  PHPStan. The generated file is plain PHP, so opcache handles it.
- Bad: users have to allow the plugin (`allow-plugins`). It doesn't run with
  `--no-plugins` or `--no-scripts`. And it's one more package to maintain.

### R3. Runtime lookup, no plugin

`Composer\InstalledVersions::getInstalledPackagesByType('respect-validation-extension')`
gives the package names, and `getInstallPath()` says where they are. But
Composer's `installed.php` doesn't carry `extra`, so the namespaces have to come
from somewhere else. That can be `vendor/composer/installed.json`, which does
carry `extra`, the package's own `composer.json`, or a conventional
`respect-validation.php` that returns an array.

- Good: no plugin, no trust prompt.
- Bad: every process reads files, unless you add a cache. It does nothing for
  PHPStan, which still needs a generated stub or an extension.

### R4. Self-registration through `autoload.files`

The plugin ships a file that calls something like
`ContainerRegistry::addNamespace('Acme\\...')`.

- Good: nothing to build except a small static API.
- Bad: it's global mutable state and it depends on load order. It runs on every
  request, even when nobody uses validation. And it breaks as soon as the app
  calls `setContainer()` with its own container.

## Recommendation

R2. It's the only one that also solves the PHPStan side from the same input, and
users already know it from PHPStan and PHPCS.

Keep R1 working as the manual override. **Explicit container config wins over
discovered config.**

## Decisions this forces

1. **Shadowing.** `NamespaceLookup` returns the first namespace that has the
   class. If discovered namespaces go first, a plugin can replace `v::email()`
   and the app won't know. I'd put core first, then plugins, and I'd make
   the installer fail or warn when two packages declare the same short class
   name. Apps that really want to override would use explicit config.
2. **Plugin prefixes.** `notX` and friends work for plugin validators (the spike
   ran it). But the prefix list comes from the generated
   `PrefixConstants::COMPOSABLE`, so a plugin can't add a new prefix such as
   `eachX`. Either we say prefixes are core-only, or the contract carries them.
3. **Constructor dependencies.** `AutowiringLookup` gets constructor arguments
   from the container. A plugin validator that needs a service has no way to
   register a default definition. If that matters, the contract needs a
   `definitions` entry later. I'd leave it out of a first version.
4. **Flat namespaces.** FluentGen and FluentAnalysis both scan one directory,
   not sub-namespaces. The contract should say that one namespace maps to one
   flat directory.
