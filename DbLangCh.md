`DbLangCh` is a class containing a collection of methods for generating/transforming SQL statements to be executed by a ClickHouse server.

Methods of this class have no access to any database on their own, they deal with command texts only.

An instance of `DbLangCh` or its descendant is available as `.lang` property of each [DbPoolCh](DbPoolCh) and [DbClientCh](DbClientCh) object.
# Methods
## `bindParams (sql, params)`
Returns the `sql` string with all comments stripped off and `?`s replaced with corresponding `params` processed with [quoteLiteral](https://github.com/do-/node-doix-db/wiki/DbLang#quoteliteral).

## `parseType (src)`
Transforms column type definitions provided with [response headers](https://clickhouse.com/docs/en/sql-reference/formats#jsoncompacteachrowwithnamesandtypes) (like `Int32` or `'Nullable(Decimal(10, 2))'`) into [DbColumn](https://github.com/do-/node-doix-db/wiki/DbColumn) instances.

## `genSelectColumnsSql ()`
Returns the SQL used by [getStreamOfExistingTables](getStreamOfExistingTables). As of now, it is a getter for a constant string.