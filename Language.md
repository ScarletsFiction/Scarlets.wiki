You may need to assign the namespace to the top of your code
```php
use \Scarlets\Library\Language;
```

The default language are configured on `/config/app.php`.<br>
And the languages files are located on `/resources/lang/`.<br>

### get
```php
Language::get($key, $values = [], $languageID='')

// Example
$text = Language::get('time.current_date', [date('d M Y')], 'en');
```

This feature also available when you serving using `Serve::view`.

```php
<div class="my-view-template">
  <span class="description">
    <?= $lang::get('time.current_date', [date('d M Y')], 'en') ?>
  </span>
</div>
```