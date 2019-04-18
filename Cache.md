You may need to import this feature on top of your code.
```php
use \Scarlets\Library\Cache;
```

Before you use this library, you must set the configuration in `/config/cache.php`.
The currently supported driver is `localfile`.

The default credential can be set with `cache_storage` and you will need to connect to the cache like below

```php
$cache = Cache::connect($credential=null);
```

### get
```php
$cache::get($key, $defaultValue=null);
```

The example below will return data from `timestamp` key<br>
but if the key was not found or expired, then it will return<br>
default value.

```php
$data = Cache::get('timestamp', 0);
```

### set
```php
$cache::set($key, $value, $seconds=0);
```

The example below will set `time()` on timestamp key<br>
and expired after 20 second.

```php
$data = $cache::set('timestamp', time(), 20);
```

### has
```php
$cache::has($key);
```
The returned value will be either `true` or `false`. If the cache was already expired it will return false.

### pull
```php
$cache::pull($key, $default=null);
```
This function is similar to `get`. But after you pulled the data, the cache will immediately removed.

### forget
```php
$cache::forget($key);
```
By using forget, it will force expiration of a key and remove associated data about it.

### flush
```php
$cache::flush($key='*');
```
Flushing cache will remove all available cache.

### extendTime
```php
$cache::extendTime($key, $seconds);
```
This feature will help you extend time of a key, but if the key was already expired this function will return false.