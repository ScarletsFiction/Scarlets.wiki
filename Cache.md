You may need to assign the namespace to the top of your code
```php
use \Scarlets\Library\Cache;
```

Before you use this library, you must set the configuration in `/config/cache.php`.
The currently supported driver is `localfile`.

The default storage can be set with `cache_storage` and you can use the cache library like below

```php
Cache::set('timestamp', time());

// If you want to use another cache storage
Cache::set('{storage2}/timestamp', time());
```

### get
```php
Cache::get($key, $defaultValue=null);
```

The example below will return data from `timestamp` key<br>
but if the key was not found or expired, then it will return<br>
default value.

```php
$data = Cache::get('timestamp', 0);
```

### set
```php
Cache::set($key, $value, $seconds=0);
```

The example below will set `time()` on timestamp key<br>
and expired after 20 second.

```php
$data = Cache::set('timestamp', time(), 20);
```

### has
```php
Cache::has($key);
```
The returned value will be either `true` or `false`. If the cache was already expired it will return false.

### pull
```php
Cache::pull($key, $default=null);
```
This function is similar to `get`. But after you pulled the data, the cache will immediately removed.

### forget
```php
Cache::forget($key);
```
By using forget, it will force expiration of a key and remove associated data about it.

### flush
```php
Cache::flush($key='*');
```
Flushing cache will remove all available cache.

### extendTime
```php
Cache::extendTime($key, $seconds);
```
This feature will help you extend time of a key, but if the key was already expired this function will return false.