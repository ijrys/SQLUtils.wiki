# SQL

use `SQL.DefaultConnectionString` to set default connection string

use `SQL.Connection()` to get a `Connection` by  `DefaultConnectionString`

use `SQL.Connection(string connstring)` to get a `Connection` by `connstring`

you can use `null` to initial the `Connection`, if you want to get SQL script only, or you want to set `SqlConnection` when execute the script