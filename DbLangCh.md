`DbLangCh` is a class containing a collection of methods for generating/transforming SQL statements to be executed by a ClickHouse server.

Methods of this class have no access to any database on their own, they deal with command texts only.

An instance of `DbLangCh` or its descendant is available as `.lang` property of each [DbPoolCh](DbPoolCh) and [DbClientCh](DbClientCh) object.
# Methods

## `compareColumns (dbColumn1, dbColumn2)`
Extends the [original](https://github.com/do-/node-doix-db/wiki/DbLang#comparecolumns) method by additionally comparing the `codec` and `comment` properties.

## `genAlter (asIs, toBe)`
For a given pair of [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable)s, proxies the call to `genAlterTable (asIs, toBe)`. Throws an error for all other types of arguments.

## `genAlterTable (asIs, toBe)`
For a given pair of [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable)s, returns the [`ALTER TABLE...`](https://clickhouse.com/docs/sql-reference/statements/alter/table) SQL.

## `genColumnConstraints (dbColumn)`
Overrides the [original](https://github.com/do-/node-doix-db/wiki/DbLang#gencolumnconstraints) generator by returning 

* `COMMENT '${commment}'`
* `CODEC(${codec})` 

for truthy `column.commment` and `column.codec` respectively. Not really constraints, but the syntax is correct.

## `genColumnDataType (dbColumn)`
Overrides the [original](https://github.com/do-/node-doix-db/wiki/DbLang#gencolumndatatype) method to honor the CliCkHouse specific function like `Nullable(...)`.

## `genCommentClause (comment)`
For a truthy `commment`, returns `COMMENT '${commment}'`, quoted properly. Otherwise, returns a zero length string (`''`).

## `genColumnDefinition (dbColumn)`
This overloaded version of the [original](https://github.com/do-/node-doix-db/wiki/DbLang#gencolumndefinition) method deals with the ClickHouse dialect oddity: wrapping `Nullable (...)` instead of appending `...[NOT] NULL`.

## `genCreate (dbObject)`
For a given [DbObject](https://github.com/do-/node-doix-db/wiki/DbObject), returns the corresponding `CREATE` statement presuming the prior absence of the object in a database. Actually, is a wrapper around `genCreateTable` rejecting all other types.

## `genCreateTable (dbTable)`
For a given [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable), returns the [`CREATE TABLE...`](https://clickhouse.com/docs/sql-reference/statements/create/table) SQL.

## `genDropTableColumns ()`
Generates the sequence of `ALTER TABLE ... DROP COLUMN ...` statements for all existing columns with `null` declarations.

## `genDDL ()`
Overrides the [original](https://github.com/do-/node-doix-db/wiki/DbLang#genddl) generator for the local SQL dialect. 

## `genInserFormatSql (tableName, columns, options = {})`
Returns the `INSERT INTO ${tableName} (${columns}) FORMAT ${options.FORMAT}` SQL string.

`columns` entries may be plain strings or `{name...}` objects (think [DbColumn](https://github.com/do-/node-doix-db/wiki/DbColumn)).

## `genMigrate (asIs, toBe)`
For a given pair of [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable)s, generates the sequence of statements:
* `CREATE TABLE ...`
* `INSERT INTO ... SELECT ... WHERE (pk IS NOT NULL)`
* `DROP TABLE ...`
* `RENAME TABLE ... TO ...`
that recreates the table as defined by `toBe`, migrating old data when possible.

## `genReCreate (o)`
Based on the type of `o`, proxies the call to `genReCreateView` or `genReCreateFunction` or throws an error.

## `genReCreateFunction (dbFunction)`
For a given [DbFunction](https://github.com/do-/node-doix-db/wiki/DbFunction), returns the corresponding `CREATE OR REPLACE FUNCTION ...` statement source.

## `genReCreateView (dbView)`
For a given [DbView](https://github.com/do-/node-doix-db/wiki/DbView), returns the corresponding `CREATE OR REPLACE VIEW ...` statement source.

## `genSelectColumnsSql ()`
Returns the SQL used by [getStreamOfExistingTables](getStreamOfExistingTables). As of now, it is a getter for a constant string.

## `getDbColumnTypeDim (dbColumn)`
Returns the same as the [original](https://github.com/do-/node-doix-db/wiki/DbLang#getdbcolumntypedim) method, but additionnaly sets `scale=8` for `DateTime64`.

## `getDbObjectClass (o)`
Overrides the [original](https://github.com/do-/node-doix-db/wiki/DbLang#getdbobjectclass) method, always returns [DbFunction](https://github.com/do-/node-doix-db/wiki/DbFunction) when the `body` is present: as ClichHouse supports [UDF](https://clickhouse.com/docs/sql-reference/statements/create/function), but not procedures, and the result type is neber mentioned, `returns` is not needed. Parameters must be declared with (ignored) types though:
```js
    parameters: [
    	'x String',
    	'y String',
    ],
    body: 'match (x, y)',
```

## `getDbObjectName (o)`
Overrides the [original](https://github.com/do-/node-doix-db/wiki/DbLang#getdbobjectname) method. Returns the same value, but additionally sets `o.engine = 'MergeTree'` unless defined for a [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable).

## `getRequiredColumnMutation (asIs, toBe)`
Returns the name of what to do with the `asIs` column based on `toBe`:
* `nullable` changes from `true` to `false`, returns `'migrate-column'`;
* if `asIs.diff` is empty, returns null;
* otherwise, returns `'alter-column'`.

## `getRequiredMutation (asIs)`
Returns the name of what to do with the `asIs` table based on `asIs.toDo`:
* if it contains `'migrate-column'`, returns `'migrate'`
* if it contains `'add-column'` and/or `'alter-column'`, returns `'alter'`
* otherwise, returns `null`.

## `getTypeDefinition (type)`
For a given string `type` (such as `'UInt32'` or `'VARCHAR'`), returns a [DbType](https://github.com/do-/node-doix-db/wiki/DbType) instance representing the type.

## `normalizeSQL (call)`
Strips off all comments from `call.sql`, normalizes whitespace and replaces `?`s with corresponding `call.params` processed with [quoteLiteral](https://github.com/do-/node-doix-db/wiki/DbLang#quoteliteral), empties `call.params` (for adequate logging).

## `parseType (src)`
Transforms column type definitions provided with [response headers](https://clickhouse.com/docs/en/sql-reference/formats#jsoncompacteachrowwithnamesandtypes) (like `Int32` or `'Nullable(Decimal(10, 2))'`) into [DbColumn](https://github.com/do-/node-doix-db/wiki/DbColumn) instances.