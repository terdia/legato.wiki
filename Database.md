The legato framework makes it easy for you to connect and manipulate database content via support for Laravel Eloquent ORM out of the box.

## Connecting to a Database

To establish a connection to the database simple update you `.env` file with the following:

```.env

DB_DRIVER=mysql 
DB_HOST=localhost
DB_NAME=db_name
DB_USERNAME=db_username
DB_PASSWORD=db_password

```

### Querying the Database

Querying the database is super easy, if you already know how to use Laravel Query builder then you are good to go, let consider a basic example, retrieving all records from the users table


```php

<?php

use Legato\Framework\Connection as DB;

$users = DB::table('users')->get();

```

The get method returns an `Illuminate\Support\Collection` containing the results where each result is an instance of the `PHP StdClass object`. You may access each column's value by accessing the column as a property of the object:

```php

<?php

 foreach ($users as $user)
 {
    echo $user->username;
 }

```




