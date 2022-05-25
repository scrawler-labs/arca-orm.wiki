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

## one-to-many
To save two tables with one-to-many relation just pass multiple children models to parent model with key as "selfChildList"
`$parent->selfChildList = [$child_one,$child_two]` Arca will save all records for you and create a one-to-many relation amongst them, to do this Arca adds a key `parent_id` to the child table

```php

//Saving record
$burger = $db->create('food');
$burger->name = 'burger';
$burger->price = 100;

$pizza = $db->create('food');
$pizza->name = 'pizza';
$pizza->price = 220;

$restaurant = $db->create('restaurant');
$restaurant->name = 'Food Joint';
$restaurant->selfFoodList = [$burger,$pizza];
$restaurant->save(); // restaurant_id will be added as foreign key to food table

// Retrieving one-to-many relation;
$restaurant = $db->get('restaurant',1);
$foods = $restaurant->selfFoodList;
foreach($foods as $food){
print($food);
}

 

```