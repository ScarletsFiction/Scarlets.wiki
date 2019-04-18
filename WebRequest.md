You may need to import this feature on top of your code.
```php
use \Scarlets\Library\WebRequest;
```

### loadURL
Web Request with curl extension
```php
WebRequest::loadURL($url, $options = null)
```

`url` can also be an array if you would like to do parallel request in a time.

```php
$data = WebRequest::loadURL('https://www.google.com', [
    'ssl'=>false, // Skip ssl verification
    'header'=>['some'=>'header'],
    'data'=>['key' => 'value'],
    # If you have deep key value data you
    # should use `JSON_POST` for the method
    'method'=>'POST',
    'cookiefile'=>'path/to/file',
    'cookie'=>'urlencoded=data',
    'limitSize'=>10, // In KB
    'proxy'=>['ip' => '127.0.0.1', 'port' => 8000],
    'returnheader' => true // Return header only
]);
```

### giveFiles
Send file from this server to client browser
```php
WebRequest::giveFiles($filePath, $fileName = null)
```

### download
Download file from other server to local file.<br>
Multiple file download also supported.
```php
WebRequest::download($assocArray, $options = null)

// Example:
WebRequest::download([$fromURL => $toPath], [
  /* This $options is similar like loadURL */
]);
```

### contentSize
Get `Content-Size` of an URL
```php
WebRequest::contentSize($url);
```

### receiveFile
Receive uploaded file from client browser to this server
```php
WebRequest::receiveFile($field, $dirPath, $allowedExt, $fileName = null);

// Example
<input name="myFile" type="file">

WebRequest::receiveFile('myFile', '/home/storage', ['css', 'js', 'png']);
```

Make sure you limit the allowed extension to<br>
avoid security issue.