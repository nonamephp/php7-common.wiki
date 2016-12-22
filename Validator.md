# Validator

+ Introduction
+ Basic Example
+ Validation Rules
+ Built-in Validators
+ Add Validator Types

## Add Validator Types

You can easily define your own validator types by calling the `addType()` method. 

```php
<?php
use Noname\Common\Validator;

$validator = new Validator();

// Add 'equals_2' validator type
$validator->addType('equals_2', [
    'extends' => 'numeric',
    'validator' => function ($value, $rule, $validator) {
        return $value === 2;
    }
]);
```