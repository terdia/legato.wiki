Legato framework supports two main templating engine out of the box; Twig and Blade.

The default template engine is Twig, of course, you can easily switch to Blade or use raw PHP if you like, to change your template engine update your .env file as follow:

### Default 

```
TEMPLATE_ENGINE=twig
```

### updated 

```
TEMPLATE_ENGINE=blade
```

## Creating a View

Typically all views should be created inside ```resources/views``` folder