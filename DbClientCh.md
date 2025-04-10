`DbClientCh` is a [DbClient](https://github.com/do-/node-doix-db/wiki/DbClient) descendant for [ClickHouse](https://clickhouse.com/).

# Methods
See [parent class](https://github.com/do-/node-doix-db/wiki/DbClient#methods)

### `putObjectStream (tableName, columns, options)`
This asynchronous method returns an instance of [DbCsvPrinter](https://github.com/do-/node-doix-db/wiki/DbCsvPrinter) piped into the `putBinaryStream (tableName, columns, options)` result. So, this is a writable object stream ready to accept records to be inserted into `tableName`. Only `columns` will be written, other records' fields are ignored.

### `putBinaryStream (tableName, columns, options)`
This asynchronous method returns an instance of [http.ClientRequest](https://nodejs.org/docs/latest/api/http.html#class-httpclientrequest) representing an HTTP POST body where an [INSERT INTO ... FORMAT](https://www.postgresql.org/docs/current/sql-copy.html](https://clickhouse.com/docs/en/sql-reference/statements/insert-into)) statement with a line separator is just written.

So this is a [Writable stream](https://nodejs.org/docs/latest/api/stream.html#class-streamwritable) open for printing tabular data into it.

During the statement execution, any error, being it a client or server one, is emitted as an `'error'` event.

Upon successful execution, a non-standard `'complete'` event is emitted. Unlike `'finish'`, it appears after not only was all data sent to the server, but also the response is received back, it's 200 OK and is read to the end.

More details are available via an additional field `[Symbol.for ('doixDbCall')]` containing the corresponding [DbCall](https://github.com/do-/node-doix-db/wiki/DbCall) instance.

The SQL is printed into the stream and it's left open for writing.

```js
const {db} = this, os = await db.putStream (
  'payments'
  , ['article', 'amount'] // mandatory
  , {                     // optional; names are case insensitive
//  FORMAT: 'CSV',          // default
  }
)

const call = os [Symbol.for ('doixDbCall')]

await new Promise ((ok, fail) => {

  os.on ('error', fail)
  os.on ('complete', ok)

  fs.createReadStream ('/tmp/payments.txt').pipe (os)

}
```
## Special
### `getStreamOfExistingTables ()`
This asynchronous method fetches the list of all tables of a currently connected database as a [Readable](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams) stream of [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable) objects.

### `getURL (wantResult)`
This internal method returns the ClickHouse REST API URL. The value retuned depends on the `wantResult` parameter indicating whether a result set is expected:
* `true` for `SELECT` tatements;
* `false` for DML, DDL etc.
These cases differ on query parameters mostly corresponding to various query settings.

| wantResult| Name | Value | Description
| - | - | - |-
| | `session_id` | The session ID (if any) | see `setSession`
| | `session_timeout` | The session timeout (if set) | see `setSession`
| `true` | [`output_format_decimal_trailing_zeros`](https://clickhouse.com/docs/operations/settings/formats#output_format_decimal_trailing_zeros) | `1` |  to guarantee DECIMAL's precision
| `true` | [`output_format_json_quote_decimals`](https://clickhouse.com/docs/operations/settings/formats#output_format_json_quote_decimals) | `1` | to get DECIMALs as strings
| `false` | [`max_partitions_per_insert_block`](https://clickhouse.com/docs/operations/settings/settings#max_partitions_per_insert_block) | `0` | to bypass INSERT limitations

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