Welcome to the wp-rom wiki ! 

This documentation only covers the specific points of this library, if you want to know more about Eloquent, the easiest is to look at [the documentation of Eloquent](https://laravel.com/docs/11.x/eloquent).


## Installation

**Requirements**

The server requirements are basically the same as for [WordPress](https://wordpress.org/about/requirements/) with the addition of a few ones :

- PHP >= 8.2
- [Composer](https://getcomposer.org/)

**Installation**

You can use [Composer](https://getcomposer.org/). Follow the [installation instructions](https://getcomposer.org/doc/00-intro.md) if you do not already have composer installed.

~~~bash
composer require dbout/wp-orm
~~~

In your PHP script, make sure you include the autoloader:

~~~php
require __DIR__ . '/vendor/autoload.php';
~~~

🎉 You have nothing more to do, you can use the library now! Not even need to configure database accesses because it's the `wpdb` connection that is used.


## Facades 

[Facades](https://laravel.com/docs/facades) provide a "static" interface to classes that are available in the application's [service container](https://laravel.com/docs/container). Laravel contains several facades including `DB` which is used to easily access the database.

If you want to use the facades, you must initialize the container yourself. The simplest solution for is to create a `mu-plugin`, here’s an example :

```php
use Dbout\WpOrm\Orm\Database;
use Illuminate\Container\Container;
use Illuminate\Support\Facades\Facade;

$container = new Container();
$container->instance('db', Database::getInstance());
Facade::setFacadeApplication( $container );
```

You can now use the `DB` facade without any problems :

```php
use \Illuminate\Support\Facades\DB;

$count = DB::raw('count + 1');
```