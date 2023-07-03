`DbClientCh` is a thin wrapper above the native [http](https://nodejs.org/docs/latest/api/http.html) library acting as a ClickHouse database connection for a `doix` [Job](https://github.com/do-/node-doix/wiki/Job).

Instances are created by [DbPoolCh](DbPoolCh) objects, part of [Application](https://github.com/do-/node-doix/wiki/Application). Application developers should never instantiate those objects directly. 

# Properties
| Name | Description
| ---- | ---------- |
| `uuid` | The unique ID of this client, mainly for logging purposes
| `pool` | The [DbPoolCh](DbPoolCh) instance having produced this wrapper
| `model` | a [DbModel](https://github.com/do-/node-doix-db/wiki/DbModel) representing the database structure
| `lang` | An instance of [DbLangPg](DbLangPg) or its descendant used for generating/transforming query texts according to ClickHouse dialect
| `database` | The name of the database, if differs from the one inherided from the [pool](DbPoolCh) instance. Setting this works instead of the [USE](https://clickhouse.com/docs/en/sql-reference/statements/use) statement
| `url` | Computable property: the actual URL used to access the ClickHouse database server

# Events
| Name | Payload | Description
| ---- | ---|---------- |
| `start` | `{sql, params}` | emitted before executing any database query.
| `error` | the error caught | emitted when an error occurs while executing a query
| `finish` | | emitted right after the query execution is terminated (one way or another)

# Methods
| Name | Description
| ---- | ---------- |
| [do](do) | Execute an arbitrary statement
| [getStream](getStream) | Select data as an object mode [Readable](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams) stream
| [getStreamOfExistingTables](getStreamOfExistingTables) | Lists tables as a [Readable](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams) stream of [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable) objects 
| [setSession](setSession) | Set `session_id` and `session_timeout`