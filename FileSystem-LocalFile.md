You may need to assign the namespace to the top of your code
```php
use \Scarlets\Library\FileSystem\LocalFile;
```

The filesystem configuration are stored on `/config/filesystem.php`.<br>
Then you can pass `{the storage name}/your/path` to the LocalFile function.

### load
Load contents from file
```php
LocalFile::load(path);
```

```php
$data = LocalFile::load('{app}/data/text.inf');
```

These function will be documented later
`load, size, append, prepend, createDir, put, search, lastModified, copy, rename, move, delete, read, tail, zipDirectory, extractZip, zipStatus`
