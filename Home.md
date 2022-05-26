## Requirements
- PHP 8.1 or greater
- PHP PDO or other supported database adapter
- Mysql, MariaDB, Sqlite or any other supported database. check the list [here](https://github.com/scrawler-labs/arca-orm/wiki/1.-Database-and-Drivers) 


## Installation
You can install Arca ORM via Composer. If you don't have composer installed , you can download composer from [here](https://getcomposer.org/download/)

```
composer require scrawler/arca
```

## Setup
```php
   <?php
    include './vendor/autoload.php'
    
    $connectionParams = array(
        'dbname' => 'YOUR_DB_NAME',
        'user' => 'YOUR_DB_USER',
        'password' => 'YOUR_DB_PASSWORD',
        'host' => 'YOUR_DB_HOST',
        'driver' => 'pdo_mysql', //You can use other supported driver this is the most basic mysql driver
    );

    $db =  new \Scrawler\Arca\Database($connectionParams);
```

## Next Steps
- [Database and Drivers](https://github.com/scrawler-labs/arca-orm/wiki/1.-Database-and-Drivers)
- [Models and Collection](https://github.com/scrawler-labs/arca-orm/wiki/2.-Models-and-Collection)
- [CRUD](https://github.com/scrawler-labs/arca-orm/wiki/3.-CRUD)
- [Finding (Query)](https://github.com/scrawler-labs/arca-orm/wiki/4.-Finding-(Query))
- [Relations](https://github.com/scrawler-labs/arca-orm/wiki/5.-Relations)
- [Collections](https://github.com/scrawler-labs/arca-orm/wiki/6.-Collections)

## Reaching out 
- If you are stuck or having trouble in documentation fell free to open a issue [here](https://github.com/scrawler-labs/arca-orm/issues)
- You can send me a mail at itspranjalpandey@gmail.com and I would try to reply to you query
- You can send me tweet at @_itspranjalpandey_ on twitter
- If you would like to spread the word please do use #arcaorm #scrawler

<div align="right"><h4><a href="https://github.com/scrawler-labs/arca-orm/wiki/1.-Database-and-Drivers">Next: Database & Drivers > </a></h4></div>
