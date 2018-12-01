## Windows Setup
* Install [PostgreSQL ODBC Driver](https://www.postgresql.org/ftp/odbc/versions/msi/)
* Add server to the plugin's settings:

```json
    "PostgreSQL":
    {
	"dsn": "",
        "autocommit": true,
	"database": "mydatabase",
	"driver": "PostgreSQL Unicode(x64)",
	"password": "userpassword",
	"server": "192.168.1.1",
	"server_port": "5432",
	"timeout": 30,
	"username": "username"
    }
```

Or you can use DSN from [ODBC Data Source](https://docs.microsoft.com/en-us/sql/odbc/admin/odbc-data-source-administrator?view=sqlallproducts-allversions)
