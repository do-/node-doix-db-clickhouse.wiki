This asynchronous method sets the `session_id` and `session_timeout` parameters for the ClickHouse [http interface](https://clickhouse.com/docs/en/interfaces/http).

After `setSession ()` called, all subsequent HTTP requests to the ClickHouse database server will have the `session_id` and `session_timeout` set accordingly.

When called without arguments, `setSession ()` sets `session_id` to the instance's `.uuid` value.

To unset `session_id`, `setSession ()` must be called with the explicit `null` argument.

The `session_timeout` argument is appended to the URL only if set explicitly and only when `session_id` is sent too.

```js
await this.db.setSession ()                 // entering session by default; same as this.db.setSession (this.db.uuid)
await this.db.do (//...

await this.db.setSession (null)             // session mode off
await this.db.do (//...

await this.db.setSession ('THE_ID', 1000)   // entering custom session
await this.db.do (//...
```