# PHP ENV Library

This library is aimed to get data like environment variable from text file

## License

This package is Open Source According to [MIT license](LICENSE.md)

## Table Of Contents

* [Installation](#installation)
* [Using](#using)

## Installation

```php

composer require jijihohococo/php-env

```

## Using

Your text file format should like that

```txt

APP_NAME=test
DB_NAME=mysql

```

<b>You must not use space in your text file.</b>

Firstly, you must declare your text file path

```php

use JiJiHoHoCoCo\PHPENV\ENV;

ENV::set('file_path');

```

And then you can get your data

```php

gete('APP_NAME');

```

## Supported PHP Versions

7.3, 7.4, 8.0, 8.1, 8.2, 8.3, 8.4, 8.5, 8.6