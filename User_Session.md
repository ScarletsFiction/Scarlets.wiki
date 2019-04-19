You may need to import this feature on top of your code.
```php
use \Scarlets\Library\User\Session;
```
The session configuration are stored on `/config/session.php`.

This feature is supposed for handling user session who was accessing the website server. The session can be saved inside the client browser using cookies or server database. When you're using this library, it will automatically add `sessions` table on the database if not exist.

**It's better for not using the build-in server when using this feature.**

## Initialize Session Handler
When you're using this feature, this will automatically being initialized by the framework. After the session was initialized, the data from database and client side session data will be loaded.
```php
Session::$sify = []; // From Client
Session::$data = []; // From Database

# The current Session ID
Session::$ID = false; // Numeric ID
Session::$TextID = ''; // Text ID
Session::$FullTextID = ''; // SFSession
```

### Storing session data in the client-side
By storing the data in the client side, you will have to prevent any body response being sent before the `Set-Cookie` header was being sent. This will return true on success.

```php
// Set the data and the send it to the client.
Session::$sify = [
    'key'=>'value'
];
Session::saveSify($force = false);

// Or another alternative for setting and saving data
Session::sify([
    'key'=>'value'
]);
```

### Storing session data in the server database
When storing session data to the server database, the data will be automatically saved when the App was finished.

```php
Session::$data = [
    'key'=>'value'
];
```

But in some case, you can immediately save the session to the database. When the SessionID is exist in the database, this will try to update it. But If you force set `$new` to true, this will create different session.

```php
$id = Session::save($new = false);
```

### Destroy Cookies and current session
This will help you to remove the current session on the client browser and the database server.

```php
Session::destroy($justCookies = false);
```