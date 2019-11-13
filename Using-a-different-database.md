Ombi supports multiple database types.<br>
The way this works is that Ombi looks for a `database.json` file in the installation directory (or, if you specified a `Storage Path` at startup, in that location e.g. AppData). If the file is not found then Ombi falls back to the default SQLite database.

The `database.json` file need to look like the below example (replacing usernames, passwords, and server addresses to match your own mysql server as needed).

```json
{
    "OmbiDatabase": {
        "Type":"MySQL",
        "ConnectionString":"Server=192.168.1.7;Database=Ombi;User=ombi"
    },
    "SettingsDatabase": {
        "Type":"sqlite",
        "ConnectionString":"Data Source=C:/tmp/Settings.db"
    },
    "ExternalDatabase": {
        "Type":"sqlite",
        "ConnectionString":"Data Source=C:/tmp/External.db"
    }
}
```

As you can see you can specify a database type and a connectionstring per database that Ombi has.
You can see what each database is used for [here](https://github.com/tidusjar/Ombi/wiki/FAQ#what-are-the-dbs-for).

### Supported Databases
| Type | ConnectionString Example |
| ---- | -----------------|
| SQLite |    Data Source=C:/tmp/Ombi.db |
| MySQL/MariaDB  |   Server=localhost;Database=Ombi;User=root;Password=123456; |

#### MySql/MariaDB
Supported versions: https://github.com/PomeloFoundation/Pomelo.EntityFrameworkCore.MySql#supported-dbms-and-versions

Please ensure that your database character set is set to `utf8mb4`. You can check your db charset by running the following query: `show variables like 'character_set_database';`<br>
You can also point all of them at the same database, as each table has a unique name regardless (as below):

```json
{
  "OmbiDatabase": {
    "Type": "MySQL",
    "ConnectionString": "Server=192.168.1.7;Database=Combined;User=ombi"
  },
  "SettingsDatabase": {
    "Type": "MySQL",
    "ConnectionString": "Server=192.168.1.7;Database=Combined;User=ombi"
  },
  "ExternalDatabase": {
    "Type": "MySQL",
    "ConnectionString": "Server=192.168.1.7;Database=Combined;User=ombi"
  }
}
```
### Migrating databases
Our fellow Discorder vsc55 has written a migration script in python for advanced users.<br>
Once it has been fully tested we will publish it.<br>
For those advanced users comfortable with the command line who are willing to risk it, you can find this [here](https://github.com/vsc55/ombi_sqlite_mysql).