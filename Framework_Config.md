The configuration files are located at `/config/` for every library. But you could also access it's value from the PHP like below.

```php
use Scarlets\Config;

$value = Config::get('cache', 'cache_storage');
# Load /config/cache.php

Scarlets\Config::set($filename, $key, $value);
# Set configuration for current process only
```

The framework defined configuration is located at `$registry`.
```php
Scarlets::$registry = [
    'path.framework'=>'/vendor/scarletsfiction/scarlets/',
    'path.app'=>'/',
    'path.public'=>'/public',
    'path.views'=>'/resources/views',
    'path.plate'=>'/resources/plate',
    'path.lang'=>'/resources/lang',
];
```

The `Scarlets::$registry` can also being accessed from configuration file with `$frame['key']`. You will find it somewhere after you explore the example folder in this repository.