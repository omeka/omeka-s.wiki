To configure Omeka S for a development server, you will need to make these changes / additions.

In `.htaccess` change

```
SetEnv APPLICATION_ENV "production"
```
to
```
SetEnv APPLICATION_ENV "development"
```

In `config/local.config.php`, add

```php
    'logger' => [
        'log' => true,
    ],
```
Log messages are written to `data/logs/application.log`

To add logging messages in your scripts, create a `logger` object via the `ServiceLocator $serviceLocator` with

```php
$logger = $serviceLocator->get('Omeka\Logger');
```
Many classes inject the `ServiceLocator`, and can return it with `$this->getServiceLocator();`

To use internal assests, such as a local copy of jQuery, add this to `local.config.php`

```php
    'assets' => [
        'use_externals' => false,
    ],
```