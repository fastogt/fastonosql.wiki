## All supported databases have base amount of commands:
* **SET** - Set the value of a key, example: `SET test value`
* **GET** - Get the value of a key, example: `GET test`
* **DEL** - Delete key, example: `DEL test`
* **RENAME** - Rename a key `RENAME test test2`
* **DBKCOUNT** - Return the number of keys in the selected database `DBKCOUNT`
* **KEYS** - Find all keys matching the given limits `KEYS a z 100` (for Redis: `KEYS *`)
* **SCAN** - Incrementally iterate the keys space `SCAN 0`
* **FLUSHDB** - Remove all keys from the current database `FLUSHDB`
* **INFO** - Server information `INFO <section or nothing>`
* **HELP** - Server information `HELP <command or nothing>`
* **JSONDUMP** - Save database into json file `JSONDUMP <cursor> PATH <absolute_path> [MATCH pattern] [COUNT count]`
* **STOREVALUE** - Store value to file `STOREVALUE <key> PATH <absolute_path>`

### Short example:
`SET test value` => `OK`<br/>
`GET test` => `value`<br/>
`RENAME test test2` => `OK`<br/>
`GET test2` => `value`<br/>
`SET test3 value3` => `OK`<br/>
`GET test3` => `value3`<br/>
`DBKCOUNT` => `2`<br/>
`KEYS a z 100` => `test2\ntest3`<br/>
`SCAN 0` => `test2\ntest3`<br/>
`DEL test2` => `1`<br/>
`FLUSHDB` => `OK`<br/>

![](https://fastonosql.com/images/common/windows/short_example.png)