`doix-db-clickhouse` is a [doix-db](https://github.com/do-/node-doix-db/wiki) plugin for the [ClickHouse](https://clickhouse.com/) DBMS.

# tl;dr

Add a [DbPoolCh instance](https://github.com/do-/node-doix-db-clickhouse/wiki/DbPoolCh#constructor) to your [Application](https://github.com/do-/node-doix/wiki/Application)'s `pools`. 

That's it. Now, for a pool named `'dbSomething'` (like one in our example), `this.dbSomething` will appear to be a corresponding [DbClient](https://github.com/do-/node-doix-db/wiki/DbClient):

```js
const one = await this.dbSomething.getscalar (`SELECT 1`)
```


* [DbPoolCh](DbPoolCh)
  * [DbClientCh](DbClientCh)
  * [DbLangCh](DbLangCh)
* [DbRecordReaderCh](DbRecordReaderCh)
* [DbColumnXformerCh](DbColumnXformerCh)
* [DbTableCollectorCh](DbTableCollectorCh)


