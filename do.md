This [DbClientCh](DbClientCh)'s asynchronous method executes the given `sql` with the given `params` list by executing the HTTP POST request which body is the [bindParams](DbLangCh#bindparams-sql-params) result.

```
const t = 'my_table', id = 1
const {db_dw} = this

await db_dw.do (`DROP TABLE IF EXISTS ${t}`)
await db_dw.do (`CREATE TABLE ${t} (id INT) ENGINE Memory`)
await db_dw.do (`INSERT INTO ${t} (id) VALUES (?)`, [id])
```