* [Server Requirements](#server-requirements)
* [Installation Instructions](#installation-instructions)

## Server Requirements
These are some technical requirements to run the application, Make sure you have them all enabled:
* PHP 7.2 or newer
* OpenSSL
* PDO
* JSON
* Mbstring
* Ctype

## Installation Instructions
### Composer
Install Wester in your directory via Composer.

```bash
composer create-project wester/wester
```
Open the `Web.php` file which is placed in `./app/Config/` with any editor that supports php syntaxes.

### Specify the path
Here we've got a piece of code like this, where specifying the path to the framework is required.

```php
// Path to the framework
$config['path'] = '';
```

### Application Key
In the same `./app/Config/Web.php` file, Scroll down and find this part.

```php
// Application Key
$config['key'] = '';
```
> Your application key must be 16 characters long.


### First meeting
We assume that your enviroment address is `http://localhost/`
By hitting the address you should see a _Welcome page_, Otherwise something is going wrong with your application!