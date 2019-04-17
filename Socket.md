You may need to assign the namespace to the top of your code
```php
use \Scarlets\Library\Socket;
```

### create
This function will open new socket server that able<br>
to process multiple request at the same time.
```php
Socket::create(address, port, readCallback, connectionCallback=0)
```

```php
Socket::create('localhost', 8000, function($socketResource, $data){
    echo("Data received:");
    print_r($data);
}, function($socketResource, $status){
    echo("Someone $status");
});
```

### simple
This function will open new socket server than able<br>
to process single request at the a time.
```php
Socket::simple(address, port, readCallback)
```

```php
Socket::simple('localhost', 8000, function($socketResource, $data){
    echo("Data received:");
    print_r($data);
});
```

### ping
```php
Socket::ping(domain, port=80)
```