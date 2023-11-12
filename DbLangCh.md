`DbLangCh` is a class containing a collection of methods for generating/transforming SQL statements to be executed by a ClickHouse server.

Methods of this class have no access to any database on their own, they deal with command texts only.

An instance of `DbLangCh` or its descendant is available as `.lang` property of each [DbPoolCh](DbPoolCh) and [DbClientCh](DbClientCh) object.
# Methods
## `normalizeSQL (call)`
Strips off all comments from `call.sql`, normalizes whitespace and replaces `?`s with corresponding `call.params` processed with [quoteLiteral](https://github.com/do-/node-doix-db/wiki/DbLang#quoteliteral), empties `call.params` (for adequate logging).

## `parseType (src)`
Transforms column type definitions provided with [response headers](https://clickhouse.com/docs/en/sql-reference/formats#jsoncompacteachrowwithnamesandtypes) (like `Int32` or `'Nullable(Decimal(10, 2))'`) into [DbColumn](https://github.com/do-/node-doix-db/wiki/DbColumn) instances.

## `genInserFormatSql (tableName, columns, options = {})`
Returns the `INSERT INTO ${tableName} (${columns}) FORMAT ${options.FORMAT}` SQL string.

`columns` entries may be plain strings or `{name...}` objects (think [DbColumn](https://github.com/do-/node-doix-db/wiki/DbColumn)).

## `genSelectColumnsSql ()`
Returns the SQL used by [getStreamOfExistingTables](getStreamOfExistingTables). As of now, it is a getter for a constant string.

## `genColumnDefinition ()`
This overloaded version of the [original](https://github.com/do-/node-doix-db/wiki/DbLang#gencolumndefinition) method deals with the ClickHouse dialect oddity: wrapping `Nullable (...)` instead of appending `...[NOT] NULL`.

## `genCreateTempTable (table)`
For a given [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable), returns the corresponding [`CREATE TEMPORARY TABLE ...`](https://clickhouse.com/docs/en/sql-reference/statements/create/table#temporary-tables) statement.