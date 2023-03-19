This [DbClientCh](DbClientCh)'s asynchronous method executes the given `sql` (plus the [`FORMAT JSONCompactEachRowWithNamesAndTypes`](https://clickhouse.com/docs/en/sql-reference/formats#jsoncompacteachrowwithnamesandtypes) postfix) with the given `params` list and returns the resulting record set as an object mode [Readable](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams) stream.

The stream returned is a [DbRecordReaderCh](DbRecordReaderCh) instance. It has an extra `[Symbol.for ('columns')]` property: the array of [DbColumn](https://github.com/do-/node-doix-db/wiki/DbColumn) objects describing fields of the record set.

```js
  const {db_dw} = this

  const is = await db_dw.getStream (
    'SELECT * FROM in_data WHERE status = ?'
    , [100] 
//  , {rowMode: 'array'}
  )

  is.pipe (someWritable)
```

# Options
| Name | Type | Description
| ---- | ---- | ---------- |
| `rowMode` | `undefined` or  `'array'` | If `'array'`, records are Arrays of column values, otherwise plain Objects (of key-value pairs). Unlike for [getArray](getArray), `'scalar'` option is not supported.