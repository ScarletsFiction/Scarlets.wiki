You may need to assign the namespace to the top of your code
```php
use \Scarlets\Library\WebRequest;
```

### loadURL
Web Request with curl extension
```php
WebRequest::loadURL(url, data="")
```

`url` can also be an array if you would like to do paralel request in a time.

```php
$data = WebRequest::loadURL('https://www.google.com', [
    'ssl'=>false, // Skip ssl verification
    'header'=>['Some: header'],
    'post'=>['data' => 'anything'],
    /*
    'method'=>'post',
    'cookiefile'=>'path',
    'cookie'=>'urlencoded=data',
    'limitSize'=>10, // In KB
    'proxy'=>['ip' => '127.0.0.1', 'port' => 8000],
    'returnheader' => true // Return header only
    */
]);
```

### giveFiles
From this server to client browser
```php
WebRequest::giveFiles(filePath, fileName = null)
```

### download
From other server to local file
```php
WebRequest::download(from, to, type="curl")
```

### receiveFile
From client browser to this server
```php
WebRequest::receiveFile(directory, allowedExt, rename='')
```

Make sure you limit the allowed extension to<br>
avoid security issue
> allowedExt = ['css', 'js', 'png']