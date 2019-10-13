* [App Bundles](#app-bundles)
* [Other Projects](#other-projects)

## App Bundles
In the App Bundles section, all external software packages are placed. This is to prevent the packages from interfering with the framework system.

### Register a new package
1. Put your package in the `./app/Transit/AppBundles/...` directory.
2. Add `AppBundles\` to your package namespaces.

> Note! You may want to access your package without prefixing `AppBundles` to the package namespace,
If so, open the `./app/Powerhouse/Bundles/Registrar.php` file and specify an absolute path to the package, By the way we need to avoid the second step.

Here's an example package called `Carbon`:

```php
CONST CLASS_ALIASES = [
    ...

    // Register your package if you don't want to access it with the prefix AppBundles
    'Carbon\\' => 'App\\Transit\\AppBundles\\Carbon\\src\\Carbon\\'
];
```
```php
use Carbon\Carbon;
...
```

### Access Packages

To access a package:
```php
use AppBundles\PathToPackage\PackageName;

$package = new PackageName();
$package->doSomething();
```

## Other Projects

To increase security and the power of the framework, We have used different sections of other projects.

Below you can obtain information about these projects and the sections used in this framework.

### Laravel
Laravel is a free, open-source PHP web framework, created by Taylor Otwell and intended for the development of web applications following the mvc architectural pattern and based on Symfony.

* Encryption/Encrypter
* Encryption/Traits/Ciphers
* Support/Arr
* Support/Str
* Support/HtmlString
* Support/Pluralizer
* Support/InteractsWithTime
* Support/Traits/Macroable

### Doctorine/Inflector
Doctrine Inflector is a small library that can perform string manipulations with regard to uppercase/lowercase and singular/plural forms of words.

```php
use AppBundles\Doctrine\Inflector;
```

### Carbon
A simple PHP API extension for DateTime.

```php
use Carbon\Carbon;
```

### Curl
Custom PHP curl library.

```php
use AppBundles\Curl\Curl;
```

### Convertor
A PHP unit conversion library.

```php
use AppBundles\Olifolkerd\Convertor\Convertor;
```