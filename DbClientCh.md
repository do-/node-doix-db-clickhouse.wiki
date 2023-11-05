`DbClientCh` is a [DbClient](https://github.com/do-/node-doix-db/wiki/DbClient) descendant for [ClickHouse](https://clickhouse.com/).

# Methods
See [parent class](https://github.com/do-/node-doix-db/wiki/DbClient#methods)

## Special
### `getStreamOfExistingTables ()`
This asynchronous method fetches the list of all tables of a currently connected database as a [Readable](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams) stream of [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable) objects.


### `setSession (session_id[, session_timeout])`
This asynchronous method sets the `session_id` and `session_timeout` parameters for the ClickHouse [http interface](https://clickhouse.com/docs/en/interfaces/http).

After `setSession ()` called, all subsequent HTTP requests to the ClickHouse database server will have the `session_id` and `session_timeout` set accordingly.

When called without arguments, `setSession ()` sets `session_id` to the instance's `.uuid` value.

To unset `session_id`, `setSession ()` must be called with the explicit `null` argument.

The `session_timeout` argument is appended to the URL only if set explicitly and only when `session_id` is sent too.

```js
await this.db.setSession ()                 // entering session by default; like this.db.setSession (this.db.uuid)
await this.db.do (//...

await this.db.setSession (null)             // session mode off
await this.db.do (//...

await this.db.setSession ('THE_ID', 1000)   // entering custom session
await this.db.do (//...
```

Although simple setter, this method is declared asynchronous just to be available in the [resource proxy object](https://github.com/do-/node-doix/wiki/ResourcePool#setproxy-job-resourcename): it is presumed the first to be called, so its wrapper actually acquires the real database connection before setting its properties.