You can get into the CLI mode by using
```bat
$ ./scarlets

@rem Or
$ php scarlets

@rem In windows you can do it easily
> scarlets
```

Below are build-in CLI commands from the framework. You can also access this information from the CLI by type `scarlets help` or `scarlets {command} /?` if the command has a help section.

| Command | Description |
|---|---|
| serve _`{help}`_ | Start build-in webserver |
| upgrade _`{rollback}`_| Upgrade the framework and backup the old version |
| maintenance _`{on/off}`_ | Set the website to maintenance mode |
| schedule _`{help}`_ | Control scheduled task |
| cls | Clear console output |
| help | Open this help section |
| test | Start unit testing |
| exit | Exit from CLI mode |