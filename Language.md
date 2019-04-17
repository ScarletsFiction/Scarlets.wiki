You may need to assign the namespace to the top of your code
```php
use \Scarlets\Library\Language;
```

The default language are configured on `/config/app.php`.<br>
And the languages files are located on `/resources/lang/`.<br>

### get
```php
Language::get($key, $values = [], $languageID='')
```

```php
$text = Language::get('time.current_date', [date('d M Y')], 'en');
```