This [DbClientCh](DbClientCh)'s asynchronous method executes the given `sql` with the given `params` list by sending the HTTP POST request which body is the [bindParams](DbLangCh#bindparams-sql-params) result.

Receiving an HTTP response with any code other than 200 OK (or not receiving any) leads to an error.

By default, the [response stream](https://nodejs.org/docs/latest/api/http.html#class-httpincomingmessage) is [destroy](https://nodejs.org/docs/latest/api/http.html#messagedestroyerror)ed immediately upon receiving; in that case, `do` returns `null`.

```
const t = 'my_table', id = 1
const {db_dw} = this

await db_dw.do (`DROP TABLE IF EXISTS ${t}`)
await db_dw.do (`CREATE TABLE ${t} (id INT) ENGINE Memory`)
await db_dw.do (`INSERT INTO ${t} (id) VALUES (?)`, [id])
```