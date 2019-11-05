Ombi supports multiple databases, the way this works is that Ombi looks for a `database.json` where Ombi is installed (Or if specified a Storage Path at startup, in that location e.g. AppData), if the file is not found then Ombi just falls back to the default SQLite database.

The `database.json` file need to look like the following:

```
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
You can see [here](https://github.com/tidusjar/Ombi/wiki/FAQ#what-are-the-dbs-for) what each database is used for.



### Supported Databases
| Type | ConnectionString Example |
| ---- | -----------------|
| SQLite |    Data Source=C:/tmp/Ombi.db |
| MySQL/MariaDB  |   Server=localhost;Database=Ombi;User=root;Password=123456; |


#### MySql
Please ensure that your database character set is set to `utf8mb4`. You can check your db charset by running the following query `show variables like 'character_set_database';`

You can also point it all at the same database e.g.

```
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

