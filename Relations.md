Arca takes heavy lifting of relations from you and provide a simple and clean way to work with relations using simple NoSQL like approach 

## one-to-one

To save two tables with one-to-one relation just pass child model to parent model with key as child `$parent->child = $child` Arca will save both tables for you and create a one-to-one relation amongst them too.

```php

//Saving record
$engine = $db->create('engine');
$engine->name = 'straight six engine';
$engine->manufacturer = 'BMW';

$car = $db->create('car')
$car->name = 'BMW M340i';
$car->engine = $engine
$car->save();

// Retrieving one-to-one relation 
$car = $db->get('car',1);
print($car->engine);


```