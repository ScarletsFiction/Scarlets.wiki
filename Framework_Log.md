The default logging is configured in `/config/app.php` at `log` section.

If you want to output text in the log.
```php
\Scarlets\Log::message("text");
```

Shortcut for above function.
```php 
\Scarlets\log("text");
```

If you want to trace the execution of your script.
```php
\Scarlets\Log::trace("text");
```