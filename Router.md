## WebRouter
This webrouter will help you route any URL Request<br>
All route should be placed on `/routes/` folder
The router priority is:
1. status.php (HTTP status)
2. api.php (API Router)
3. web.php (Web Router)

### Route by Request Method
> Route::get(pattern, callback, options='');
The accepted request method are `get`, `post`, `delete`, `put`, `options`.

The allowed match pattern are started with parameter index<br>
And followed by:
1. `:` (Regex)
2. `?` (Optional)

The parameter index for example below is `0` and the regex `[A-Za-z]+`
```php
Route::get('/text/{0:[A-Za-z]+}', function($text = ['world']){
    // Serve::raw("Hello, $text[0]");
    return "Hello, $text[0]";
});
```

### Serve views
The views folder are located on `/resources/views/` folder
> Serve::view(file, parameter);

```php
Route::get('/', function(){
    Serve::view('hello', ['message' => 'World']);
}, 'name:home');
```

You can easily access the `message` parameter from target views like below
```php
<p class="msg"> <?= $message ?> </p>
```

or maybe obtaining `POST, GET` request with
```php
<p class="msg"> <?= $p['anything'] ?> </p>
<p class="msg"> <?= $q::post('anything') ?> </p>
```

If you're using frontend MVW framework, you can obtain dynamic view only by set `isStatic` to true for static view.

### Namespace Router group
> Route::namespace(namespace, callback);

```php
Route::namespaces('App\Http\Controllers', function(){
    // Class controller at "App\Http\Controllers" Namespace

    // Call 'route' function on "User\Home" Class
    Route::get('/user/{0}', 'User\Home::route');
});
```

### URL Prefix group
> Route::prefix(prefix, callback);

```php
Route::prefix('admin', function(){
    Route::get('users', function(){
        // Matches The "/admin/users" URL
        Serve::raw("Hi admin!");

        // Or route to User List
        Route::route('list.users');
    });
});
```

### Router name group
> Route::name(name, callback);

```php
Route::name('list', function(){
    Route::get('users', function(){
        // Route assigned name "list.users"
        Serve::raw("User List");
    }, 'name:users');
});
```

### Domain Router
> Route::domain(domain, callback);

```php
Route::domain('{0}.framework.test', function($domain){
    Route::get('/home/{0}', function($query){
        // Will be available on "*.framework.test" domain
    });
});
```

### Middleware Router group
> Route::domain(domain, callback);

```php
Route::middleware('limit:2,60', function(){
    Route::get('limit', function(){
        Serve::raw("Limited request");
    });
});

// Or you could also set the middleware from request method's router
Route::get('limit', function(){
    Serve::raw("Limited request");
}, 'limit:2,60');
```

### Registering middleware for router
```php
Route\Middleware::$register['limit'] = function($request = 2, $seconds = 30){
    $total = Cache::get('request.limit', 0);

    if($total < $request){
        // Set expiration when it's the first request only ($total == 0)
        $expire = $total === 0 ? $seconds : 0;

        // Put the request count on cache
        Cache::set('request.limit', $total + 1, $expire);

        // Continue request
        return false;
    }

    // Block request
    else{
        Serve::status(404);
        return true;
    }
};
```