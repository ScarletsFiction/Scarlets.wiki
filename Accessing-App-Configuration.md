### Get all configuration array reference
The sample below will return loaded configuration from `/config/` folder
```php
$config = Scarlets\Config::load('app');
/* 
  (App folder)/config/app.php -> `hostname` value
  $config['app.hostname'] = 'localhost';
*/
```

## Debugging
### Error warning
```php
Scarlets\Error::warning('Something happen');
```

### Log
```php
Scarlets\Log::message('Something happen');
```

### Trace
```php
Scarlets\Log::trace('Something happen');
```

### Register shutdown callback
```php
Scarlets::onShutdown(callback);
```

The callback will be called when the framework is going to shutdown