This asynchronous method fetches the list of all tables of a currently connected database as a [Readable](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams) stream of [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable) objects.

```js
const tables = await this.db.getStreamOfExistingTables ()

for await (const table of tables) {
  // do something with this table
}
```