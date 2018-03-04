## Setup UnixODBC and FreeTDS on MacOS
* https://gist.github.com/Bouke/10454272
* https://github.com/mkleehammer/pyodbc/wiki/Connecting-to-SQL-Server-from-Mac-OSX

## Sublime Text
DSN name must be defined in configuration.

```json
"Main": {
    "dsn": "MYSRVDSN",
    "driver": "FreeTDS",
    "server": "",
    "server_port": 1433,
    "username": "username",
    "password": "userpassword",
    "database": "mydbname",
    "autocommit": true
}
```