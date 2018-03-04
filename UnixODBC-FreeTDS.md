## Install UnixODBC+FreeTDS
```
sudo apt-get install unixodbc unixodbc-dev freetds-bin freetds-common freetds-dev libct4 libsybdb5 tdsodbc
```

## Settings

### /etc/freetds/freetds.conf
```ini
[MyServer]
    host = 172.16.17.131
    port = 1433
    tds version = 8.0
```
### /etc/odbcinst.ini

```ini
[FreeTDS]
Description = TDS driver
# Some installations may differ in the paths
Driver = /usr/lib/x86_64-linux-gnu/odbc/libtdsodbc.so
Setup = /usr/lib/x86_64-linux-gnu/odbc/libtdsS.so
CPTimeout =
CPReuse =
FileUsage = 1
```
### /etc/odbc.ini
```ini
[MYSRVDSN]
Driver = FreeTDS
Description = 
Trace = No
Servername = MyServer
Database = mydbname
```

### Sublime Text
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