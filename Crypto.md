You may need to assign the namespace to the top of your code
```php
use \Scarlets\Library\Crypto;
```

The security configuration are stored on `/config/security.php`.<br>
The default cipher will be used if the cipher parameter was false.

This library is using `openssl` php extension.<br>
So make sure you have enabled it before use.<br>
And the available cipher are listed on [php documentation](http://php.net/manual/en/function.openssl-get-cipher-methods.php).

### encrypt
```php
Crypto::encrypt(text, pass=false, cipher=false, mask=false);
```

Set the mask parameter to true if you want to encode any symbol<br>
to text. Make sure you have change default `crypto_mask`<br>
on the configuration to improve security.

```php
$data = Crypto::encrypt('hello', 'secretcode', false, false);
// Output:
// Tst2nVw4sDMB5M5jwwSPiTp+Olh4QTRhek55YnF6VFdPUURYa1ZKbHc9PQ==
```

### decrypt
```php
Crypto::decrypt(encryptedText, pass=false, cipher=false, mask=false);
```

```php
$data = Crypto::decrypt('Tst2nVw4sDMB5M5jwwSPiTp+Olh4QTRhek55YnF6VFdPUURYa1ZKbHc9PQ==', 'secretcode');
// Output:
// hello
```
