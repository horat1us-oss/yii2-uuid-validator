# Yii2 UUID Validator
[![Latest Stable Version](https://poser.pugx.org/horat1us/yii2-uuid-validator/version)](https://packagist.org/packages/horat1us/yii2-uuid-validator)
[![Total Downloads](https://poser.pugx.org/horat1us/yii2-uuid-validator/downloads)](https://packagist.org/packages/horat1us/yii2-uuid-validator)
[![Test & Lint](https://github.com/horat1us-oss/yii2-uuid-validator/actions/workflows/php.yml/badge.svg?branch=master)](https://github.com/horat1us-oss/yii2-uuid-validator/actions/workflows/php.yml)
[![codecov](https://codecov.io/gh/horat1us-oss/yii2-uuid-validator/branch/master/graph/badge.svg)](https://codecov.io/gh/horat1us-oss/yii2-uuid-validator)
[![License](https://poser.pugx.org/horat1us/yii2-uuid-validator/license)](https://packagist.org/packages/horat1us/yii2-uuid-validator)

Simple validator that uses [ramsey/uuid](https://github.com/ramsey/uuid) to validate UUID in models etc.

Main purpose of this validator - use it instead of regular expression validator to prevent mistakes.

Compatibility: tested on PHP 8.4, PHP 8.5

## Installation
Using [packagist.org](https://packagist.org/packages/horat1us/yii2-uuid-validator):
```bash
composer require horat1us/yii2-uuid-validator:^1.0
```

## Usage
Just add it to rules of our `\yii\base\Model`:
```php
<?php

namespace App;

use Horat1us\Yii\UuidValidator;
use yii\base;

class Model extends base\Model 
{
    /** @var string attribute to be validated */
    public $uuid;
    
    public function rules() {
        return [
            [['uuid',], 'required',],
            [['uuid',], UuidValidator::class],   
        ];
    }
}
```

## License
[MIT](./LICENSE)
