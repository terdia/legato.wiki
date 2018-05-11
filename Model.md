Legato Model are based solely on Laravel Eloquent ORM.

## Creating a Model

There are two ways to create a model:

1. Console command
1. Manually creating the file

**Console Command**

To create a model using console command simple type: 

`$ php Legato add:model User`

this will create a User class inside `app/models` off course you can also place the class inside a subdirectory like so

`$ php Legato add:model Foldername/User`

this will place the file inside `app/models/Foldername`

the generated class will look similar to the following:

```php

<?php

namespace App\Models;

use Legato\Framework\Fluent;

class User extends Fluent
{
    /**
     * Database fields that can be populated with mass assignment
     *
     * @var array
     */
    protected $fillable = [];
}

```
if you chooe to create your model manually ensure to add 

`use Legato\Framework\Fluent;` and `extend Fluent` class

**Table Names**

Note that we did not tell Eloquent which table to use for our User model. By convention, the "snake case", plural name of the class will be used as the table name unless another name is explicitly specified. So, in this case, Eloquent will assume the User model stores records in the users table. You may specify a custom table by defining a table property on your model:

```php

<?php

namespace App\Models;

use Legato\Framework\Fluent;

class User extends Fluent
{
    protected $table = 'my_users';
}

```

