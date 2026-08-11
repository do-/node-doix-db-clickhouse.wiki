`DbPoolPg` is a [`doix` DbPool](https://github.com/do-/node-doix-db/wiki/DbPool) of connections to a [ClickHouse](https://clickhouse.com/) database using its [HTTP Interface](https://clickhouse.com/docs/en/interfaces/http).

It provides access to databases for business methods executed by [Job](https://github.com/do-/node-doix/wiki/Job)s by injecting there proxy variables. For example, normally, the main application's database is represented by the pool named ["db_dw"](https://en.wikipedia.org/wiki/Data_warehouse), so each `Job` have the `.db_dw` property visible to business methods as `this.db_dw`, instance of [DbClientCh](DbClientCh).

# Constructor
The class is designed to provide some [Application](https://github.com/do-/node-doix/wiki/Application)'s initialization parameters:

```js
const {Application} = require ('doix')
const {DbPoolCh} = require ('doix-db-clickhouse')

const app = new Application ({
  pools: {
    dbSomething: new DbPoolCh ({
      url: 'http://default:p4$$w0rD@my_host:8123',
      database: 'default',
//    options: {timeout: 1000},
//    agent: {maxSockets: 10},
//    logger: ConsoleLogger.DEFAULT,
//    eventLoggerClass: require ('MySpecialDbLogger'),
    })
  }
})
```
## Options
| Name | Description
| ------------- | ------------- |
| `url` | The HTTP URL of ClickHouse RESTful service endpoint
| `database` | The name of the database to connect to
| `options` | Options to [http.request](https://nodejs.org/docs/latest/api/http.html#http_http_request_url_options_callback)
| `agent` | Options for [new http.Agent ()](https://nodejs.org/docs/latest/api/http.html#new-agentoptions)
| `logger` | A [winston](https://github.com/winstonjs/winston) like Logger object. Unless mentioned, all output goes to containing [Job](https://github.com/do-/node-doix/wiki/Job)'s loggers.
| `lang` | An instance of [DbLangCh](DbLangCh) or its descendant. A `new DbLangCh ()` is used by default
| `eventLoggerClass` | An [EventLogger](https://github.com/do-/node-doix/wiki/EventLogger) descendant class to create for each new client instance. By default, [DbEventLogger](https://github.com/do-/node-doix-db/wiki/DbEventLogger) is used.

# Properties
| Name | Description
| ---- | ---------- |
| `logger` | Copy of the `logger` constructor option
| `lang` | Copy of the `lang` constructor option
| `eventLoggerClass` | Copy of the `eventLoggerClass` constructor option or [DbEventLogger](https://github.com/do-/node-doix-db/wiki/DbEventLogger) by default
| `wrapper` | always [DbClientCh](DbClientCh)
| `model` | a [DbModel](https://github.com/do-/node-doix-db/wiki/DbModel) representing the database structure
| `globals` | an object of properties to be injected in each resource as is. For function valued properties, this works like using mixins.

# Methods
## `acquire ()`
As no native driver is in use, this mandatory method is rudimentary implemented by returning `this`.