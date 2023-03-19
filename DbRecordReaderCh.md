`DbRecordReaderCh` is a [Transform stream](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform) reading the ClickHouse HTTP response to a SELECT with [`FORMAT JSONCompactEachRowWithNamesAndTypes`](https://clickhouse.com/docs/en/sql-reference/formats#jsoncompacteachrowwithnamesandtypes) and emitting its content as a sequence of objects.

It is used internally by the [getStream](getStream) method and is not intended for direct creation.

# Properties
## [Symbol.for ('columns')]
This property contains an array of [DbColumn](https://github.com/do-/node-doix-db/wiki/DbColumn)s made from the response's first two lines (`...NamesAndTypes...`) with the [DbLangCh.parseType](DbLangCh#parsetype-src) method.