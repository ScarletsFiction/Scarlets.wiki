This framework has a build-in server by calling
```sh
$ php scarlets serve (port) (address) (options)
```

> Address: localhost, network, IPAddress<br>
> Options: --log, --verbose<br>

![alt text](https://raw.githubusercontent.com/ScarletsFiction/Scarlets/master/images/serve_command.webp)

Even the build-in server was blazingly fast, it still have some problem because it's running in a single thread for every request. So it's very recommended to setup your website using Nginx. But if you want to deploy a small server into Raspberry PI, Android, or other linux devices it may be better to use the build-in server.

You can also create your own command for your project

![alt text](https://raw.githubusercontent.com/ScarletsFiction/Scarlets/master/images/interactive_console.webp)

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