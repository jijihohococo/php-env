# PHP ENV

This library is designed to retrieve environment-like variables from a text file.

## License

This package is open-source software licensed under the [MIT License](LICENSE.md).

## Table of Contents

- [PHP ENV](#php-env)
  - [Installation](#installation)
  - [Usage](#usage)
  - [Supported PHP Versions](#supported-php-versions)

## Installation

```bash
composer require jijihohococo/php-env
```

## Usage

Your text file should follow this format:

```txt
APP_NAME=test
DB_NAME=mysql
```

**Do not use spaces in your text file.**

First, specify the path to your text file:

```php
use JiJiHoHoCoCo\PHPENV\ENV;

ENV::set('file_path');
```

Then, retrieve your data:

```php
gete('APP_NAME');
```

## Supported PHP Versions

7.3, 7.4, 8.0, 8.1, 8.2, 8.3, 8.4, 8.5, 8.6