Legato Framework uses Nikic FastRoute for routing HTTP Request. 

## Where to Define Your Application Routes 

You should define your routes inside routes.php file which is located in the routes folder when you install a fresh copy of Legato there will be one route defined like so 

```
<php
$dispatcher = FastRoute\simpleDispatcher(function (FastRoute\RouteCollector $router){

    $router->addRoute('GET', '/', 'App\Controllers\IndexController@show');

   //add routes here
});
```

### Defining GET Routes

```
<?php

$router->addRoute('GET', '/about', 'App\Controllers\IndexController@about');
```

### Defining POST Routes

`$router->addRoute('POST', '/contact', 'App\Controllers\ContactController@save');`

The routes file should now look like so:

```php
<?php

$dispatcher = FastRoute\simpleDispatcher(function (FastRoute\RouteCollector $router){
    $router->addRoute('GET', '/', 'App\Controllers\IndexController@show');
    //add routes here

    $router->addRoute('GET', '/about', 'App\Controllers\IndexController@about');
    $router->addRoute('POST', '/contact', 'App\Controllers\ContactController@save');
});

return $dispatcher;
```

### Route Controller

When you define a route, you should also specify the fully qualified name of a controller and method that will be executed for example for the route /contact the controller is ContactController while the method to be executed is save, 'App\Controllers\ContactController@save'.

Nikic FastRoute supports all of the major HTTP Verb, to learn more visit [Nikic FastRoute](https://github.com/nikic/FastRoute)
