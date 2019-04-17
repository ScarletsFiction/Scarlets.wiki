The user defined command are editable on `/routes/console.php`<br>

### Define command
> Console::command(pattern, callback, info='');
```php
Console::command('echo {*}', function($message){
    echo($message);
});
```

### Use invisible writting
> Console::hiddenInput();
```php
Console::command('input', function(){
    echo("Type something invisible: ");
    print_r("Result: ".Console::hiddenInput());
}, 'Type something');
```

### Change text color
> Console::chalk(text, color);
```php
Console::command('echo {*}', function($message){
    echo(Console::chalk("Computer> $message", 'yellow'));
});
```

### Match more pattern
> Console::args(pattern, callback);

```php
Console::command('echo {*}', function($all){
    Console::args('{0} {1}', function($name, $message){
        echo("$name> $message");
    });

    // Check if args above was not being called
    if(!Console::$found)
        echo "Computer> $all";
});
```

### Adding help section
> Console::help(text, color);
```php
Console::help('echo', "Type 'echo (anything here)' to get echo back.");
```

### Clear console
```php
Console::clear();
```

### Check if running on console
```php
Console::isConsole() === true;
```

### Obtain registered console command
```php
Console::collection();
```

### Arrange result as a table on console
```php
Console::table(array);
```