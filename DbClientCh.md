`DbClientCh` is a [DbClient](https://github.com/do-/node-doix-db/wiki/DbClient) descendant for [ClickHouse](https://clickhouse.com/).

# Methods
See [parent class](https://github.com/do-/node-doix-db/wiki/DbClient#methods)

```
## Special
### `getStreamOfExistingTables ()`
This asynchronous method fetches the list of all tables of a currently connected database as a [Readable](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams) stream of [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable) objects.