You may need to assign the namespace to the top of your code
```php
use \Scarlets\Library\Cache;
```

### get
```php
Cache::get(key, default=null);
```

The example below will return data from `timestamp` key<br>
but if the key was not found or expired, then it will return<br>
default value.

```php
$data = Cache::get('timestamp', 0);
```

### set
```php
Cache::set(key, value, seconds=0);
```

The example below will set `time()` on timestamp key<br>
and expired after 20 second.

```php
$data = Cache::set('timestamp', time(), 20);
```

These function will be documented later
`has, pull, forget, flush, extendTime`